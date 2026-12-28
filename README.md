# Redis Notes

Beginner-friendly notes on **Redis**, from *"why does it exist?"* through its internals (event loop, RESP, hash tables, skip lists, eviction) to using it from **Spring Boot**, running it on **AWS ElastiCache**, and caching patterns in production.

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
| 11 | [Memory Management Part 1: Tracking and maxmemory](notes/11-memory-management-part-1.md) | `zmalloc`, `used_memory` vs RSS, `maxmemory`, OOM errors, `processCommand` → `performEvictions` |
| 12 | [Memory Management Part 2: Eviction Policies](notes/12-memory-management-part-2.md) | Eviction policies, the 24-bit `lru` field, LRU idle time, LFU counter + decay, sampling and the eviction pool |
| 13 | [Atomicity and Transactions](notes/13-atomicity-and-transactions.md) | Atomic commands, races between commands, `MULTI/EXEC/DISCARD`, `SessionCallback`, why there's no rollback |
| 14 | [Optimistic and Pessimistic Locking](notes/14-optimistic-and-pessimistic-locking.md) | `WATCH` and retries, inside `multi.c`, distributed locks with `SET NX EX`, safe unlock (`DELEX`, Lua), watchdog renewal, fencing tokens, deadlocks |
| 15 | [Amazon ElastiCache](notes/15-elasticache.md) | Valkey vs Redis OSS vs Memcached, node-based vs serverless, shards and hash slots, `MOVED` / `CROSSSLOT`, hash tags, reading from replicas, hands-on setup |
| 16 | [Redis as a Cache Part 1: Strategies and Cache-Aside](notes/16-redis-as-cache-part-1.md) | The four caching strategies, cache-aside failure cases, outbox / CDC / delayed double delete, `@Cacheable` and `CacheInterceptor` internals |
| 17 | [Redis as a Cache Part 2: Read-Through, Write-Through, Write-Behind](notes/17-redis-as-cache-part-2.md) | Cache layers and loaders, `@CachePut`, the `@Transactional` ordering gap, write-behind with a queue and its failure cases |
| 18 | [Redis as a Cache Part 3: Stampede, Penetration, Avalanche](notes/18-redis-as-cache-part-3.md) | Lock per key, `sync = true`, stale-while-revalidate, negative caching, Bloom filters, TTL jitter, rate limiter / bulkhead / circuit breaker |

Every chapter has **Previous / Index / Next** links at the top and bottom, so you can read them in order without coming back here. The [notes index](notes/README.md) also has a learning-path diagram and a quick command cheat sheet.

---

## 🗺️ Learning path

```mermaid
flowchart LR
    A[01 Why Redis] --> B[02-03 Architecture]
    B --> C[04 Install & Run]
    C --> D[05 RedisTemplate]
    D --> E[06-10 Data Types]
    E --> F[11-12 Memory Management]
    F --> G[13 Atomicity & Transactions]
    G --> H[14 Optimistic & Pessimistic Locking]
    H --> I[15 ElastiCache]
    I --> J[16-18 Redis as a Cache]
```

- **Just want to use Redis?** Read 01, 04, 05, then 06–10.
- **Using Redis as a cache in production?** Add 15–18 (ElastiCache and the caching chapters).
- **Preparing for interviews or curious about internals?** Add 02, 03 and 11–14.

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
│   ├── 01-…18-*.md
│   └── images/      ← screenshots and diagrams used by the notes
└── pdf/             ← original course PDFs the notes are based on
```

---

## 📝 About these notes

- They are based on the course PDFs in [`pdf/`](pdf/), rewritten in simpler language. Where the PDFs were brief, extra explanation was added from general Redis knowledge, and a few small errors in the source were corrected.
- Diagrams are written in **Mermaid**, which renders on GitHub, GitLab, Obsidian and Typora. Important diagrams also have a screenshot, for apps that can't render Mermaid.
- Commands and behaviour match **Redis 7.x**. Features that need a newer version (such as `HEXPIRE` in 7.4) say so.

Found a mistake or something unclear? Open an issue or a pull request.
