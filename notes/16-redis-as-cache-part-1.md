# 16 · Redis as a Cache Part 1: Caching Strategies and Cache-Aside

[← Previous: Amazon ElastiCache](15-elasticache.md) | [🏠 Index](README.md) | [Next: Redis as a Cache Part 2 →](17-redis-as-cache-part-2.md)

---

## Table of Contents

- [What we'll cover in the caching chapters](#what-well-cover-in-the-caching-chapters)
- [Why cache?](#why-cache)
- [Can Redis be used as a cache?](#can-redis-be-used-as-a-cache)
- [The four caching strategies](#the-four-caching-strategies)
- [1. Cache-Aside (Lazy Loading)](#1-cache-aside-lazy-loading)
  - [Read path](#read-path)
  - [Write path](#write-path)
  - [Pros and cons](#pros-and-cons)
  - [Questions from an architect's point of view](#questions-from-an-architects-point-of-view)
  - [Spring Boot: without abstraction](#spring-boot-without-abstraction)
  - [Spring Boot: with the caching abstraction](#spring-boot-with-the-caching-abstraction)
- [How Spring's caching works internally](#how-springs-caching-works-internally)
  - [AOP in one minute](#aop-in-one-minute)
  - [Step 1: @EnableCaching wires up the proxy](#step-1-enablecaching-wires-up-the-proxy)
  - [Step 2: CacheManager and RedisCacheConfiguration](#step-2-cachemanager-and-rediscacheconfiguration)
  - [Step 3: the annotations and the Redis key](#step-3-the-annotations-and-the-redis-key)
  - [Inside CacheInterceptor: one flow for all three annotations](#inside-cacheinterceptor-one-flow-for-all-three-annotations)
  - [Where do we tell Spring which pattern we want?](#where-do-we-tell-spring-which-pattern-we-want)
- [Key takeaways](#key-takeaways)

---

## What we'll cover in the caching chapters

| Chapter | Topics |
|---|---|
| **16 (this one)** | Redis as a cache, the four caching strategies, **Cache-Aside** in depth, Spring's caching internals |
| [17](17-redis-as-cache-part-2.md) | **Read-Through**, **Write-Through**, **Write-Behind** |
| [18](18-redis-as-cache-part-3.md) | **Cache Stampede** (thundering herd), **Cache Penetration**, **Cache Avalanche** |

---

## Why cache?

**Problem: the database is slow and shared.** An application typically reads from a database (like RDS) on every request.

- A database read costs **milliseconds** (disk, network, query work).
- Many users ask for **the same data again and again** (a product page, a user profile, a config value).
- So the database becomes the **bottleneck**.

**Solution: caching.** A cache is a small, very fast store that keeps **copies** of data we read often. It lives in **memory (RAM)**.

```mermaid
sequenceDiagram
    participant App as Spring Boot App
    participant C as Cache
    participant DB as Database
    App->>C: GET product:42
    C-->>App: MISS (no data)
    App->>DB: SELECT product 42
    DB-->>App: row (in 2 seconds)
    App->>C: SET product:42 (with expiry)
    Note over App,C: the next request for product 42 is a HIT, answered in about 1 ms
```

| Term | Meaning | Result |
|---|---|---|
| **Cache hit** | The data **was** in the cache | Fast answer, database not touched |
| **Cache miss** | The data was **not** in the cache | Read the database, save a copy in the cache, return it |
| **Hit ratio** | hits ÷ (hits + misses) | The one number that says whether your cache is useful. **90%+** is healthy for read-heavy data. |

---

## Can Redis be used as a cache?

**Yes. Redis has every feature a cache needs:**

| Feature | Why it matters for a cache | Covered in |
|---|---|---|
| **Stores data in RAM** | Reads and writes take well under a millisecond on the server | [01](01-what-is-redis.md) |
| **Key-value** | `GET key` / `SET key value` are fast and don't depend on how many keys exist | [03](03-architecture-part-2.md) |
| **TTL (time to live)** | `EXPIRE` or `SET … EX` removes a key by itself when time runs out | [06](06-strings.md) |
| **Eviction** | When memory is full, Redis removes old keys by itself | [12](12-memory-management-part-2.md) |
| **Atomicity** | Two clients can't break one command in half | [13](13-atomicity-and-transactions.md) |
| **Shared among instances** | One Redis is shared by **every** instance of our app. A cache inside the JVM (like a `HashMap`) is private to one instance. | [01](01-what-is-redis.md) |

---

## The four caching strategies

When Redis sits next to a primary database, we have to answer a few design questions:

- How do we keep the **cache and the database consistent**?
- **Who** reads from the database on a cache miss: our code, or the cache layer?
- **When and how** is data put into the cache?
- **When** is the database updated on a write?

The answers give us four common strategies:

```mermaid
flowchart TD
    S[Caching strategies] --> CA["Cache-Aside<br/>(app loads on miss, deletes on write)"]
    S --> RT["Read-Through<br/>(cache layer loads on miss)"]
    S --> WT["Write-Through<br/>(write DB and cache together)"]
    S --> WB["Write-Behind<br/>(write cache now, DB later)"]
```

| Strategy | Read or write? | In one line |
|---|---|---|
| **Cache-Aside** | Both | The app talks to both. It fills the cache on a miss and deletes the entry on a write. |
| **Read-Through** | Read | The app talks only to a cache layer, which loads from the DB on a miss. |
| **Write-Through** | Write | Every write goes to the DB and the cache **synchronously**. |
| **Write-Behind** | Write | Every write goes to the cache **now** and to the DB **later**, in the background. |

Read-Through, Write-Through and Write-Behind are in [Part 2](17-redis-as-cache-part-2.md).

---

## 1. Cache-Aside (Lazy Loading)

- **"Aside"** means the cache sits **beside** the database, and **our application talks to both** of them.
- It's also called **Lazy Loading**: the cache starts **empty** and is filled **only when someone asks for the data**. Nothing is loaded in advance.

This is by far the most common pattern (we first met it in [chapter 01](01-what-is-redis.md#use-case-1-as-a-cache)).

### Read path

```mermaid
sequenceDiagram
    participant R as Redis
    participant App as Our App
    participant DB as Database
    App->>R: GET product:1
    alt cache hit
        R-->>App: product
        Note over App: return it, database not used
    else cache miss
        R-->>App: (nil), nothing found
        App->>DB: read product 1
        DB-->>App: row comes back
        App->>R: SET product:1 with a TTL
    end
    Note over App: return the product
```

1. The app asks Redis for `product:1`.
2. If Redis has it (**hit**), the app returns it. The database is not used.
3. If Redis doesn't have it (**miss**), the app reads the product from the database.
4. The app stores the product in Redis **with a TTL**.
5. The app returns the product.

### Write path

```mermaid
sequenceDiagram
    participant R as Redis
    participant App as Our App
    participant DB as Database
    App->>DB: write the new data
    DB-->>App: saved
    App->>R: DEL product:1
    R-->>App: key removed
    Note over App,R: next read is a miss and re-fills Redis from the DB
```

1. The app writes the new data to the **database first**. The database is the **source of truth**, so it always goes first.
2. The app **deletes** the key `product:1` from Redis.
3. The next read is a miss. It loads the fresh data from the database and fills the cache again.

> 💡 **Why delete instead of updating the cache?** Two concurrent writers could update the DB in one order and the cache in the other, leaving the cache permanently wrong. A delete can't be "out of order": the next read always loads the latest row.

### Pros and cons

| Pros | Cons |
|---|---|
| Simple | The **first** request for each key is always slow (**cold cache**), because loading is lazy |
| The cache holds only data that was **really asked for** | Our code must follow the steps **in every place**. One missed delete gives stale data. |
| If Redis is down, the app can still read the database (slower) | Between a database write and the cache delete, readers can get **old data** |
| A bad cache entry is repaired simply by **deleting** it | A burst of misses for one key can hit the database all at once (see [cache stampede](18-redis-as-cache-part-3.md#cache-stampede-thundering-herd)) |

### Questions from an architect's point of view

#### Read path: what can fail?

| What fails | What to do |
|---|---|
| **Redis is down** | Catch the error and treat it as a **miss**. Read the database. |
| **The database read fails on a miss** | Return an error or a fallback. **Never cache an error.** |
| **Redis fails on the `SET` after a good database read** | Ignore it and log it. The next request will try again. |

#### Write path: what can fail?

| What fails | What happens, and what to do |
|---|---|
| **The database write fails** | An exception. The cache wasn't touched, so all good. |
| **The database write works, but the cache delete fails** (Redis down or timeout) | The DB has the new value; Redis keeps the old one **until its TTL ends**.<br/>• Retry the delete.<br/>• The **TTL is the safety net**.<br/>If stale data is not acceptable at all, use one of the two designs below. |
| **We delete first and write the database second** (wrong order) | Between the delete and the DB write, a reader misses, reads the **old** row and refills the cache with the old value. So **always write the database first, then delete.** |
| **The database write times out, but really committed** | We don't know the result. **Delete the key anyway.** A delete is always safe. |
| **A reader loads from a lagging database replica** | After our delete, a reader caches the old row from a replica that hasn't caught up. Read from the **primary** right after a write, or use the **delayed second delete**. |

**When stale data is never acceptable:**

- **Outbox table.** In the **same database transaction** as the business write, insert a row `cache_invalidation(key)`. A small job reads these rows, deletes the keys in Redis and marks the rows done. If a delete fails, the row stays and the job tries again. The invalidation can't be lost, because it was committed together with the data.
- **CDC (Change Data Capture).** A tool such as **Debezium** reads the database's log and publishes every change as an event. A listener deletes the matching key. The application code doesn't even need to remember to delete.

**Delayed second delete** (for replica lag):

1. Update the **primary** database.
2. Delete the cache key.
3. Wait a short time (say **500 ms**, or your replication lag).
4. Delete the same cache key **again**.

The second delete can be scheduled **asynchronously** so the writer doesn't block the HTTP response.

> ⚠️ This **reduces** the chance of stale data but does **not** guarantee strong consistency.

```mermaid
sequenceDiagram
    participant W as Writer
    participant P as DB primary
    participant R as Redis
    participant Rd as Reader
    participant Rp as DB replica (lagging)
    W->>P: UPDATE product 1
    W->>R: DEL product:1
    Rd->>R: GET product:1 (miss)
    Rd->>Rp: read product 1
    Rp-->>Rd: OLD row (replica not caught up)
    Rd->>R: SET product:1 OLD value
    Note over W: wait about 500 ms (async)
    W->>R: DEL product:1 again
    Note over R: stale entry removed, next read loads the new row
```

### Spring Boot: without abstraction

We write the cache-aside steps ourselves with `StringRedisTemplate`:

```java
@Service
public class ProductCacheAsideService {

    private final StringRedisTemplate redis;
    private final ProductDbService db;

    public ProductCacheAsideService(StringRedisTemplate redis, ProductDbService db) {
        this.redis = redis;
        this.db = db;
    }

    // Read path
    public Optional<String> getPrice(Long id) {
        String key = "product:" + id;

        String cached = redis.opsForValue().get(key);         // 1. ask the cache
        if (cached != null) {
            return Optional.of(cached);                       // 2. hit
        }

        Optional<String> price = db.findPrice(id);            // 3. miss: ask the database
        price.ifPresent(p ->
                redis.opsForValue().set(key, p, Duration.ofSeconds(60)));   // 4. fill the cache with a TTL
        return price;
    }

    // Write path
    public void updatePrice(Long id, String price) {
        db.updatePrice(id, price);                            // 1. database first
        redis.delete("product:" + id);                        // 2. then delete the cache entry
    }
}
```

> For production, wrap the Redis calls in `try/catch` so a Redis outage becomes a cache miss instead of an error (see the read-path table above).

### Spring Boot: with the caching abstraction

Spring can do all of this for us. We only provide the settings (TTL, serialization…):

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {
        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofSeconds(60))
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new StringRedisSerializer()));
    }
}
```

Now the cache code is just **two annotations**:

```java
@Service
public class ProductCacheAsideService {

    private final ProductDbService db;

    public ProductCacheAsideService(ProductDbService db) {
        this.db = db;
    }

    @Cacheable(cacheNames = "product", key = "#id")         // read path
    public Optional<String> getPrice(Long id) {
        return db.findPrice(id);
    }

    @CacheEvict(cacheNames = "product", key = "#id")        // write path
    public void updatePrice(Long id, String price) {
        db.updatePrice(id, price);
    }
}
```

- `@Cacheable`: look in the cache first. On a hit, **skip the method**. On a miss, run the method and store its result.
- `@CacheEvict`: run the method, then **delete** the cache entry.

> ⚠️ **Self-invocation gotcha:** the annotations only work when the method is called **through the Spring proxy**, i.e. from another bean. If `getPrice()` is called from another method of the **same** class, the cache is silently skipped.

---

## How Spring's caching works internally

### AOP in one minute

To connect the dots, we need a quick recap of **AOP (Aspect-Oriented Programming)**:

```java
@Aspect
public class MyAspect {

    @Around("@annotation(MyAnnotation)")                 // pointcut: WHICH methods
    public Object advice(ProceedingJoinPoint jp) throws Throwable {
        // advice: WHAT to do around them
        return jp.proceed();
    }
}
```

- **Pointcut** (the matching condition): here, *any method annotated with `@MyAnnotation`*.
- **Advice**: the logic that runs whenever a matched method is invoked through the **AOP proxy**.
  - `@Before`: advice logic → method execution
  - `@After`: method execution → advice logic
  - `@Around`: advice logic before → (optional) method execution → advice logic after

**Spring's caching abstraction is built on AOP.**

### Step 1: @EnableCaching wires up the proxy

```mermaid
flowchart TD
    EC["@EnableCaching"] --> PCC["ProxyCachingConfiguration (bean)"]
    PCC --> ADV["BeanFactoryCacheOperationSourceAdvisor"]
    ADV --> PC["Pointcut: CacheOperationSourcePointcut<br/>matches @Cacheable, @CacheEvict, @CachePut"]
    ADV --> AD["Advice (@Around): CacheInterceptor"]
```

Whenever a method annotated with `@Cacheable`, `@CacheEvict` or `@CachePut` is invoked **through the AOP proxy**, the call is intercepted by the **`CacheInterceptor`**, which runs the caching logic.

```mermaid
flowchart LR
    C["Client calls getPrice()<br/>or updatePrice()"] --> P["AOP proxy<br/>intercepts the call"]
    P --> CI["CacheInterceptor.invoke(MethodInvocation)"]
    CI --> M["original method<br/>(only if needed)"]
```

### Step 2: CacheManager and RedisCacheConfiguration

```mermaid
classDiagram
    class CacheInterceptor
    class CacheManager {
        <<interface>>
        getCache(name)
    }
    class Cache {
        <<interface>>
        get(key)
        put(key, value)
        evict(key)
    }
    class RedisCacheManager {
        createRedisCache()
    }
    class CaffeineCacheManager
    class RedisCache
    class CaffeineCache
    CacheInterceptor --> CacheManager : uses
    CacheManager <|.. RedisCacheManager
    CacheManager <|.. CaffeineCacheManager
    Cache <|.. RedisCache
    Cache <|.. CaffeineCache
    RedisCacheManager --> RedisCache : manages
    CaffeineCacheManager --> CaffeineCache : manages
```

- `CacheInterceptor` talks to a **`CacheManager`**, which hands out **`Cache`** objects by name (`"product"`).
- With Redis on the classpath, Spring Boot auto-creates a **`RedisCacheManager`**. Its `createRedisCache()` uses our **`RedisCacheConfiguration`** bean (TTL, serializers, key prefix).
- Swapping Redis for Caffeine (an in-JVM cache) means swapping the `CacheManager`. The annotations don't change.

To use your own cache manager, declare the bean yourself:

```java
@Bean
public CacheManager cacheManager() {
    return new MyCacheManager();
}
```

### Step 3: the annotations and the Redis key

```java
@Cacheable(cacheNames = "product", key = "#id")
public Optional<String> getPrice(Long id) { ... }
```

The Redis key is built as:

```text
Redis key = cacheName + "::" + key   →   product::101
```

That's the default. To change the separator (e.g. to match the `product:101` style used elsewhere in these notes):

```java
RedisCacheConfiguration.defaultCacheConfig()
        .computePrefixWith(cacheName -> cacheName + ":");     // → product:101
```

> 💡 `Optional` return types are unwrapped: Spring caches the **value inside** the `Optional`, and caches an empty `Optional` as `null` (which matters for [cache penetration](18-redis-as-cache-part-3.md#cache-penetration)).

### Inside CacheInterceptor: one flow for all three annotations

Simplified from Spring's `CacheAspectSupport`, the same `execute` method handles all three annotations:

```java
public Object execute(MethodInvocation method) {
    // 1. Process early evictions (@CacheEvict with beforeInvocation = true)
    processCacheEvicts(contexts);

    // 2. Check the cache, only for @Cacheable operations
    Object cacheHit = findCachedValue(contexts);

    // 3. Decide whether to execute the original method
    Object returnValue;
    if (cacheHit != null && !hasCachePut(contexts)) {
        returnValue = unwrapCacheValue(cacheHit);          // hit: skip the method
    } else {
        returnValue = invoker.invoke();                    // miss (or @CachePut): run the method
    }

    // 4. Update the cache on a @Cacheable miss
    if (cacheHit == null) {
        processCacheablePuts(contexts, returnValue);
    }

    // 5. Process explicit @CachePut operations
    processCachePuts(contexts, returnValue);

    // 6. Process late evictions (@CacheEvict with beforeInvocation = false, the default)
    processCacheEvicts(contexts);

    return returnValue;
}
```

How each annotation travels through it:

| Annotation | Steps that do something | Result |
|---|---|---|
| **`@CacheEvict`** (default) | 3 → run the method, **6** → delete the entry | Entry deleted **after** the method succeeds |
| **`@CacheEvict(beforeInvocation = true)`** | **1** → delete the entry, 3 → run the method | Entry deleted **before** the method runs (even if it then fails) |
| **`@Cacheable`** | **2** → read the cache. Hit: **3** returns the cached value and the method is **not** called. Miss: **3** runs the method, **4** stores the result. | Classic read-through-the-cache |
| **`@CachePut`** | **3** → always run the method, **5** → store its result | Cache updated with the fresh value |

**Why does step 3 check `!hasCachePut(...)`?** When only `@CachePut` is used, no lookup happens, so `cacheHit` is always `null` anyway. But Spring allows **several cache annotations on one method**:

```java
@Cacheable(cacheNames = "product", key = "#id")
@CachePut(cacheNames = "productDetails", key = "#id")
public Optional<String> getPrice(Long id) {
    return db.findPrice(id);
}
```

Here `@Cacheable` might find a hit. The `!hasCachePut` check makes sure the method **still runs**, so `@CachePut` always gets a fresh value.

### Where do we tell Spring which pattern we want?

> *"We implemented cache-aside with `@Cacheable` + `@CacheEvict`. Don't we need to tell Spring anywhere which pattern we want?"*

No. Spring gives us three building blocks:

- **`@Cacheable`**: read from the cache, load on a miss
- **`@CachePut`**: always run the method, then write the result to the cache
- **`@CacheEvict`**: delete from the cache

**The pattern is whichever combination we put on our methods.** `@Cacheable` + `@CacheEvict` = cache-aside; `@CachePut` on writes = write-through ([Part 2](17-redis-as-cache-part-2.md#3-write-through)).

---

## Key takeaways

- A cache keeps **copies** of frequently read data in RAM. Measure it by its **hit ratio** (aim for 90%+ on read-heavy data).
- Redis is a natural cache: RAM speed, O(1) key lookups, **TTL**, **eviction**, atomic commands, and **shared** by every app instance.
- Four strategies: **Cache-Aside**, **Read-Through**, **Write-Through**, **Write-Behind**.
- **Cache-Aside**: read → miss → load from DB → `SET` with TTL. Write → **DB first, then `DEL`** (never the other way round).
- The TTL is the **safety net** for a failed delete. For stronger guarantees use an **outbox table** or **CDC**. For replica lag, read from the primary or use a **delayed second delete**.
- Never cache errors. Treat Redis failures on reads as **misses**.
- In Spring, `@EnableCaching` + `RedisCacheConfiguration` + `@Cacheable`/`@CacheEvict` implement cache-aside with no Redis code. Default key: `cacheName::key`.
- Internally it's **AOP**: a proxy routes annotated calls to **`CacheInterceptor`**, which runs one flow (early evict → lookup → maybe invoke → put → late evict). Calls from **inside the same class** bypass it.

---

[← Previous: Amazon ElastiCache](15-elasticache.md) | [🏠 Index](README.md) | [Next: Redis as a Cache Part 2 →](17-redis-as-cache-part-2.md)
