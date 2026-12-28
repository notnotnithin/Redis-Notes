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
| 11 | [Memory Management Part 1: Tracking and maxmemory](11-memory-management-part-1.md) | `zmalloc`, `used_memory` vs RSS, `maxmemory`, OOM errors, `processCommand` → `performEvictions` |
| 12 | [Memory Management Part 2: Eviction Policies](12-memory-management-part-2.md) | Eviction policies, the 24-bit `lru` field, LRU idle time, LFU counter + decay, sampling and the eviction pool |
| 13 | [Atomicity and Transactions](13-atomicity-and-transactions.md) | Atomic commands, races between commands, `MULTI/EXEC/DISCARD`, `SessionCallback`, why there's no rollback |
| 14 | [Optimistic and Pessimistic Locking](14-optimistic-and-pessimistic-locking.md) | `WATCH` and retries, inside `multi.c`, distributed locks with `SET NX EX`, safe unlock (`DELEX`, Lua), watchdog renewal, fencing tokens, deadlocks |
| 15 | [Amazon ElastiCache](15-elasticache.md) | Valkey vs Redis OSS vs Memcached, node-based vs serverless, shards and hash slots, `MOVED` / `CROSSSLOT`, hash tags, reading from replicas, hands-on setup |
| 16 | [Redis as a Cache Part 1: Strategies and Cache-Aside](16-redis-as-cache-part-1.md) | The four caching strategies, cache-aside failure cases, outbox / CDC / delayed double delete, `@Cacheable` and `CacheInterceptor` internals |
| 17 | [Redis as a Cache Part 2: Read-Through, Write-Through, Write-Behind](17-redis-as-cache-part-2.md) | Cache layers and loaders, `@CachePut`, the `@Transactional` ordering gap, write-behind with a queue and its failure cases |
| 18 | [Redis as a Cache Part 3: Stampede, Penetration, Avalanche](18-redis-as-cache-part-3.md) | Lock per key, `sync = true`, stale-while-revalidate, negative caching, Bloom filters, TTL jitter, rate limiter / bulkhead / circuit breaker |

**Start here → [01 · What is Redis?](01-what-is-redis.md)**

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
| Cluster | `CLUSTER KEYSLOT k`, `{tag}` in key names | `CLUSTER SLOTS`, `redis-cli -c` | 16,384 slots; multi-key commands need one slot |
| Keys | `DEL k`, `EXPIRE k s` | `TTL k`, `TYPE k`, `OBJECT ENCODING k` | |
| Server | `CONFIG SET p v` | `INFO memory`, `CONFIG GET p` | |

---

## 🖼️ About diagrams and images

- Screenshots and hand-drawn diagrams are in the [`images/`](images/) folder. The notes link to them by their **raw GitHub URL**, so they show up in any Markdown app (including Read.md on iPad) as long as there's an internet connection.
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
├── 11-memory-management-part-1.md
├── 12-memory-management-part-2.md
├── 13-atomicity-and-transactions.md
├── 14-optimistic-and-pessimistic-locking.md
├── 15-elasticache.md
├── 16-redis-as-cache-part-1.md
├── 17-redis-as-cache-part-2.md
├── 18-redis-as-cache-part-3.md
└── images/                            ← screenshots & diagrams
```
