# 09 · Redis Data Types: Sets

[← Previous: Lists](08-lists.md) | [🏠 Index](README.md) | [Next: Sorted Sets →](10-sorted-sets.md)

---

## Table of Contents

- [What is a Set?](#what-is-a-set)
- [Quick example](#quick-example)
- [Set commands ↔ Spring methods](#set-commands--spring-methods)
- [Set operations visualised](#set-operations-visualised)
- [Common mistakes](#common-mistakes-with-sets)
- [SSCAN: reading big sets safely](#sscan-reading-big-sets-safely)
- [Real-world uses](#real-world-uses)

---

## What is a Set?

- A Set is a collection of **unique** items with **no order**.
- Add the same item twice and Redis keeps **only one copy**.
- It works like a Java **`HashSet`**: membership checks are O(1).

---

## Quick example

**redis-cli**

```text
127.0.0.1:6379> SADD post:1:tags java redis springboot
(integer) 3        ← 3 new members added
127.0.0.1:6379> SADD post:1:tags java
(integer) 0        ← "java" already exists, nothing added
```

**Spring Boot**

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redis;

    @PostMapping("/post/{postId}/tags")
    public Long addTags(@PathVariable String postId, @RequestBody String[] tags) {
        return redis.opsForSet().add("post:" + postId + ":tags", tags);  // returns no. of NEW members
    }
}
```

---

## Set commands ↔ Spring methods

> All Spring methods below are on `redis.opsForSet()`.

| Redis command | Spring method | What it does | Time complexity |
|---|---|---|---|
| `SADD key member…`<br/>e.g. `SADD skills Java Spring Redis` | `add(key, members...)` | Add members. Returns how many were **newly** added. | O(1) per member |
| `SREM key member…`<br/>e.g. `SREM skills Java` | `remove(key, members...)` | Remove the given members | O(1) per member |
| `SMEMBERS key` | `members(key)` | Return **all** members | O(N) |
| `SISMEMBER key member`<br/>e.g. `SISMEMBER skills Java` | `isMember(key, member)` | Is this a member? | O(1) |
| `SCARD key` | `size(key)` | Number of members | O(1) |
| `SINTER k1 k2`<br/>e.g. `SINTER skills:java skills:backend` | `intersect(k1, k2)` | Members present in **both** sets | O(N×M) worst case (N = smallest set, M = number of sets) |
| `SUNION k1 k2` | `union(k1, k2)` | All unique members from **either** set | O(N) (N = total members of all sets) |
| `SDIFF k1 k2` | `difference(k1, k2)` | Members in the **first** set but not the second | O(N) (N = total members of all sets) |
| `SPOP key` | `pop(key)` | Remove and return a **random** member | O(1) |
| `SRANDMEMBER key` | `randomMember(key)` | Return a random member **without** removing it | O(1) |

---

## Set operations visualised

```text
skills:java    = { Java, Spring, Hibernate, Redis }
skills:backend = { Go, Redis, Kafka, Spring }
```

```text
        skills:java                     skills:backend
   ┌───────────────────────┬───────────────┬───────────────────────┐
   │   Java, Hibernate     │ Spring, Redis │      Go, Kafka        │
   │   (only in java)      │  (in BOTH)    │   (only in backend)   │
   └───────────────────────┴───────────────┴───────────────────────┘
        └── SDIFF java backend   └── SINTER       └── SDIFF backend java
   └──────────────────────── SUNION (everything) ───────────────────┘
```

| Command | Result |
|---|---|
| `SINTER skills:java skills:backend` | `{ Spring, Redis }` |
| `SUNION skills:java skills:backend` | `{ Java, Spring, Hibernate, Redis, Go, Kafka }` |
| `SDIFF skills:java skills:backend` | `{ Java, Hibernate }` |
| `SDIFF skills:backend skills:java` | `{ Go, Kafka }` (order matters!) |

> 💡 `SINTERSTORE`, `SUNIONSTORE` and `SDIFFSTORE` save the result into a new key instead of returning it.

---

## Common mistakes with Sets

1. **Expecting order.** A Set has **none**, so the output order can differ between calls. If you need order, use a **[List](08-lists.md)** or a **[Sorted Set](10-sorted-sets.md)**.
2. **Calling `SMEMBERS` on a huge set.** It returns everything at once and **blocks Redis**. Read big sets in small batches with **`SSCAN`**.

---

## SSCAN: reading big sets safely

```text
SSCAN key cursor [MATCH pattern] [COUNT count]
```

| Parameter | Meaning |
|---|---|
| `key` | The Set key |
| `cursor` | Where to continue scanning. `0` = start from the beginning. |
| `MATCH pattern` | Only return members matching a glob pattern |
| `COUNT count` | A **hint** for how many members to examine per call (not guaranteed) |

### How the cursor works

Think of the cursor as a **bookmark**. Each call returns the **next cursor** plus a batch of members. Keep calling with the new cursor until Redis returns **`0`**, which means the scan is complete.

```text
127.0.0.1:6379> SSCAN skills 0 COUNT 2
1) "17"                 ← next cursor
2) 1) "Java"
   2) "AWS"
127.0.0.1:6379> SSCAN skills 17 COUNT 2
1) "29"
2) 1) "Redis"
   2) "Kafka"
127.0.0.1:6379> SSCAN skills 29 COUNT 2
1) "0"                  ← 0 = scanning completed
2) 1) "Spring"
```

> The cursor values (17, 29...) are internal positions. They're **not** counts or indexes, so never compute them yourself. Just pass back what Redis gave you.

### MATCH

```text
SADD skills java spring springboot javascript aws
```

| Pattern | Meaning | Matches |
|---|---|---|
| `java*` | Starts with `java` | `java`, `javascript` |
| `*script` | Ends with `script` | `javascript` |
| `spring?` | `spring` + exactly one character | *(none here)* |
| `spring*` | Starts with `spring` | `spring`, `springboot` |

```text
127.0.0.1:6379> SSCAN skills 0 MATCH spring*
1) "0"
2) 1) "spring"
   2) "springboot"
```

> `MATCH` filters **after** members are fetched, so a call may return **few or even zero** results while the cursor is not yet `0`. Keep going until the cursor is `0`.

---

## Real-world uses

| Use | Commands |
|---|---|
| Tags on a post | `SADD post:1:tags java redis` |
| Unique visitors today | `SADD visitors:2026-12-06 <userId>` + `SCARD` |
| "Has this user already liked it?" | `SISMEMBER post:1:likes <userId>` |
| Mutual friends / common skills | `SINTER friends:a friends:b` |
| Random winner / sampling | `SPOP` / `SRANDMEMBER` |

---

[← Previous: Lists](08-lists.md) | [🏠 Index](README.md) | [Next: Sorted Sets →](10-sorted-sets.md)
