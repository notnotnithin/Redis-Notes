# 08 · Redis Data Types: Lists

[← Previous: Hashes](07-hashes.md) | [🏠 Index](README.md) | [Next: Sets →](09-sets.md)

---

## Table of Contents

- [What is a List?](#what-is-a-list)
- [Queue vs Stack with four commands](#queue-vs-stack-with-four-commands)
- [Positions (indexes)](#positions-indexes)
- [Quick example](#quick-example)
- [List commands ↔ Spring methods](#list-commands--spring-methods)
- [Time complexity summary](#time-complexity-summary)
- [Common mistakes](#common-mistakes-with-lists)
- [Real-world uses](#real-world-uses)

---

## What is a List?

- A List keeps items **in the order we added them**.
- **Duplicates are allowed.**
- It's like a Java **`LinkedList`**: adding or removing at **either end is very fast** (O(1)).

```
 LEFT (head)                          RIGHT (tail)
   [ monitor ]  [ mouse ]  [ keyboard ]
```

| Command | Action |
|---|---|
| `LPUSH` | Add at the **left** (head) |
| `RPUSH` | Add at the **right** (tail) |
| `LPOP` | Remove from the **left** |
| `RPOP` | Remove from the **right** |

> Internally Redis stores lists as a **quicklist**: a doubly linked list of small compact blocks (listpacks). That's why the ends are fast and the middle is slower.

---

## Queue vs Stack with four commands

```
QUEUE (FIFO)                                STACK (LIFO)

 LPOP ◄── [ a ][ b ][ c ] ◄── RPUSH          LPUSH ──► [ c ][ b ][ a ]
 (oldest out)            (newest in)         LPOP  ◄── (newest in, newest out)
```

| Structure | Rule | Commands |
|---|---|---|
| **Queue** (FIFO: first in, first out) | The **oldest** item leaves first | `RPUSH` to add, `LPOP` to take |
| **Stack** (LIFO: last in, first out) | The **newest** item leaves first | `LPUSH` to add, `LPOP` to take |

> 💡 For a worker queue, use the **blocking** version `BLPOP key timeout`. The worker waits efficiently until an item arrives, so it doesn't need to poll.

---

## Positions (indexes)

- Positions start at **0 from the left**.
- **Negative** positions count from the right: `-1` is the last item, `-2` the second last, and so on.

| Item | From left | From right |
|---|:---:|:---:|
| monitor | `0` | `-3` |
| mouse | `1` | `-2` |
| keyboard | `2` | `-1` |

---

## Quick example

**redis-cli**

```text
127.0.0.1:6379> LPUSH recent:101 "monitor"
(integer) 1
127.0.0.1:6379> LPOP recent:101
"monitor"
```

**Spring Boot**

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redis;

    @GetMapping("/redis")
    public void test() {
        redis.opsForList().leftPush("recent:101", "monitor");
        redis.opsForList().leftPop("recent:101");
    }
}
```

---

## List commands ↔ Spring methods

Assume this list:

```text
RPUSH courses Java SBoot LLD HLD AWS Git
```

| Index → | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Item | Java | SBoot | LLD | HLD | AWS | Git |
| ← Negative | -6 | -5 | -4 | -3 | -2 | -1 |

> All Spring methods below are on `redis.opsForList()`.

| Redis command | Spring method | What it does | Time complexity |
|---|---|---|---|
| `LPUSH key v`<br/>e.g. `LPUSH courses Java` | `leftPush(key, v)` | Add at the left | O(1) per item |
| `RPUSH key v`<br/>e.g. `RPUSH courses Redis` | `rightPush(key, v)` | Add at the right | O(1) per item |
| `LPOP key` | `leftPop(key)` | Remove and return the leftmost item | O(1) |
| `RPOP key` | `rightPop(key)` | Remove and return the rightmost item | O(1) |
| `LRANGE key start stop`<br/>e.g. `LRANGE courses 0 -1` | `range(key, 0, -1)` | Read a range of items (both ends **inclusive**) | O(S+N)* |
| `LINDEX key i`<br/>e.g. `LINDEX courses 0` | `index(key, i)` | Read the item at position i | O(N) (O(1) at either end) |
| `LSET key i v`<br/>e.g. `LSET courses 0 "Java 21"` | `set(key, i, v)` | Replace the item at position i | O(N) (O(1) at either end) |
| `LPOS key value`<br/>e.g. `LPOS courses Redis` | `indexOf(key, value)` | Position of the first occurrence | O(N) |
| `LLEN key` | `size(key)` | Number of items | O(1) |

\* **S** = distance from the nearest end to the start position, **N** = number of items returned. Reading the whole list is O(N).

`LRANGE` examples:

```text
127.0.0.1:6379> LRANGE courses 0 -1      # everything
1) "Java"
2) "SBoot"
3) "LLD"
4) "HLD"
5) "AWS"
6) "Git"
127.0.0.1:6379> LRANGE courses -4 5      # from 4th-last (LLD) to index 5 (Git)
1) "LLD"
2) "HLD"
3) "AWS"
4) "Git"
```

---

## Time complexity summary

| Operation | Cost |
|---|---|
| `LPUSH`, `RPUSH`, `LPOP`, `RPOP` | **O(1)** |
| `LLEN` | **O(1)** (Redis stores the length) |
| `LINDEX`, `LSET`, `LPOS` | **O(N)** |
| `LRANGE` | **O(S+N)** |

---

## Common mistakes with Lists

- Lists are **great** for queues, stacks and anything processed in order.
- They are **not** good for frequent **random access to middle elements** (`LINDEX`/`LSET` in the middle of a long list are O(N)). If you need lookups by position or value, consider a Hash, Set or Sorted Set instead.
- Don't let lists grow forever. For "last N items" use `LPUSH` + **`LTRIM key 0 N-1`** to cap the size.

---

## Real-world uses

| Use | Commands |
|---|---|
| Recently viewed products (last 10) | `LPUSH recent:42 p7` + `LTRIM recent:42 0 9` |
| Simple job/task queue | `RPUSH jobs <job>` / `BLPOP jobs 0` |
| Activity feed / timeline | `LPUSH feed:42 <event>` + `LRANGE feed:42 0 19` |
| Undo stack | `LPUSH undo:<doc> <op>` / `LPOP undo:<doc>` |

---

[← Previous: Hashes](07-hashes.md) | [🏠 Index](README.md) | [Next: Sets →](09-sets.md)
