# 07 · Redis Data Types: Hashes

[← Previous: Strings](06-strings.md) | [🏠 Index](README.md) | [Next: Lists →](08-lists.md)

---

## Table of Contents

- [What is a Hash?](#what-is-a-hash)
- [Quick example](#quick-example)
- [Hash commands ↔ Spring methods](#hash-commands--spring-methods)
- [Common mistakes](#common-mistakes-with-hashes)
- [HSCAN: reading big hashes safely](#hscan-reading-big-hashes-safely)
- [How a Hash is stored internally](#how-a-hash-is-stored-internally)
- [Real-world uses](#real-world-uses)

---

## What is a Hash?

- A Hash stores **many field → value pairs under one key**.
- Think of it as **one row of a table** or a Java **`Map<String, String>`**.

```
Key: user:101
  ├── name       → "SJ"
  ├── email      → "support@example.com"
  ├── city       → "Delhi"
  └── loginCount → "3"
```

**Why not a JSON String?** With a Hash we can read or update **one field** (`HGET`, `HSET`, `HINCRBY`) without reading and rewriting the whole object. (See the *in-place update* idea in [What is Redis](01-what-is-redis.md#3-data-structure-store).)

---

## Quick example

**redis-cli**

```text
127.0.0.1:6379> HSET user:101 name "SJ" city "Delhi" loginCount 3
(integer) 3
127.0.0.1:6379> HGET user:101 name
"SJ"
```

> `HSET` returns the number of **new** fields added.

**Spring Boot**

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redisTemplate;

    @GetMapping("/redis")
    public void test() {
        redisTemplate.opsForHash().put("user:101", "name", "SJ");
        redisTemplate.opsForHash().get("user:101", "name");
    }
}
```

> `StringRedisTemplate` is a good fit when keys **and** hash fields/values are all Strings. For other types, configure `setHashKeySerializer` / `setHashValueSerializer` on your own `RedisTemplate` (see [RedisTemplate](05-redistemplate.md#2-serialization)).

In Redis Insight, a Hash appears with its fields listed as a table:

![Hash key in Redis Insight](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/07-insight-hash.png)

---

## Hash commands ↔ Spring methods

> `redis` = `StringRedisTemplate`. All methods below are on `redis.opsForHash()` unless noted.

| Redis command | Spring method | What it does |
|---|---|---|
| `HSET key f v`<br/>e.g. `HSET user:101 city "Delhi"` | `put(key, f, v)`<br/>e.g. `put("user:101", "city", "Delhi")` | Save one field |
| `HSET key f v` + `EXPIRE key 300` | `put(key, f, v)` + `redis.expire(key, Duration.ofSeconds(300))` | Save a field and give the **whole key** a 300-second expiry |
| `HSETNX key f v` | `putIfAbsent(key, f, v)` | Save the field only if it doesn't exist yet |
| `HSET key f1 v1 f2 v2`<br/>e.g. `HSET user:101 name "KJ" age 30` | `putAll(key, map)`<br/>e.g. `putAll("user:101", Map.of("name","KJ","age","30"))` | Set many fields at once |
| `HGET key f`<br/>e.g. `HGET user:101 name` | `get(key, f)` | Read one field |
| `HMGET key f1 f2`<br/>e.g. `HMGET user:101 name age` | `multiGet(key, List.of(f1, f2))` | Read some fields |
| `HGETALL key` | `entries(key)` | Read all fields and values |
| `HKEYS key` | `keys(key)` | Read only the field names |
| `HVALS key` | `values(key)` | Read only the values |
| `HEXISTS key f` | `hasKey(key, f)` | Does the field exist? |
| `HLEN key` | `size(key)` | Number of fields |
| `HDEL key f`<br/>e.g. `HDEL user:101 city` | `delete(key, f)` | Delete a field |
| `HINCRBY key f n`<br/>e.g. `HINCRBY user:101 loginCount 5` | `increment(key, f, n)` | Add n to a numeric field (**atomic**) |

---

## Common mistakes with Hashes

1. **Expecting a TTL per field.** Classic `EXPIRE` works on the **whole key**. When the key expires, **all fields go together**.
   > Newer versions (Redis **7.4+**) add **per-field expiry** with `HEXPIRE` / `HPEXPIRE` / `HTTL`. If you're on an older version, design around whole-key TTLs.

2. **Using `HGETALL` on a huge Hash.** A hash with a million fields returns a million items in one reply and **blocks Redis's single main thread** while doing it. Keep hashes small, or read them incrementally with **`HSCAN`**.

---

## HSCAN: reading big hashes safely

`HSCAN` reads a hash **in small pieces**, so no single call blocks Redis for long.

```text
HSCAN key cursor [MATCH pattern] [COUNT count] [NOVALUES]
```

| Part | Meaning |
|---|---|
| `cursor` | Where to continue from. Start with `0`. Each reply gives the **next** cursor. When the reply cursor is `0` again, you're done. |
| `MATCH pattern` | Only return fields matching a glob pattern |
| `COUNT count` | A **hint** for how many fields to look at per call (not a guarantee) |
| `NOVALUES` | Return only field names, without values (Redis 7.4+) |

Pattern examples:

| Pattern | Matches |
|---|---|
| `user:*` | Starts with `user:` |
| `*:1` | Ends with `:1` |
| `user:?` | `user:` followed by exactly one character |
| `user:[12]` | `user:1` or `user:2` |

Example:

```text
127.0.0.1:6379> HSET users user:1 AJ user:2 RJ admin:1 KJ admin:2 PJ guest:1 TJ
(integer) 5
127.0.0.1:6379> HSCAN users 0 MATCH admin:2 COUNT 2
1) "0"            ← next cursor (0 = finished)
2) 1) "admin:2"
   2) "PJ"
```

> **Note:** for **small** hashes (stored as a compact *listpack*, see below), Redis usually returns **everything in one go**, ignoring `COUNT`, and the cursor comes back as `0` immediately. `COUNT` really matters only for large hashes.

Spring equivalent:

```java
try (Cursor<Map.Entry<Object, Object>> cursor = redis.opsForHash()
        .scan("users", ScanOptions.scanOptions().match("admin:*").count(100).build())) {
    cursor.forEachRemaining(e -> System.out.println(e.getKey() + " = " + e.getValue()));
}
```

---

## How a Hash is stored internally

(Recap from [Architecture Part 2](03-architecture-part-2.md#type-vs-encoding).)

- **Small hash** (≤ 128 fields and every value ≤ 64 bytes by default): stored as a **listpack**, one compact block of memory with fields and values back to back. Very memory-efficient.
- **Large hash**: automatically converted to a real **hash table** (O(1) average field lookup).

The **type** is always `HASH`. Only the internal **encoding** changes:

```text
127.0.0.1:6379> OBJECT ENCODING user:101
"listpack"
```

---

## Real-world uses

| Use | Example |
|---|---|
| User profile / session object | `HSET session:abc userId 42 role admin` |
| Shopping cart (product → quantity) | `HINCRBY cart:42 product:7 1` |
| Per-object counters | `HINCRBY post:9 likes 1` |
| Feature flags per tenant | `HSET flags:tenant1 newUI on` |

---

[← Previous: Strings](06-strings.md) | [🏠 Index](README.md) | [Next: Lists →](08-lists.md)
