# 10 · Redis Data Types: Sorted Sets (ZSET)

[← Previous: Sets](09-sets.md) | [🏠 Index](README.md) | [Next: Memory Management Part 1 →](11-memory-management-part-1.md)

---

## Table of Contents

- [What is a Sorted Set?](#what-is-a-sorted-set)
- [How it works internally](#how-it-works-internally)
  - [Part 1: Hash table (member → score)](#part-1-hash-table-member--score)
  - [Part 2: Skip list (kept in score order)](#part-2-skip-list-kept-in-score-order)
  - [Searching a skip list](#searching-a-skip-list-step-by-step)
  - [How rank is computed: span](#how-rank-is-computed-span)
- [Quick example](#quick-example)
- [Sorted Set commands ↔ Spring methods](#sorted-set-commands--spring-methods)
- [Common mistakes](#common-mistakes)
- [Real-world uses](#real-world-uses)

---

## What is a Sorted Set?

- A Sorted Set (called **ZSET** in Redis) is a **Set where every member has a score** (a number).
- Members are **unique**, and Redis **always keeps them sorted by score**.
- It's the perfect structure for **leaderboards and rankings**.

```text
ZADD leaderboard 100 Amit 300 Rahul 200 Shrayansh 400 Arpan
```

We inserted members in this order:

| # | Member | Score |
|---|---|---|
| 0 | Amit | 100 |
| 1 | Rahul | 300 |
| 2 | Shrayansh | 200 |
| 3 | Arpan | 400 |

But Redis keeps them **sorted by score**:

| Rank | Member | Score |
|---|---|---|
| 0 | Amit | 100 |
| 1 | Shrayansh | 200 |
| 2 | Rahul | 300 |
| 3 | Arpan | 400 |

> **Important:** Sorted Sets are kept in **ascending** order (low → high) by default. We can always read them in **descending** order (high → low) when needed (`REV`, `ZREVRANK`). If two members have the same score, they're ordered alphabetically.

---

## How it works internally

A (large) Sorted Set uses **two data structures together**:

```mermaid
flowchart LR
    Z[Sorted Set] --> H["Hash table<br/>member → score<br/>(fast score lookup, O(1))"]
    Z --> S["Skip list<br/>members ordered by score<br/>(fast range/rank, O(log N))"]
```

> Small sorted sets (≤ 128 members, short member names) are stored compactly as a **listpack** instead. The hash table + skip list combination kicks in once the set grows.

### Part 1: Hash table (member → score)

Redis keeps a mapping from each member to its score:

```text
Amit      → 100
Rahul     → 300
Shrayansh → 200
Arpan     → 400
```

**Why?** For a command like:

```text
ZSCORE leaderboard Rahul
```

Redis looks up `Rahul` in the hash table and gets the score **directly**, without searching the sorted sequence. **O(1)** on average.

### Part 2: Skip list (kept in score order)

#### The problem with a plain linked list

Imagine the members stored in score order in a simple linked list:

```text
[Amit,100] → [Shrayansh,200] → ... → [xyz,1200]
```

To find score 1200 we must start at the first node and walk **one node at a time**: **O(N)**. And we can't binary search a linked list, because we can't jump to the middle.

#### The skip list idea: add "express lanes"

A **skip list** solves this by adding **levels** on top of the linked list:

- **L1 (bottom)** contains **every** member, in score order.
- **L2** contains only **some** members.
- **L3** contains even fewer, and so on upward.

Higher levels act like **express lanes** that let us skip over many nodes at once.

![Skip list structure](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/10-skiplist-search.png)

```text
L3: Head ───────────────────────────────────────────────► [Pooja,1500]
L2: Head ──────────────────► [Rahul,950] ───────────────► [Pooja,1500]
L1: Head ─► [Amit,700] ─► [Rahul,950] ─► [Arpan,1200] ─► [Pooja,1500]
```

### Searching a skip list (step by step)

**The search rule:** start at the **top level** on the left and look at the **next node** on this level.

1. If its score is **smaller** than the target → **move right** to it.
2. If its score is **bigger**, or there is no next node → **go down** one level.
3. Repeat. On the bottom level, keep moving right until you reach the target.

**Example: find Arpan (1200)**

| Step | Where we are | Next node | Decision |
|---|---|---|---|
| 1 | L3, Head | Pooja (1500) | 1500 > 1200 → **go down** to L2 |
| 2 | L2, Head | Rahul (950) | 950 < 1200 → **move right** to Rahul |
| 3 | L2, Rahul | Pooja (1500) | 1500 > 1200 → **go down** to L1 |
| 4 | L1, Rahul | Arpan (1200) | **Found it!** ✅ |

```mermaid
flowchart LR
    s1["L3 Head"] -- "next=1500 > 1200<br/>go down" --> s2["L2 Head"]
    s2 -- "next=950 < 1200<br/>move right" --> s3["L2 Rahul(950)"]
    s3 -- "next=1500 > 1200<br/>go down" --> s4["L1 Rahul(950)"]
    s4 -- "next=1200<br/>found" --> s5["Arpan(1200) ✅"]
```

Because each level skips roughly half of the nodes below it, a search takes **O(log N)** on average, like a binary search, but on a linked structure that's still cheap to insert into.

### How rank is computed: span

Each forward pointer in the skip list also stores a **span**: *how many bottom-level (L1) nodes this pointer jumps over*.

![Skip list with span values](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/10-skiplist-span.png)

To get a member's rank, Redis **adds up the spans** of the pointers it followed during the search:

**Rank of Arpan (1200):**
- L2: Head → Rahul has **span = 2** (it passes Amit, lands on Rahul)
- L1: Rahul → Arpan has **span = 1**
- Total = 2 + 1 = **3** → Arpan is the **3rd** element.

Redis ranks start from **0**, so `ZRANK` returns **3 − 1 = 2**.

That's how `ZRANK` stays **O(log N)**. Redis never counts nodes one by one.

---

## Quick example

**redis-cli**

```text
127.0.0.1:6379> ZADD leaderboard 100 Amit 300 Rahul 200 Shrayansh 400 Arpan
(integer) 4
127.0.0.1:6379> ZRANGE leaderboard 0 -1 WITHSCORES
1) "Amit"
2) "100"
3) "Shrayansh"
4) "200"
5) "Rahul"
6) "300"
7) "Arpan"
8) "400"
```

**Spring Boot**

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redis;

    @PutMapping("/leaderboard/{player}")
    public Boolean setScore(@PathVariable String player, @RequestParam double score) {
        return redis.opsForZSet().add("leaderboard", player, score);
    }
}
```

---

## Sorted Set commands ↔ Spring methods

> All Spring methods below are on `redis.opsForZSet()`. N = number of members, M = number of members returned.

| Redis command | Spring method | What it does | Time complexity |
|---|---|---|---|
| `ZADD key score member`<br/>e.g. `ZADD leaderboard 100 Amit` | `add(key, member, score)`<br/>e.g. `add("leaderboard", "Amit", 100)` | Add a member or update its score | O(log N) per member |
| `ZINCRBY key n member`<br/>e.g. `ZINCRBY leaderboard 50 Amit` | `incrementScore(key, member, n)` | Increase a member's score | O(log N) |
| `ZRANGE key 0 2 WITHSCORES` | `rangeWithScores(key, 0, 2)` | Members from **lowest** to highest, with scores | O(log N + M) |
| `ZRANGE key 0 2 REV WITHSCORES` | `reverseRangeWithScores(key, 0, 2)` | Members from **highest** to lowest (top 3!) | O(log N + M) |
| `ZRANGEBYSCORE key min max`<br/>e.g. `ZRANGEBYSCORE leaderboard 100 300` | `rangeByScore(key, min, max)` | Members within a score range | O(log N + M) |
| `ZRANK key member` | `rank(key, member)` | Ascending rank (lowest score = 0) | O(log N) |
| `ZREVRANK key member` | `reverseRank(key, member)` | Descending rank (highest score = 0) | O(log N) |
| `ZSCORE key member` | `score(key, member)` | Score of a member | O(1) (hash table) |
| `ZCOUNT key min max`<br/>e.g. `ZCOUNT leaderboard 100 300` | `count(key, min, max)` | How many members fall in a score range | O(log N) |
| `ZCARD key` | `size(key)` | Total number of members | O(1) (length is stored) |
| `ZREM key member` | `remove(key, member)` | Remove a member | O(log N) per member |

> 💡 Classic leaderboard queries:
> - **Top 10:** `ZRANGE leaderboard 0 9 REV WITHSCORES`
> - **My position:** `ZREVRANK leaderboard <me>` (+1 for a human-friendly rank)
> - **Add points:** `ZINCRBY leaderboard 10 <me>`

---

## Common mistakes

- **Using the same member name for two different things.** A member is **unique**, so a second `ZADD` with the same member **silently replaces** the first score. Use unique ids as members (e.g. `user:42`) rather than display names.
- **Expecting ties to be ordered by insertion time.** Equal scores are ordered **lexicographically by member name**, not by who came first. If you need "first to reach the score wins", fold a timestamp into the score.

---

## Real-world uses

| Use | Score is... |
|---|---|
| Game leaderboard | Points |
| Trending posts | Likes / time-decayed popularity |
| Delayed job queue | Timestamp when the job should run (`ZRANGEBYSCORE jobs 0 <now>`) |
| Sliding-window rate limiter | Request timestamp (`ZREMRANGEBYSCORE` old entries, then `ZCARD`) |
| Priority queue | Priority (`ZPOPMIN` / `ZPOPMAX`) |

---

[← Previous: Sets](09-sets.md) | [🏠 Index](README.md) | [Next: Memory Management Part 1 →](11-memory-management-part-1.md)
