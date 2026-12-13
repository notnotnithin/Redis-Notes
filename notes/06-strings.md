# 06 · Redis Data Types: Strings

[← Previous: RedisTemplate](05-redistemplate.md) | [🏠 Index](README.md) | [Next: Hashes →](07-hashes.md)

---

## Table of Contents

- [Redis data types: overview](#redis-data-types-overview)
- [Lab setup](#lab-setup)
- [What is a String?](#what-is-a-string)
- [Quick example](#quick-example)
- [String commands ↔ Spring methods](#string-commands--spring-methods)
- [Why INCR instead of GET + SET?](#why-incr-instead-of-get--set)
- [Common mistakes](#common-mistakes-with-strings)
- [Real-world uses](#real-world-uses)

---

## Redis data types: overview

Remember: Redis is an **in-memory, key-value data structure store**. But:

> - The **key** is always a **string**.
> - The **value** is where the **type** lives.

| Type | Think of it as | Typical use |
|---|---|---|
| **String** | A single value | Cache entries, counters, flags, locks |
| **Hash** | A Java `Map` / one table row | User profiles, objects with fields |
| **List** | A Java `LinkedList` | Queues, stacks, recent-items lists |
| **Set** | A Java `HashSet` | Tags, unique visitors, membership checks |
| **Sorted Set** | A set sorted by score | Leaderboards, rankings, priority queues |
| Bitmap | An array of bits | Daily active users, feature flags |
| HyperLogLog | An approximate counter of unique items | Unique-visitor counts with tiny memory |
| Geo | Locations (lat/long) | "Nearby" searches |
| Stream | An append-only log | Event streams, durable messaging |

These notes cover the five core types: **[Strings](06-strings.md)**, **[Hashes](07-hashes.md)**, **[Lists](08-lists.md)**, **[Sets](09-sets.md)** and **[Sorted Sets](10-sorted-sets.md)**.

---

## Lab setup

Start Redis in Docker (see [Installation](04-installation-and-running.md#option-b-run-redis-with-docker-recommended)):

```bash
docker run -d --name redis -p 6379:6379 redis
docker exec -it redis redis-cli
```

### Optional: a GUI with Redis Insight

**Redis Insight** (<https://redis.io/insight/>) is the free official GUI. It's great for *seeing* your keys, types and TTLs.

1. Download and install it.
2. Open Redis Insight.
3. **Add Redis Database** → connect to `127.0.0.1:6379` (our Docker container).

---

## What is a String?

- A String holds **one value under one key**.
- The value can be:
  - text (`"Shrayansh"`)
  - a number (`"100"`, which Redis can increment)
  - JSON (`"{\"id\":1,\"name\":\"Pen\"}"`)
  - binary data (even an image)
- Maximum size: **512 MB** per value.

> Internally Redis picks a compact encoding: `int` for numbers, `embstr` for short strings, `raw` for longer ones. Try `OBJECT ENCODING <key>`.

---

## Quick example

**redis-cli**

```text
127.0.0.1:6379> SET name "Shrayansh"
OK
127.0.0.1:6379> GET name
"Shrayansh"
```

**Spring Boot**

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redisTemplate;

    @GetMapping("/redis")
    public void test() {
        redisTemplate.opsForValue().set("name", "Shrayansh");
        redisTemplate.opsForValue().get("name");
    }
}
```

In Redis Insight, you can see the **key**, its **type** (STRING), size, TTL and the **value**:

![String key in Redis Insight](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/06-insight-string.png)

---

## String commands ↔ Spring methods

> In the table below `redis` is a `StringRedisTemplate`.

| Redis command | Spring method | What it does |
|---|---|---|
| `SET key value`<br/>e.g. `SET name "Shrayansh"` | `redis.opsForValue().set(key, value)` | Save a value (overwrites if it exists) |
| `SET key value EX 300`<br/>e.g. `SET otp 123456 EX 300` | `redis.opsForValue().set(key, value, Duration.ofSeconds(300))` | Save with an **expiry** (TTL in seconds) |
| `SET key value NX EX 30`<br/>e.g. `SET lock:order:101 "PROCESSING" NX EX 30` | `redis.opsForValue().setIfAbsent(key, value, Duration.ofSeconds(30))` | Save **only if the key doesn't exist**. Returns `false` if it already exists. Commonly used for **locks**. |
| `GET key` | `redis.opsForValue().get(key)` | Read a value (`null` if absent) |
| `INCR key`<br/>e.g. `SET views 100` then `INCR views` | `redis.opsForValue().increment(key)` | Add 1 (**atomic**) |
| `INCRBY key n` | `redis.opsForValue().increment(key, n)` | Add n (**atomic**) |
| `DECR key` | `redis.opsForValue().decrement(key)` | Subtract 1 (**atomic**) |
| `DECRBY key n` | `redis.opsForValue().decrement(key, n)` | Subtract n (**atomic**) |
| `MSET k1 v1 k2 v2`<br/>e.g. `MSET user:1:name "KJ" user:1:age 28 user:1:city "Delhi"` | `redis.opsForValue().multiSet(map)` | Save many keys in one go |
| `MGET k1 k2`<br/>e.g. `MGET user:1:name user:1:age user:1:city` | `redis.opsForValue().multiGet(List.of(k1, k2))` | Read many keys in one go |
| `DEL key` | `redis.delete(key)` *(on the template itself, not `opsForValue()`)* | Remove the key |
| `TTL key`<br/>e.g. `SET session:101 "ACTIVE" EX 300` then `TTL session:101` | `redis.getExpire(key)` *(on the template itself)* | Seconds left before expiry (`-1` = no expiry, `-2` = key doesn't exist) |

`multiSet` example:

```java
Map<String, String> userData = new HashMap<>();
userData.put("user:1:name", "KJ");
userData.put("user:1:age", "28");
userData.put("user:1:city", "Delhi");
redisTemplate.opsForValue().multiSet(userData);
```

### "What if two threads call SET at the same time?"

Remember from [Architecture](02-architecture-part-1.md#what-single-threaded-really-means): Redis **executes commands one at a time** on its main thread. Two `SET`s never interleave. One runs completely, then the other, and the **last one wins**.

---

## Why INCR instead of GET + SET?

❌ **Never do:** `GET` → add 1 in your app → `SET`

Two app instances doing this at the same time:

| Step | App A | App B | Value in Redis |
|---|---|---|---|
| 1 | `GET` → 10 | | 10 |
| 2 | | `GET` → 10 | 10 |
| 3 | compute 11 | | 10 |
| 4 | | compute 11 | 10 |
| 5 | `SET 11` | | 11 |
| 6 | | `SET 11` | **11** ❌ |

Two increments happened, but the value is **11 instead of 12**. One update was lost.

✅ **Use `INCR`.** The read-add-write happens **inside Redis as one atomic command**, so nothing can sneak in between:

```text
127.0.0.1:6379> SET views 10
OK
127.0.0.1:6379> INCR views     # App A
(integer) 11
127.0.0.1:6379> INCR views     # App B
(integer) 12
```

(More on this in [Atomicity & Transactions](12-atomicity-and-transactions.md).)

---

## Common mistakes with Strings

1. **Forgetting the TTL on cache keys.** The data lives forever and Redis memory fills up. Always ask: *"When should this key die?"*
2. **Storing a huge JSON blob for an object where you often change one field.** Rewriting the whole string every time is wasteful. Use a **[Hash](07-hashes.md)** instead.
3. **Using the wrong command for the key's type.** One key holds exactly one type at a time:

   ```text
   127.0.0.1:6379> SET user:1 "SJ"
   OK
   127.0.0.1:6379> LPUSH user:1 "x"
   (error) WRONGTYPE Operation against a key holding the wrong kind of value
   ```

   Check a key's type with `TYPE user:1`.

---

## Real-world uses

| Use | Commands |
|---|---|
| Caching a DB row / API response | `SET product:101 <json> EX 600` |
| OTPs, password-reset tokens | `SET otp:<phone> 123456 EX 300` |
| Page-view / like counters | `INCR post:42:views` |
| Simple distributed lock | `SET lock:job "<owner>" NX EX 30` |
| Rate limiting (fixed window) | `INCR rate:<user>:<minute>` + `EXPIRE` |

---

[← Previous: RedisTemplate](05-redistemplate.md) | [🏠 Index](README.md) | [Next: Hashes →](07-hashes.md)
