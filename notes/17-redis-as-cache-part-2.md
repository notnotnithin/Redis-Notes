# 17 · Redis as a Cache Part 2: Read-Through, Write-Through and Write-Behind

[← Previous: Redis as a Cache Part 1](16-redis-as-cache-part-1.md) | [🏠 Index](README.md) | [Next: Redis as a Cache Part 3 →](18-redis-as-cache-part-3.md)

---

## Table of Contents

- [2. Read-Through](#2-read-through)
  - [Read path](#read-path)
  - [Write path: pick one yourself](#write-path-pick-one-yourself)
  - [Pros and cons](#pros-and-cons)
  - [Spring Boot: without abstraction](#spring-boot-without-abstraction)
  - [Spring Boot: with abstraction](#spring-boot-with-abstraction)
- [3. Write-Through](#3-write-through)
  - [Write path](#write-path)
  - [Pros and cons](#pros-and-cons-1)
  - [Architecture questions](#architecture-questions)
  - [Spring Boot: without abstraction](#spring-boot-without-abstraction-1)
  - [Spring Boot: with abstraction (@CachePut)](#spring-boot-with-abstraction-cacheput)
  - [The gap: @Transactional + @CachePut](#the-gap-transactional--cacheput)
- [4. Write-Behind (Write-Back)](#4-write-behind-write-back)
  - [Write path](#write-path-1)
  - [Pros and cons](#pros-and-cons-2)
  - [Architecture questions](#architecture-questions-1)
  - [Spring Boot code](#spring-boot-code)
- [All four strategies side by side](#all-four-strategies-side-by-side)
- [Key takeaways](#key-takeaways)

> **Prerequisite:** [Part 1](16-redis-as-cache-part-1.md): cache-aside and how Spring's `@Cacheable` / `@CacheEvict` / `@CachePut` work inside `CacheInterceptor`.

---

## 2. Read-Through

- Our application talks **only to the cache layer**.
- The **cache layer itself** loads the data from the database on a miss.

> **Note:** Redis does **not** talk to our database by itself. The "cache layer" is **extra logic**, which we either write ourselves or get from a framework or library (Spring's `Cache`, Caffeine's `LoadingCache`, …).

### Read path

```mermaid
sequenceDiagram
    participant App as Our App
    participant CL as Cache layer
    participant R as Redis
    participant DB as Database
    App->>CL: get product:1
    CL->>R: GET product:1
    alt hit
        R-->>CL: value
    else miss
        R-->>CL: (nil), nothing found
        CL->>DB: loader reads the data
        DB-->>CL: row comes back
        CL->>R: SET product:1 with TTL
    end
    CL-->>App: returns the value
```

1. The app asks the **cache layer** for `product:1`.
2. The cache layer checks Redis. On a **hit**, it returns the value.
3. On a **miss**, the cache layer calls a **loader** function. The loader reads the database.
4. The cache layer stores the result in Redis **with a TTL**.
5. The cache layer returns the value to the app.

**Compared with cache-aside:** the steps are the same. The difference is **who** performs them: in cache-aside it's our business code; in read-through it's a reusable layer.

### Write path: pick one yourself

Read-through is **only about reading**. We still need a write path. There are three usual choices:

| Choice | What a write does | |
|---|---|---|
| **A. Evict on write** | Write to the database first, then delete the key. The next read misses and the loader reloads the new value. | This is what cache-aside does |
| **B. Write-through** | Update the database **and** the cache **synchronously**, through the cache layer | [Below](#3-write-through) |
| **C. Write-behind** | Update the cache **immediately**, the database **asynchronously** | [Below](#4-write-behind-write-back) |

### Pros and cons

| Pros | Cons |
|---|---|
| Business code is clean: no cache code in every method | We need a layer or a library |
| Loading logic lives in **one place**, so it's the same everywhere | The loader is tied to the cache, which makes per-key custom loading awkward |
| Fewer chances to forget a step | It's only about reads. Writes still need a plan. |
| If Redis is down, the app can still read the database (slower) | The first request for each key is still slow, and a burst of misses is still possible |

### Spring Boot: without abstraction

**The cache layer:**

```java
@Component
public class ReadThroughCacheLayer {

    private final StringRedisTemplate redis;

    public ReadThroughCacheLayer(StringRedisTemplate redis) {
        this.redis = redis;
    }

    public String get(String key, Duration ttl, Supplier<String> loader) {
        String cached = redis.opsForValue().get(key);      // 1. check Redis
        if (cached != null) {
            return cached;                                 // 2. hit: return from here
        }

        String value = loader.get();                       // 3. miss: the layer calls the loader
        if (value != null) {
            redis.opsForValue().set(key, value, ttl);      // 4. the layer fills Redis
        }
        return value;                                      // 5. return
    }
}
```

**The business service now has no Redis code at all:**

```java
@Service
public class ProductReadThroughService {

    private final ReadThroughCacheLayer cacheLayer;
    private final ProductDbService db;

    public ProductReadThroughService(ReadThroughCacheLayer cacheLayer, ProductDbService db) {
        this.cacheLayer = cacheLayer;
        this.db = db;
    }

    public String getPrice(Long id) {
        // key, TTL, loader
        return cacheLayer.get("product:" + id,
                Duration.ofSeconds(60),
                () -> db.findPrice(id).orElse(null));
    }
}
```

### Spring Boot: with abstraction

Spring already ships a cache layer: **`RedisCache`**, with this method:

```java
public <T> T get(Object key, Callable<T> valueLoader)
```

*"Return the cached value; on a miss, call `valueLoader`, store the result, and return it."* That's read-through.

With the same `CacheConfig` as in [Part 1](16-redis-as-cache-part-1.md#spring-boot-with-the-caching-abstraction) (`@EnableCaching` + `RedisCacheConfiguration` with a 60 s TTL):

```java
@Service
public class ProductCacheService {

    private final CacheManager cacheManager;
    private final ProductDbService db;

    public ProductCacheService(CacheManager cacheManager, ProductDbService db) {
        this.cacheManager = cacheManager;
        this.db = db;
    }

    public String getPrice(Long id) {
        // get the RedisCache object by its logical cache name
        Cache redisCache = cacheManager.getCache("product");

        // key + loader
        return redisCache.get(id, () -> db.findPrice(id).orElseThrow());
    }
}
```

> If the loader throws (here: `orElseThrow()` when the product doesn't exist), Spring wraps it in a `Cache.ValueRetrievalException` and **nothing is cached**.

---

## 3. Write-Through

- In cache-aside, a write **deletes** the cache entry, so the next read is always a **miss** (slow).
- Write-through fixes this: on every write, the new value goes into the **database and the cache synchronously**, so the cache is already fresh when the next read comes.

### Write path

```mermaid
sequenceDiagram
    participant App as Our App
    participant CL as Cache layer
    participant DB as Database
    participant R as Redis
    App->>CL: save product
    CL->>DB: write to DB
    DB-->>CL: saved
    CL->>R: SET with TTL
    R-->>CL: OK
    CL-->>App: done
```

1. The app sends the new price to the cache layer.
2. The cache layer writes it to the **database**. The database is still the source of truth.
3. If the database write worked, the cache layer writes the **same value to Redis** (with a TTL).
4. The cache layer tells the app the write is done.

The app **waits for both writes**. That's why it's called *"through"*: the data goes **through the cache** on its way to the database.

**Read path:** write-through describes only the write path. For reads, pair it with cache-aside or read-through.

### Pros and cons

| Pros | Cons |
|---|---|
| The cache is **fresh** right after a write | Every write is **slower**: it waits for two systems |
| Reads after writes are always **hits** | Data that is written but never read **fills the cache for nothing** (keep a TTL) |
| Simple to understand | The two writes are **not atomic**, so consistency is harder to guarantee |

### Architecture questions

**Normal order: database first, then Redis.**

| What fails | State afterwards | What to do |
|---|---|---|
| **Step 1:** the database write fails | Nothing changed | Return the error. **Don't touch Redis.** |
| **Step 2:** the Redis write fails | DB has the new data; Redis has the **old** data, or nothing | The data **is** saved, so don't report a failure to the user. **Delete the key** (best effort) and log it. The TTL is the safety net. |
| The database write **times out, but really committed** | You don't know the result | **Delete the key.** Never put a value in Redis when the result is unknown. |

**The opposite order (Redis first, then the database): avoid it.**

| What fails | State afterwards | What to do |
|---|---|---|
| Redis works, then the database write fails | Redis holds data that was **never saved**. Readers see it, then it disappears when the TTL ends. | Undo the Redis write by deleting the key. The undo can fail too, so this order is risky. |

### Spring Boot: without abstraction

**The cache layer:**

```java
@Component
public class WriteThroughCacheLayer {

    private final StringRedisTemplate redis;

    public WriteThroughCacheLayer(StringRedisTemplate redis) {
        this.redis = redis;
    }

    public void put(String key, String value, Duration ttl, Runnable dbWriter) {
        dbWriter.run();                                  // 1. database first: if it throws, we stop here
        redis.opsForValue().set(key, value, ttl);        // 2. then Redis
    }
}
```

**The business service:**

```java
@Service
public class ProductWriteThroughService {

    private final WriteThroughCacheLayer cacheLayer;
    private final ProductDbService db;

    public ProductWriteThroughService(WriteThroughCacheLayer cacheLayer, ProductDbService db) {
        this.cacheLayer = cacheLayer;
        this.db = db;
    }

    public void savePrice(Long id, String price) {
        // key, value, TTL, database writer
        cacheLayer.put("product:" + id, price,
                Duration.ofSeconds(60),
                () -> db.updatePrice(id, price));
    }
}
```

> *(Fixed from the course code: `savePrice` is `void`, so it can't `return cacheLayer.put(...)`, and the lambda had an extra `;` before the closing parenthesis.)*

### Spring Boot: with abstraction (@CachePut)

```java
@Service
public class ProductCacheService {

    private final ProductDbService db;

    public ProductCacheService(ProductDbService db) {
        this.db = db;
    }

    @CachePut(cacheNames = "product", key = "#id")
    public String savePrice(Long id, String price) {
        db.updatePrice(id, price);
        return price;                    // this return value is what goes into the cache
    }
}
```

From the [`CacheInterceptor` flow](16-redis-as-cache-part-1.md#inside-cacheinterceptor-one-flow-for-all-three-annotations):

1. It **first invokes the original method** (writes the database).
2. **Then** it updates the cache with the return value.

### The gap: @Transactional + @CachePut

```java
@Transactional
@CachePut(cacheNames = "product", key = "#id")
public String savePrice(Long id, String price) {
    db.updatePrice(id, price);
    return price;
}
```

> *"`@CachePut` only runs after the method, so the DB is updated first and then the cache is written. Safe, right?"*

**Is it?** The problem:

1. There are **two interceptors** on one method: `CacheInterceptor` and `TransactionInterceptor`.
2. Both have the **same default precedence** (`LOWEST_PRECEDENCE`).
3. So Spring **doesn't guarantee which one wraps the other**.

**Case 1: `CacheInterceptor` wraps `TransactionInterceptor`** ✅

```java
// CacheInterceptor
{
    // TransactionInterceptor
    {
        beginTransaction();
        result = savePrice(id, price);   // original method
        commitTransaction();
    }
    cache.put(id, result);               // transaction already committed: safe
}
```

The transaction is **committed** before we put the value in Redis. DB first, then Redis.

**Case 2: `TransactionInterceptor` wraps `CacheInterceptor`** ❌

```java
// TransactionInterceptor
{
    beginTransaction();
    // CacheInterceptor
    {
        result = savePrice(id, price);   // original method
        cache.put(id, result);           // Redis written BEFORE the commit!
    }
    commitTransaction();                 // what if this fails and rolls back?
}
```

If the commit fails and the transaction **rolls back**, the DB keeps the **old** data while Redis has the **new** data.

**Two ways to prevent this:**

**1. Set the order manually.** A lower `order` value means higher precedence, i.e. the **outer** interceptor. Make caching the outer one:

```java
@EnableCaching(order = 1)
@EnableTransactionManagement(order = 2)
```

**2. Use a transaction-aware cache manager** (more robust):

```java
@Bean
public RedisCacheManager cacheManager(RedisConnectionFactory connFactory,
                                      RedisCacheConfiguration conf) {
    return RedisCacheManager.builder(connFactory)
            .cacheDefaults(conf)
            .transactionAware()
            .build();
}
```

`.transactionAware()` **defers cache puts and normal evictions until the active transaction commits successfully**. On rollback, they're simply dropped.

---

## 4. Write-Behind (Write-Back)

**The problem with write-through:** writes are slow, because the app waits for the database. Some systems write very often (page-view counters, likes, game scores). A database that must save every single update becomes the bottleneck.

**Solution:** write-behind makes writes fast. The app writes **only to Redis** and gets an answer at once. The database is updated **later, in the background** (asynchronously).

### Write path

```mermaid
sequenceDiagram
    participant App as Our App
    participant R as Redis
    participant Q as Queue (SQS)
    participant W as Worker
    participant DB as Database
    App->>R: INCR views:1
    App->>Q: send message "views:1 changed"
    Note over App: return to the caller immediately
    rect rgb(245, 240, 225)
    Note over Q,DB: background task
    W->>Q: receive messages
    Q-->>W: views:1
    W->>R: GET views:1
    R-->>W: 501
    W->>DB: UPDATE row SET views = 501
    W->>Q: delete message
    end
```

1. The app writes the new value to **Redis**. This takes about a millisecond.
2. The app also puts a note *"this key changed"* into a **queue**, then returns to the caller. The caller does **not** wait for the database.
3. A **background worker** takes notes from the queue (one by one, or in batches).
4. The worker reads the **latest value from Redis** and writes it to the database.
5. The worker marks the notes as done (deletes the messages).

The database is updated **"behind"** the write, after the answer was already sent.

### Pros and cons

| Pros | Cons |
|---|---|
| **Very fast writes.** The app never waits for the database. | The database is **behind** Redis: **eventual consistency** |
| Absorbs **bursts** of writes and protects the database (the worker can batch) | Many moving parts (Redis, queue, worker, DB), so it's harder to build and **debug** |
| The database can be down for a short time and the app still works | Redis now holds data that isn't saved anywhere else **yet** |

### Architecture questions

#### Redis crashes before the worker flushed

| Time | Event | Redis | Queue | Database |
|---|---|---|---|---|
| T1 | Initial state | 500 | 0 | 500 |
| T2 | A user views the page. The app does `INCR` and sends a message. | 501 | 1 | 500 |
| T3 | The app answers the user with success | 501 | 1 | 500 |
| T4 | Redis crashes and restarts **empty** (no persistence) | *empty* | 1 | 500 |
| T5 | The worker gets the message, finds no value in Redis, skips it and deletes the message | *empty* | 0 | 500 |
| T6 | Another user views the page. `INCR` on a missing key starts at **1**. | 1 | 1 | 500 |
| T7 | The worker writes **1** | 1 | 0 | **1** ❌ |

The count of 501 is lost and the database is overwritten with 1.

**What to do:** turn on **AOF persistence** with `appendfsync everysec`: Redis syncs its append-only file to disk about **every second**. After a crash, Redis reloads almost everything from the AOF; at most about **the last second** of writes may be lost. (Use a Redis that holds write-behind data like a **database**, not like a disposable cache.)

#### Other failures

| What fails | What happens, and what to do |
|---|---|
| **The value is written to Redis but sending the message fails** | The DB isn't updated for that key.<br/>• The **next** change of that product sends a new message, and the worker writes the latest value. A product that changes often **repairs itself**.<br/>• For rarely changed products, run a small job every few minutes that copies recent Redis values to the database. |
| **Redis evicts the key before the worker reads it** | **Never let these keys be evicted.** Use a separate Redis (with `noeviction`) for them, or put the value **inside the message** so the worker doesn't need Redis. |
| **The worker crashes after the DB write, before deleting the message** | SQS delivers the message again after the **visibility timeout**, and the DB is written twice. Make the update **idempotent**: our worker writes the **absolute value**, so a repeat gives the same result. |
| **The worker crashes after receiving the message, before the write** | All good. The message stays hidden until the visibility timeout ends, then comes back and a worker handles it. The DB is just behind for that time. |
| **The work takes longer than the visibility timeout** | SQS gives the message to a **second** worker while the first is still busy, and both write the same row. Set the visibility timeout **longer than the longest work**, and keep the write idempotent. |
| **Messages arrive out of order** | A standard queue doesn't keep order. Our worker doesn't read the value from the message; it reads the **latest value from Redis**, so order doesn't matter. Keep it that way. If you put the value inside the message, you need a **FIFO queue** or a **version check**. |
| **The database is down for a long time** | Every try fails and messages come back again and again. After `maxReceiveCount` tries, SQS moves each one to the **dead-letter queue (DLQ)**. |
| **One bad message fails every time (a poison message)** | It's retried until `maxReceiveCount`, then moved to the **DLQ**. The other messages are not blocked for long. |

### Spring Boot code

There's **no Spring caching annotation** for write-behind, so we build it ourselves. The application has **no DB call at all**:

```java
@Component
public class WriteBehindCache {

    private final StringRedisTemplate redis;
    private final SqsTemplate sqsTemplate;          // Spring Cloud AWS

    public WriteBehindCache(StringRedisTemplate redis, SqsTemplate sqsTemplate) {
        this.redis = redis;
        this.sqsTemplate = sqsTemplate;
    }

    public long increment(String key) {
        Long value = redis.opsForValue().increment(key);       // 1. write to Redis
        sqsTemplate.send("views-queue", key);                  // 2. push "this key changed" to the queue
        return value;
    }
}
```

```java
@Service
public class ProductWriteBehindService {

    private final WriteBehindCache cache;

    public ProductWriteBehindService(WriteBehindCache cache) {
        this.cache = cache;
    }

    public long addView(Long productId) {
        return cache.increment("views:" + productId);
    }
}
```

**The worker** (not shown in the course PDF; a minimal sketch):

```java
@Component
public class ViewsFlushWorker {

    private final StringRedisTemplate redis;
    private final ProductDbService db;

    public ViewsFlushWorker(StringRedisTemplate redis, ProductDbService db) {
        this.redis = redis;
        this.db = db;
    }

    @SqsListener("views-queue")                 // message is deleted only if this returns normally
    public void flush(String key) {
        String value = redis.opsForValue().get(key);            // latest value, so order doesn't matter
        if (value != null) {
            Long productId = Long.valueOf(key.substring("views:".length()));
            db.setViews(productId, Long.parseLong(value));      // absolute value = idempotent
        }
    }
}
```

---

## All four strategies side by side

| | Cache-Aside | Read-Through | Write-Through | Write-Behind |
|---|---|---|---|---|
| Covers | Reads + writes | Reads | Writes | Writes |
| Who talks to the DB | Our code | Cache layer (loader) | Cache layer | Background worker |
| Write latency | DB write + `DEL` | n/a | DB write + cache write | **Redis only** (fastest) |
| Cache after a write | Empty (next read misses) | n/a | **Fresh** | **Fresh** (it *is* the latest data) |
| Consistency | Short stale window | Same as its write path | Good, but two non-atomic writes | **Eventual** |
| Risk of losing writes | None (DB first) | None | None (DB first) | **Yes**, if Redis dies before the flush |
| Spring support | `@Cacheable` + `@CacheEvict` | `Cache.get(key, loader)` | `@CachePut` | None (build it) |

---

## Key takeaways

- **Read-Through:** the app talks only to a cache layer, which calls a **loader** on a miss. Same steps as cache-aside, but in one reusable place. In Spring: `Cache.get(key, valueLoader)`.
- Read-through covers only **reads**: pair it with evict-on-write, write-through or write-behind.
- **Write-Through:** write the **DB first, then the cache**, synchronously. Reads after writes are hits, but every write is slower. In Spring: `@CachePut`.
- If the Redis write fails after a good DB write, **delete the key** and rely on the TTL. If the DB result is unknown, delete; never cache it.
- `@Transactional` + `@CachePut` can write Redis **before the commit**. Fix it with `@EnableCaching(order = 1)` / `@EnableTransactionManagement(order = 2)`, or better, a **`transactionAware()`** `RedisCacheManager`.
- **Write-Behind:** write Redis + enqueue a note, return immediately; a worker updates the DB later. Fastest writes, but **eventual consistency** and real **data-loss risk**: use **AOF (`everysec`)**, `noeviction`, **idempotent** absolute writes, a long enough **visibility timeout**, and a **DLQ**.

---

[← Previous: Redis as a Cache Part 1](16-redis-as-cache-part-1.md) | [🏠 Index](README.md) | [Next: Redis as a Cache Part 3 →](18-redis-as-cache-part-3.md)
