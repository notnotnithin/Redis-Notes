# 18 · Redis as a Cache Part 3: Stampede, Penetration and Avalanche

[← Previous: Redis as a Cache Part 2](17-redis-as-cache-part-2.md) | [🏠 Index](README.md)

---

## Table of Contents

- [Three ways a cache can fail the database](#three-ways-a-cache-can-fail-the-database)
- [Cache stampede (thundering herd)](#cache-stampede-thundering-herd)
  - [The problem](#the-problem)
  - [Solution 1: a lock per key](#solution-1-a-lock-per-key)
  - [Manual implementation](#manual-implementation)
  - [With the Spring abstraction: sync = true](#with-the-spring-abstraction-sync--true)
  - [Other solutions](#other-solutions)
- [Cache penetration](#cache-penetration)
  - [The problem](#the-problem-1)
  - [Solution 1: negative caching](#solution-1-negative-caching)
  - [Solution 2: Bloom filter](#solution-2-bloom-filter)
  - [Solution 3: validation and rate limiting](#solution-3-validation-and-rate-limiting)
- [Cache avalanche](#cache-avalanche)
  - [The problem](#the-problem-2)
  - [Solutions](#solutions)
- [Summary](#summary)
- [Key takeaways](#key-takeaways)

> **Prerequisites:** [Cache-Aside](16-redis-as-cache-part-1.md#1-cache-aside-lazy-loading) and Spring's caching abstraction ([Part 1](16-redis-as-cache-part-1.md)), plus distributed locks from [Optimistic and Pessimistic Locking](14-optimistic-and-pessimistic-locking.md).

---

## Three ways a cache can fail the database

A cache protects the database only while requests **hit**. These three problems are all ways that lots of requests **miss at once** and fall through to the database:

| Problem | What goes wrong | Scope |
|---|---|---|
| **Stampede** | **One hot key** expires, and many requests miss it at the same moment | One key that exists |
| **Penetration** | Requests ask for keys that **don't exist anywhere**, so they can never be cached | Keys that don't exist |
| **Avalanche** | **Many keys** expire (or the cache goes down) at the same moment | Lots of keys |

---

## Cache stampede (thundering herd)

### The problem

![Cache stampede: the key expires and every request hits the database](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/18-cache-stampede.png)

- As long as the key exists in Redis, **all 1,000 requests per second** are served from the cache.
- Once the key **expires**, many concurrent requests get a cache **miss**.
- Before the first request can fetch the data and refill the cache, the **other requests also hit the database** for the same data.
- This sudden spike slows the database down, which makes even **more** requests pile up.

This is called a **cache stampede**, also known as the **thundering herd** or **dogpile effect**.

### Solution 1: a lock per key

Let only **one** request rebuild the key, while the others wait briefly:

1. **Check the cache.** Hit: return.
2. **Miss:** try to take a lock for this key: `SET lock:product:1 <token> NX EX 10`.
   - `NX` = only if it doesn't exist, so only one request wins.
   - `EX 10` = the lock expires by itself after 10 seconds (in case the winner crashes).
3. **If you got the lock:** read the cache **again** (another request may have just filled it). If it's still empty, load from the database, fill the cache, release the lock.
4. **If you didn't get the lock:** wait ~50 ms and go back to step 1. After a few tries, give up waiting and read the database directly.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache
    participant L as Lock key
    participant DB as Database
    A->>C: GET product:1
    alt hit
        C-->>A: value, return it
    else miss
        A->>L: SET lock:product:1 token NX EX 10
        alt got the lock
            A->>C: GET product:1 again
            alt filled by another request meanwhile
                C-->>A: value, return it
            else still empty
                A->>DB: load from database
                DB-->>A: data
                A->>C: fill the cache (SET with TTL)
            end
            A->>L: release the lock (only if still ours)
        else lock not acquired
            Note over A: wait ~50 ms, start again from step 1
            Note over A,DB: only after all retries fail, read the DB directly
        end
    end
```

### Manual implementation

**Lock/unlock helper:**

```java
@Component
public class SimpleRedisLock {

    private final StringRedisTemplate redis;

    public SimpleRedisLock(StringRedisTemplate redis) {
        this.redis = redis;
    }

    /** Put a lock on the key. Returns our token, or null if someone else holds the lock. */
    public String tryLock(String key, Duration ttl) {
        String token = UUID.randomUUID().toString();
        Boolean ok = redis.opsForValue().setIfAbsent(key, token, ttl);
        return Boolean.TRUE.equals(ok) ? token : null;
    }

    /** Delete the lock only if we are still its owner (safe delete with WATCH). */
    public void unlock(String key, String token) {
        redis.execute(new SessionCallback<Object>() {
            @Override
            @SuppressWarnings("unchecked")
            public Object execute(RedisOperations operations) {
                RedisOperations<String, String> ops = operations;
                ops.watch(key);
                if (token.equals(ops.opsForValue().get(key))) {
                    ops.multi();
                    ops.delete(key);
                    return ops.exec();
                }
                ops.unwatch();
                return null;
            }
        });
    }
}
```

> The safe-delete logic is explained in [chapter 14](14-optimistic-and-pessimistic-locking.md#problem-1-a-plain-del-can-delete-someone-elses-lock). A Lua script or `DELEX key IFEQ token` (Redis 8.4+) does the same thing in a single command.

**Business logic:**

```java
@Service
public class ProductStampedeSafeService {

    private static final int MAX_ATTEMPTS = 5;

    private final StringRedisTemplate redis;
    private final ProductDbService db;
    private final SimpleRedisLock lock;

    public ProductStampedeSafeService(StringRedisTemplate redis, ProductDbService db, SimpleRedisLock lock) {
        this.redis = redis;
        this.db = db;
        this.lock = lock;
    }

    public String getPrice(Long id) throws InterruptedException {
        String key = "product:" + id;

        for (int attempt = 0; attempt < MAX_ATTEMPTS; attempt++) {
            // 1. read the cache; on a hit, return
            String cached = redis.opsForValue().get(key);
            if (cached != null) {
                return cached;
            }

            // 2. try to acquire the lock
            String token = lock.tryLock("lock:" + key, Duration.ofSeconds(10));
            if (token != null) {
                // 3. lock acquired
                try {
                    cached = redis.opsForValue().get(key);         // read the cache again: hit → return
                    if (cached != null) {
                        return cached;
                    }
                    String price = db.findPrice(id).orElse(null);  // else read the DB...
                    if (price != null) {
                        redis.opsForValue().set(key, price, Duration.ofSeconds(60));   // ...and fill the cache
                    }
                    return price;
                } finally {
                    lock.unlock("lock:" + key, token);             // always release the lock
                }
            }

            // 4. lock not acquired: sleep 50 ms and try again
            Thread.sleep(50);
        }

        // 5. all retries used up: go to the database directly
        return db.findPrice(id).orElse(null);
    }
}
```

> *(The course code's comment says "10 times max retry limit", but the loop runs 5 times. The constant above makes that explicit.)*

### With the Spring abstraction: sync = true

```java
@Service
public class ProductService {

    private final ProductDbService db;

    public ProductService(ProductDbService db) {
        this.db = db;
    }

    @Cacheable(cacheNames = "product", key = "#id", sync = true)
    public String getPrice(Long id) {
        return db.findPrice(id).orElse(null);
    }
}
```

`sync = true` tells the cache provider to **synchronize loading on a miss**, so only **one** caller fetches from the database while the others wait for its result.

**But there are two gaps.**

**Gap 1: the default cache writer doesn't lock in Redis.**

```mermaid
flowchart LR
    M[RedisCacheManager] --> W[RedisCacheWriter] --> C[RedisCache]
```

`RedisCacheManager` manages the cache through a **`RedisCacheWriter`**. By default it uses **`nonLockingRedisCacheWriter()`**, and we need **`lockingRedisCacheWriter()`**:

```java
@Bean
public RedisCacheConfiguration cacheConfiguration() {
    return RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofSeconds(60))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                    .fromSerializer(new StringRedisSerializer()));
}

@Bean
public RedisCacheManager cacheManager(RedisConnectionFactory cf, RedisCacheConfiguration cc) {
    RedisCacheWriter writer = RedisCacheWriter.lockingRedisCacheWriter(
            cf,
            Duration.ofMillis(50),                        // if the lock is busy, wait 50 ms and check again
            (key, value) -> Duration.ofSeconds(10),       // lock TTL = 10 s
            RedisCacheWriter.BatchStrategies.keys());

    return RedisCacheManager.builder(writer)
            .cacheDefaults(cc)
            .build();
}
```

**Gap 2: the lock is per cache *name*, not per key.** With the locking writer, every entry in the `product` cache shares **one** lock key:

| Cache entry | Lock key |
|---|---|
| `product::101` | `product~lock` |
| `product::102` | `product~lock` |
| `product::103` | `product~lock` |

So while one product is being written, readers of **every** product in that cache wait. **Use separate cache names for your hot keys** so they don't block each other.

> ⚠️ **What `sync = true` really guarantees:** it synchronizes loading **inside one application instance**. With N instances behind a load balancer, a hot key can still be loaded up to N times (once per instance). That's usually fine, since N is small. If you need **exactly one** loader across all instances, use the manual lock-per-key approach above.

### Other solutions

| # | Solution | How it works |
|---|---|---|
| 1 | **Stale-while-revalidate** (logical expiration) | Don't let Redis delete the key. Store an expiry timestamp **inside** the value, e.g. `{"price": "800", "expiresAt": 1798190460000}`.<br/>Read flow: read the value → check `expiresAt` → **not expired**: return it → **expired**: return the **stale** data immediately **and** trigger a background refresh → the background worker loads fresh data from the DB and writes it back with a new `expiresAt`.<br/>Nobody ever waits, and only the refresher hits the DB. |
| 2 | **Early refresh** | Refresh keys **before** they expire. When a key is cached with a 60 s TTL, also add it to a Redis **Sorted Set** with score = *now + 50 s* (its refresh time). A background worker periodically runs `ZRANGEBYSCORE refresh-queue 0 <now>`, reloads those keys from the DB and re-caches them. |
| 3 | **No TTL for hot keys** | Hot keys never expire. A scheduler refreshes their data regularly. |

> 💡 A related trick (not in the course PDF) is **probabilistic early expiration**: each reader, as the key nears its expiry, has a small and growing chance of refreshing it early. One request usually refreshes it before it actually expires.

---

## Cache penetration

### The problem

- A request arrives for a product that **doesn't exist** (e.g. ID `999999`).
- Redis returns a **miss**, so the request goes to the database.
- The database returns **no row**, so **nothing is cached**.
- Every following request for that ID goes to the database **again**.
- If millions of requests arrive for non-existent IDs (a bug, a scraper, or an attack), they **bypass the cache** and overload the database.

```mermaid
flowchart LR
    R["Request: id 999999"] --> C["Redis: miss<br/>(no such key)"]
    C --> D["Database:<br/>no row found"]
    D -. "nothing cached" .-> C
```

If 1,000 such requests come in, **every one** penetrates the cache and hits the database.

### Solution 1: negative caching

Instead of storing **nothing** when the data doesn't exist, store a **special marker** in Redis:

```text
SET product::999999 "NOT_FOUND" EX 30
```

Following requests get "not found" straight from Redis, with no database query.

- Use a **shorter TTL** for negative entries.
- **Evict or overwrite** the negative entry when that product is created.

**Limitation:** if every request uses a **different** invalid ID, Redis fills up with markers and memory usage can grow a lot. (That's where the Bloom filter helps.)

**Manual implementation:**

```java
private static final String NULL_MARKER = "__NULL__";

public Optional<String> getPrice(Long id) {
    String key = "product:" + id;
    String cached = redis.opsForValue().get(key);

    // 1. cache hit: if it's the marker, the product doesn't exist
    if (cached != null) {
        return NULL_MARKER.equals(cached) ? Optional.empty() : Optional.of(cached);
    }

    // 2. cache miss: fetch from the DB
    Optional<String> price = db.findPrice(id);

    // 3. update the cache; if no row was found, cache the marker with a short TTL
    if (price.isPresent()) {
        redis.opsForValue().set(key, price.get(), Duration.ofSeconds(60));
    } else {
        redis.opsForValue().set(key, NULL_MARKER, Duration.ofSeconds(30));
    }
    return price;
}
```

**With the abstraction:** Spring's Redis cache **already caches `null` values by default** (`RedisCacheConfiguration.defaultCacheConfig()` allows them), and an empty `Optional` is stored as `null`:

```java
@Cacheable(cacheNames = "product", key = "#id")
public Optional<String> getPrice(Long id) {
    return db.findPrice(id);
}
```

> ⚠️ If the method **throws an exception** instead of returning `null` / `Optional.empty()`, **nothing is cached**, and the penetration problem is back.
>
> By default, Spring caches nulls with the **same TTL** as real values. If you want negative entries to expire sooner, the manual approach above gives you full control.

### Solution 2: Bloom filter

A **Bloom filter** is a compact, memory-cheap structure that answers *"is this ID in the set?"* with one of two answers:

- **Definitely does not exist** → reject the request immediately.
- **Might exist** → continue with the normal cache lookup.

It never says "no" for an ID that exists (no false negatives), but it can occasionally say "might exist" for one that doesn't (a small, tunable false-positive rate). Those few cases are handled by negative caching.

The generally recommended setup combines **Bloom filter + negative caching**:

![Negative caching + Bloom filter flow](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/18-negative-cache-bloom-filter.png)

```mermaid
flowchart TD
    subgraph Init["Initialization"]
      I1["Fetch all existing IDs from DB"] --> I2["Populate the Bloom filter"]
    end
    subgraph Write["Write flow"]
      W1["Create new product"] --> W2["Insert into DB"] --> W3["Add ID to the Bloom filter"] --> W4["Invalidate the negative cache entry"]
    end
    subgraph Read["Read flow"]
      R0["Read request"] --> BF{"Bloom filter"}
      BF -- "definitely not present" --> NF["Return Not Found"]
      BF -- "might be present" --> C{"Cache"}
      C -- HIT --> RV["Return cached value"]
      C -- MISS --> DB{"DB"}
      DB -- "data exists" --> CA["Cache the actual value"] --> RV
      DB -- "data doesn't exist" --> CN["Cache null with a short TTL"] --> NF
    end
```

**Where does the Bloom filter live?**

- **In Redis**: Redis 8 includes probabilistic data types, so `BF.RESERVE`, `BF.ADD` and `BF.EXISTS` are built in (older versions need the RedisBloom module; Valkey has `valkey-bloom`). One shared filter serves every app instance.
- **In the app**: e.g. Guava's `BloomFilter`, per instance, rebuilt at startup.

> A classic Bloom filter can't **remove** items. If products get deleted often, rebuild the filter periodically or use a **Cuckoo filter** (`CF.*`), which supports deletion.

### Solution 3: validation and rate limiting

- **Input validation:** reject obviously invalid requests **before** touching Redis or the database: negative IDs, a wrong ID format, IDs outside the known valid range.
- **Rate limiting:** limit how many requests a client can make in a time window, so one abusive client can't flood the database (see [rate limiting](01-what-is-redis.md#b-rate-limiting)).

---

## Cache avalanche

### The problem

- A **stampede** happens when **one** hot key expires.
- An **avalanche** happens when **many** keys stop working **at the same moment**, so a large part of the traffic goes to the database together.

![Cache avalanche: many keys expire together and the DB is flooded](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/18-cache-avalanche.png)

Typical causes:

- Many keys were cached **at the same time with the same TTL** (e.g. a bulk load at startup, or a nightly job), so they all expire together.
- The **cache itself goes down** or restarts empty. Every key is gone at once.

### Solutions

**1. Add jitter (randomness) to the TTL**, so keys cached together expire at **different** times:

```java
@Bean
public RedisCacheConfiguration cacheConfiguration() {
    return RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl((key, value) -> Duration.ofSeconds(
                    3600 + ThreadLocalRandom.current().nextLong(0, 360)))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                    .fromSerializer(new StringRedisSerializer()));
}
```

| | |
|---|---|
| Base TTL | 1 hour (3600 s) |
| Random extra | 0 – 359 s |
| Final TTL | Between **1 h** and **1 h 5 min 59 s** |

**2. Early refresh:** refresh keys **before** they expire (sorted set of refresh times + background worker, as in [stampede, other solutions](#other-solutions)).

**3. Stale-while-revalidate:** keep serving stale data while a background job refreshes it (also described [above](#other-solutions)).

**4. Control the traffic** that reaches the database, so a flood of misses can't take it down:

| Pattern | What it does |
|---|---|
| **Rate limiter** | Protects our application **from our clients** by limiting how many requests we accept in a time window (e.g. max 4 requests in 5 s; the 5th gets *"Too many requests"*). It limits **rate**, not concurrency. |
| **Bulkhead** | Limits how many **concurrent** requests can go to a downstream service (e.g. max 3 at the same time; the 4th is blocked or rejected until one finishes). |
| **Circuit breaker** | Stops calling a downstream service that's likely to fail. After a failure threshold, calls to the DB **fail fast** for a while; then a few trial calls check whether the DB is healthy before allowing traffic again. |

**5. Cache warming:** during application startup, **pre-populate** frequently accessed keys, so the app doesn't start with an empty cache. (Combine it with jitter, or the warmed keys will all expire together.)

> 💡 For the "cache went down" cause, make the cache itself **highly available**: replicas with automatic failover (e.g. [ElastiCache Multi-AZ](15-elasticache.md#creating-the-cluster-on-aws)), and persistence if a cold restart would hurt.

---

## Summary

| | Stampede | Penetration | Avalanche |
|---|---|---|---|
| **Trigger** | One hot key expires | Requests for keys that don't exist | Many keys expire together, or the cache dies |
| **Why the cache doesn't help** | Many concurrent misses before the refill | Nothing to cache, so every request misses | A large share of the key space misses at once |
| **Main fixes** | Lock per key, `sync = true`, stale-while-revalidate, early refresh | Negative caching, Bloom filter, validation, rate limiting | TTL jitter, early refresh, stale-while-revalidate, rate limiter / bulkhead / circuit breaker, cache warming, HA cache |

---

## Key takeaways

- **Stampede:** a hot key expires and concurrent misses all hit the DB. Let **one** request rebuild it with a **lock per key** (`SET lock:key token NX EX`), re-check the cache after taking the lock, and release it safely.
- `@Cacheable(sync = true)` synchronizes loading **per application instance**. Spring's `lockingRedisCacheWriter` locks per **cache name** (`product~lock`), so give hot keys their own cache.
- **Stale-while-revalidate**, **early refresh** and **no TTL for hot keys** avoid the expiry moment entirely.
- **Penetration:** requests for non-existent data always miss. Cache a **negative marker** with a short TTL (Spring caches `null` by default), put a **Bloom filter** in front, and **validate** input and **rate-limit** clients.
- Exceptions are never cached: return `null` / `Optional.empty()` for "not found" if you rely on negative caching.
- **Avalanche:** many keys miss at once. Add **TTL jitter**, refresh early, serve stale data, protect the DB with a **rate limiter / bulkhead / circuit breaker**, **warm** the cache at startup, and keep the cache **highly available**.

---

[← Previous: Redis as a Cache Part 2](17-redis-as-cache-part-2.md) | [🏠 Index](README.md)
