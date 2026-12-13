# Redis Notes

Beginner-friendly notes on **Redis**, from *"why does it exist?"* through its internals (event loop, RESP, hash tables, skip lists, eviction) to using it from **Spring Boot** with `RedisTemplate`.

The notes are plain Markdown with screenshots and Mermaid diagrams, so they read well on GitHub and in note apps such as Obsidian, Typora or VS Code.

**👉 Start reading: [01 · What is Redis and Why Does It Exist?](notes/01-what-is-redis.md)**

---

## 📚 Chapters

| # | Chapter | What you'll learn |
|---|---|---|
| 01 | [What is Redis and Why Does It Exist?](notes/01-what-is-redis.md) | The repeated-query problem, what "in-memory key-value data structure server" means, cache-aside, Pub/Sub, distributed locks, rate limiting |
| 02 | [Architecture Part 1: I/O Multiplexing, Event Loop, RESP](notes/02-architecture-part-1.md) | Why Redis is fast on one thread, `socket/bind/listen/epoll`, the accept queue, how commands are encoded in RESP |
| 03 | [Architecture Part 2: Client Buffers, I/O Threads, Hash Table, Persistence](notes/03-architecture-part-2.md) | I/O threads, per-client buffers, `redisObject`, listpack, incremental rehashing, output buffers, `fork()` and copy-on-write |
| 04 | [Installing and Running Redis](notes/04-installation-and-running.md) | Homebrew and Docker setup, `redis-cli`, config files, connecting from Spring Boot |
| 05 | [RedisTemplate: How Spring Boot Talks to Redis](notes/05-redistemplate.md) | Raw socket → Lettuce → RedisTemplate, `opsForXxx()`, serializers, connection factory, Lettuce vs Jedis |
| 06 | [Data Types: Strings](notes/06-strings.md) | Data type overview, `SET/GET/EX/NX`, `INCR` vs GET+SET race, `MSET/MGET`, TTLs |
| 07 | [Data Types: Hashes](notes/07-hashes.md) | `HSET/HGET/HINCRBY`, key and field TTLs, `HSCAN`, listpack vs hash table |
| 08 | [Data Types: Lists](notes/08-lists.md) | Queues and stacks, indexes, `LRANGE`, time complexities |
| 09 | [Data Types: Sets](notes/09-sets.md) | Unique members, `SINTER/SUNION/SDIFF`, `SSCAN` cursors |
| 10 | [Data Types: Sorted Sets](notes/10-sorted-sets.md) | Leaderboards, hash table + skip list, search and rank step by step |
| 11 | [Memory Management](notes/11-memory-management.md) | `used_memory` vs RSS, `maxmemory`, OOM errors, eviction policies, how LRU/LFU work inside |
| 12 | [Atomicity and Transactions](notes/12-atomicity-and-transactions.md) | Atomic commands, races between commands, `MULTI/EXEC/DISCARD`, `SessionCallback`, why there's no rollback |
| 13 | [Optimistic and Pessimistic Locking](notes/13-optimistic-and-pessimistic-locking.md) | `WATCH` and retries, inside `multi.c`, distributed locks with `SET NX EX`, safe unlock (`DELEX`, Lua), watchdog renewal, fencing tokens, deadlocks |

Every chapter has **Previous / Index / Next** links at the top and bottom, so you can read them in order without coming back here. The [notes index](notes/README.md) also has a learning-path diagram and a quick command cheat sheet.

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

- **Just want to use Redis?** Read 01, 04, 05, then 06–10.
- **Preparing for interviews or curious about internals?** Add 02, 03, 11, 12 and 13.

---

## ✅ Prerequisites

- Basic Java and Spring Boot (for chapters 04, 05 and the code samples)
- Comfort with a terminal
- Nothing about Redis: the notes start from zero

To follow along you'll need Redis running locally. [Chapter 04](notes/04-installation-and-running.md) covers installing it with Homebrew or Docker. The quickest way is:

```bash
docker run -d --name redis -p 6379:6379 redis
docker exec -it redis redis-cli ping   # → PONG
```

---

## 📁 Repository structure

```text
.
├── README.md        ← you are here
├── notes/           ← the notes (start with 01-what-is-redis.md)
│   ├── README.md    ← notes index, learning path, command cheat sheet
│   ├── 01-…13-*.md
│   └── images/      ← screenshots and diagrams used by the notes
└── pdf/             ← original course PDFs the notes are based on
```

---

## 📝 About these notes

- They are based on the course PDFs in [`pdf/`](pdf/), rewritten in simpler language. Where the PDFs were brief, extra explanation was added from general Redis knowledge, and a few small errors in the source were corrected.
- Diagrams are written in **Mermaid**, which renders on GitHub, GitLab, Obsidian and Typora. Important diagrams also have a screenshot, for apps that can't render Mermaid.
- Commands and behaviour match **Redis 7.x**. Features that need a newer version (such as `HEXPIRE` in 7.4) say so.

Found a mistake or something unclear? Open an issue or a pull request.
