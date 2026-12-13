# Redis Notes 📒

Easy-to-follow notes on **Redis**, from *"why does it exist?"* through its internals (event loop, RESP, hash tables, skip lists, eviction) to using it from **Spring Boot**.

Each chapter has **previous / next** links at the top and bottom, a table of contents, diagrams, real terminal screenshots, and a *Key takeaways* section.

---

## 📚 Chapters

| # | Chapter | What you'll learn |
|---|---|---|
| 01 | [What is Redis and Why Does It Exist?](01-what-is-redis.md) | The repeated-query problem, in-memory / key-value / data-structure / server, cache-aside, Pub/Sub, locks, rate limiting |
| 02 | [Architecture Part 1: I/O Multiplexing, Event Loop, RESP](02-architecture-part-1.md) | Why Redis is fast, process vs thread, `socket/bind/listen/epoll`, accept queue, RESP encoding |
| 03 | [Architecture Part 2: Client Buffers, I/O Threads, Hash Table, Persistence](03-architecture-part-2.md) | I/O threads, per-client buffers, `redisObject`, listpack, O(1) lookup, incremental rehashing, output buffers, `fork()` + copy-on-write |
| 04 | [Installing and Running Redis](04-installation-and-running.md) | Homebrew & Docker setup, `redis-cli`, config files, connecting from Spring Boot |
| 05 | [RedisTemplate: How Spring Boot Talks to Redis](05-redistemplate.md) | Raw socket → Lettuce → RedisTemplate, `opsForXxx()`, serializers, connection factory, Lettuce vs Jedis |
| 06 | [Data Types: Strings](06-strings.md) | Data type overview, `SET/GET/EX/NX`, `INCR` vs GET+SET race, `MSET/MGET`, TTLs |
| 07 | [Data Types: Hashes](07-hashes.md) | `HSET/HGET/HINCRBY`, whole-key TTL, `HSCAN`, listpack vs hash table |
| 08 | [Data Types: Lists](08-lists.md) | Queues & stacks, indexes, `LRANGE`, time complexities |
| 09 | [Data Types: Sets](09-sets.md) | Unique members, `SINTER/SUNION/SDIFF`, `SSCAN` cursors |
| 10 | [Data Types: Sorted Sets](10-sorted-sets.md) | Leaderboards, hash table + **skip list**, search & rank (span) step by step |
| 11 | [Memory Management](11-memory-management.md) | `zmalloc`, `used_memory` vs RSS, `maxmemory`, OOM, eviction policies, LRU/LFU internals, sampling |
| 12 | [Atomicity and Transactions](12-atomicity-and-transactions.md) | Atomic commands, races between commands, `MULTI/EXEC/DISCARD`, `SessionCallback`, no rollback |
| 13 | [Optimistic and Pessimistic Locking](13-optimistic-and-pessimistic-locking.md) | `WATCH` and retries, inside `multi.c`, distributed locks with `SET NX EX`, safe unlock (`DELEX`, Lua), watchdog renewal, fencing tokens, deadlocks |

**Start here → [01 · What is Redis?](01-what-is-redis.md)**

---

## 🗺️ Learning path

```mermaid
flowchart LR
    A[01 Why Redis] --> B[02-03 Architecture]
    B --> C[04 Install & Run]
    C --> D[05 RedisTemplate]
    D --> E[06-10 Data Types]
    E --> F[11 Memory Management]
    F --> G[12 Atomicity & Transactions]
    G --> H[13 Optimistic & Pessimistic Locking]
```

---

## ⚡ Quick command reference

| Type | Write | Read | Notes |
|---|---|---|---|
| String | `SET k v [EX s] [NX]`, `INCR k` | `GET k`, `MGET k1 k2` | 512 MB max |
| Hash | `HSET k f v`, `HINCRBY k f n` | `HGET k f`, `HGETALL k`, `HSCAN` | TTL is per key (per field from 7.4 via `HEXPIRE`) |
| List | `LPUSH/RPUSH k v` | `LPOP/RPOP k`, `LRANGE k 0 -1` | O(1) at the ends |
| Set | `SADD k m` | `SMEMBERS k`, `SISMEMBER k m`, `SSCAN` | Unique, unordered |
| Sorted Set | `ZADD k score m`, `ZINCRBY` | `ZRANGE k 0 9 REV WITHSCORES`, `ZRANK` | Sorted by score |
| Locks | `SET lock:k token NX EX 30` | `WATCH k`, `GET lock:k` | Release only your own lock: `DELEX lock:k IFEQ token` (8.4+) or a Lua script |
| Keys | `DEL k`, `EXPIRE k s` | `TTL k`, `TYPE k`, `OBJECT ENCODING k` | |
| Server | `CONFIG SET p v` | `INFO memory`, `CONFIG GET p` | |

---

## 🖼️ About diagrams and images

- Screenshots and hand-drawn diagrams are in the [`images/`](images/) folder and use **relative paths**, so they work on GitHub and in any Markdown app that opens this folder.
- Many flows are also drawn with **Mermaid** (` ```mermaid ` blocks). These render on **GitHub**, **GitLab**, **Obsidian**, **Typora**, **Notion** (code block → Mermaid) and in VS Code with a Mermaid extension. Where a Mermaid diagram matters, a screenshot is usually included as well, for apps that can't render Mermaid.

## 📁 Folder structure

```text
notes/
├── README.md                          ← you are here
├── 01-what-is-redis.md
├── 02-architecture-part-1.md
├── 03-architecture-part-2.md
├── 04-installation-and-running.md
├── 05-redistemplate.md
├── 06-strings.md
├── 07-hashes.md
├── 08-lists.md
├── 09-sets.md
├── 10-sorted-sets.md
├── 11-memory-management.md
├── 12-atomicity-and-transactions.md
├── 13-optimistic-and-pessimistic-locking.md
└── images/                            ← screenshots & diagrams
```
