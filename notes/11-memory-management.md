# 11 · Redis Memory Management (Tracking, maxmemory, Eviction Policies)

[← Previous: Sorted Sets](10-sorted-sets.md) | [🏠 Index](README.md) | [Next: Atomicity & Transactions →](12-atomicity-and-transactions.md)

---

## Table of Contents

- [Why memory management matters](#why-memory-management-matters)
- [1. Memory tracking](#1-memory-tracking)
  - [zmalloc: Redis's memory wrapper](#zmalloc-rediss-memory-wrapper)
  - [used_memory vs used_memory_rss](#used_memory-vs-used_memory_rss)
- [2. Memory limit (maxmemory)](#2-memory-limit-maxmemory)
  - [Setting the limit](#setting-the-limit)
  - [Hitting the limit: OOM errors](#hitting-the-limit-oom-errors)
  - [Inside Redis: processCommand and performEvictions](#inside-redis-processcommand-and-performevictions)
- [3. Eviction policies](#3-eviction-policies)
  - [The policies](#the-policies)
  - [The 24-bit lru field](#the-24-bit-lru-field-one-field-two-jobs)
  - [LRU: idle time](#lru-idle-time)
  - [LFU: frequency + decay](#lfu-frequency--decay)
  - [How Redis avoids sorting a million keys](#how-redis-avoids-sorting-a-million-keys)
  - [The eviction pool and the 255 − frequency trick](#the-eviction-pool-and-the-255--frequency-trick)
- [Which policy should I pick?](#which-policy-should-i-pick)
- [Key takeaways](#key-takeaways)

---

## Why memory management matters

From the [Architecture](02-architecture-part-1.md) notes we know that **Redis keeps all of its data in RAM**, and **RAM is limited**.

So memory management answers two questions:

1. **How much RAM may Redis use?**
2. **What should it do when that limit is reached?**

We'll cover it in three parts:

```mermaid
flowchart LR
    A["Part 1: Memory Tracking"] --> B["Part 2: Memory Limit & Configuration"] --> C["Part 3: Eviction Policies"]
```

---

## 1. Memory tracking

### zmalloc: Redis's memory wrapper

Redis **never calls `malloc()` directly**. It wraps the system allocator in its own small layer:

| Redis calls | which internally calls |
|---|---|
| `zmalloc()` | `malloc()` |
| `zfree()` | `free()` |

This wrapper handles allocation, deallocation, **memory-size tracking** and **peak-memory tracking**.

**Why have a wrapper at all?** So that **every** allocation or free updates a **memory counter**. That's how Redis always knows exactly how much memory it's using, which it needs in order to enforce `maxmemory`.

Simplified version of [`zmalloc.c`](https://github.com/redis/redis/blob/unstable/src/zmalloc.c):

```c
static size_t used_memory = 0;

void *zmalloc(size_t size) {
    void *ptr = malloc(size);                 /* ask the allocator for memory     */
    if (!ptr) zmalloc_oom_handler(size);      /* out of memory: print error, abort */
    used_memory += malloc_usable_size(ptr);   /* add the real size of the block    */
    return ptr;
}

void zfree(void *ptr) {
    if (ptr == NULL) return;
    used_memory -= malloc_usable_size(ptr);   /* subtract it again */
    free(ptr);
}

size_t zmalloc_used_memory(void) {
    return used_memory;
}
```

> **Note:** this simplification uses one global counter. In reality, **each thread keeps its own counter** (to avoid contention), and `zmalloc_used_memory()` returns the **sum** of all of them:
>
> | Thread | Counter |
> |---|---|
> | Thread 1 | 100 MB |
> | Thread 2 | 200 MB |
> | Thread 3 | 150 MB |
> | Thread 4 | 50 MB |
> | **`zmalloc_used_memory()`** | **500 MB** |
>
> *"Multiple threads? Isn't Redis single-threaded?"* Only **command execution** is single-threaded. Redis also has **I/O threads** and **background threads** (see [Architecture Part 2](03-architecture-part-2.md#doubt-1-whats-the-real-benefit-of-io-threads)).

### used_memory vs used_memory_rss

There are two ways to measure how much memory Redis uses:

| Metric | Who reports it | Meaning |
|---|---|---|
| **`used_memory`** | Redis's allocator (zmalloc) | Bytes Redis **thinks** it has allocated for data |
| **`used_memory_rss`** | The **OS** | Bytes of physical RAM the Redis **process actually occupies** (Resident Set Size) |

Check them with `INFO memory`:

![INFO memory output](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/11-info-memory.png)

These two numbers are rarely equal. What the difference tells us:

#### Case 1: `used_memory_rss` > `used_memory` (common)

The OS says Redis uses **more** RAM than Redis's own count.

**Why?** Redis freed memory, but the allocator **kept it** for future reuse instead of returning it to the OS. The classic cause is **memory fragmentation**:

```text
| 10MB used | 5MB free | 15MB used | 2MB free | 12MB used |
```

There's **7 MB free in total**, but it's split into separate holes. If Redis needs one **contiguous** 7 MB block, those holes can't serve it, so the process grows anyway.

Example: `used_memory: 37MB`, `used_memory_rss: 44MB`.

> `INFO memory` also shows **`mem_fragmentation_ratio`** = rss / used_memory. Around 1.0–1.5 is healthy; much higher means heavy fragmentation (Redis can defragment with `activedefrag yes`).

#### Case 2: `used_memory_rss` < `used_memory` (⚠️ very risky)

Redis believes it has allocated **more** than the OS says is in RAM.

**Why?** The OS has **swapped** some of Redis's memory pages **to disk** because of memory pressure.

```mermaid
flowchart TD
    R[Redis] --> V[Virtual addresses]
    V --> D[Some pages on DISK - swapped]
    V --> M[Some pages in RAM]
```

Redis always works with **virtual addresses**, not physical memory. Under pressure, the OS can quietly move some pages to disk and update the mapping, **and Redis may not even know**.

**Why is this dangerous?** When Redis touches a swapped-out page, the OS must load it back from disk first. That's a huge, unpredictable **latency spike** for an in-memory database. (In production, disable or minimise swap for Redis hosts.)

#### Case 3: `used_memory_rss` = `used_memory`

Both agree. Possible, but **not guaranteed**, because:
- the allocator itself has some internal overhead,
- the process needs memory for stacks, libraries and other internal structures,
- fragmentation adds overhead.

---

## 2. Memory limit (maxmemory)

The default configuration is:

```conf
maxmemory 0
```

`0` means **no limit**. Redis keeps allocating as long as the system lets it.

**What happens when RAM runs out?** Say the server has **8 GB**, Redis is using **7.5 GB**, and tries to allocate **another 1 GB**. Possible outcomes:

- The OS starts **swapping** → performance collapses.
- The OS's **OOM killer terminates** the Redis process.
- An allocation fails and Redis returns an **OOM error** to the client.

None of these are good. That's why we set **`maxmemory`**.

> **`maxmemory` is the ceiling for `used_memory`.** When Redis is about to cross it, Redis must either **free memory** (evict keys) or **refuse the write**.

Redis enforces this against the **total** across all threads:

```text
Redis instance, maxmemory = 1 GB
  Thread 1: 200 MB + Thread 2: 300 MB + Thread 3: 100 MB + Thread 4: 400 MB = 1 GB → limit reached
```

### Setting the limit

**Option 1: in the config file** (from the [Installation](04-installation-and-running.md#check-and-customise-configuration) notes)

![maxmemory in the conf file](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/11-conf-maxmemory.png)

```conf
port 6379
bind 127.0.0.1
dir /Users/<your-username>/redis-lab/data
loglevel notice
maxmemory 1mb
```

```bash
redis-server ~/redis-lab/my-redis.conf
```

**Option 2: at runtime with `CONFIG SET`** (for example inside Docker)

Docker Desktop → **Containers** → click the Redis container → **Exec** tab (a terminal inside the container), or simply `docker exec -it redis redis-cli`:

```bash
redis-cli CONFIG SET maxmemory 1mb
```

> ⚠️ `CONFIG SET` changes the setting **at runtime only**. It is lost when Redis restarts (unless you also run `CONFIG REWRITE` to save it to the config file).

Verify with `INFO memory`.

### Hitting the limit: OOM errors

With `maxmemory 1mb`, keep adding keys:

![OOM error when maxmemory is exceeded](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/11-oom-error.png)

```text
127.0.0.1:6379> SET k6 v6
(error) OOM command not allowed when used memory > 'maxmemory'.
```

Why did Redis refuse instead of making room? Check the policy:

![maxmemory-policy noeviction](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/11-noeviction.png)

```text
127.0.0.1:6379> CONFIG GET maxmemory-policy
1) "maxmemory-policy"
2) "noeviction"
```

The default policy is **`noeviction`**. When `maxmemory` is reached:
- Redis does **not** delete any existing keys.
- Commands that need **more memory** (writes) are **rejected** with an OOM error.
- **Read-only** commands keep working.

### Inside Redis: processCommand and performEvictions

The OOM error comes from a check that runs **before every command**, in `server.c → processCommand()`:

```c
/* (simplified) */
if (server.maxmemory) {
    int out_of_memory = (performEvictions() == EVICT_FAIL);  /* try to free memory first */

    /* is_denyoom_command is true only for commands that may grow memory (writes);
       read commands are never rejected here */
    if (out_of_memory && is_denyoom_command) {
        rejectCommand();   /* -OOM command not allowed ... */
        return C_OK;
    }
}
/* ... the command runs after this check */
```

And the eviction loop in `evict.c → performEvictions()`:

```c
/* simplified */
int performEvictions(void) {
    size_t tofree;                                    /* how much memory we need to free */

    if (getMaxmemoryState(&tofree) == C_OK)
        return EVICT_OK;                              /* under the limit: nothing to do */

    if (server.maxmemory_policy == MAXMEMORY_NO_EVICTION)
        return EVICT_FAIL;                            /* noeviction: fail the write */

    long long freed = 0;                              /* how much we've freed so far */
    while (freed < tofree) {
        sds bestkey = pickKeyToEvict();               /* chosen according to the policy */
        if (bestkey == NULL) return EVICT_FAIL;       /* nothing can be evicted */

        long long before = zmalloc_used_memory();
        dbDelete(db, bestkey);                        /* remove the key */
        freed += before - zmalloc_used_memory();      /* how much that freed */

        server.stat_evictedkeys++;                    /* shows up in INFO stats: evicted_keys */
        propagateDeletion(bestkey);                   /* send DEL to replicas and AOF */
    }
    return EVICT_OK;
}
```

#### Connecting the dots

![Execution flow](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/11-execution-flow.png)

```mermaid
flowchart TD
    A["server.c<br/>processCommand()"] --> B{"maxmemory<br/>limit crossed?"}
    B -- No --> E
    B -- Yes --> C["evict.c<br/>performEvictions()"]
    C --> P{Eviction policy?}
    P -- noeviction --> F[EVICT_FAIL]
    P -- any other policy --> K["Delete keys until<br/>enough space is freed"]
    K --> O[EVICT_OK]
    F --> E{"Out of memory<br/>AND write command?"}
    O --> E
    E -- Yes --> R[REJECT COMMAND - OOM error]
    E -- No --> X["server.c call()<br/>execute command on main thread"]
    X --> M{Needs memory?}
    M -- Yes --> Z["zmalloc.c zmalloc()<br/>(counter updated)"]
```

---

## 3. Eviction policies

When `maxmemory` is reached, `performEvictions()` calls `pickKeyToEvict()`. **Which** key it picks depends on the **eviction policy**.

### The policies

There are two families: policies that consider **any key**, and policies that only consider keys **with a TTL** (`volatile-*`).

| Policy | Which keys can be evicted | How the victim is chosen |
|---|---|---|
| `noeviction` *(default)* | None, writes get an OOM error | — |
| `allkeys-lru` | Any key | **Least Recently Used** |
| `allkeys-lfu` | Any key | **Least Frequently Used** |
| `allkeys-random` | Any key | Random |
| `volatile-lru` | Only keys with a TTL | Least Recently Used |
| `volatile-lfu` | Only keys with a TTL | Least Frequently Used |
| `volatile-random` | Only keys with a TTL | Random |
| `volatile-ttl` | Only keys with a TTL | **Smallest TTL left** (expiring soonest) |

```bash
CONFIG SET maxmemory-policy allkeys-lfu
```

Quick definitions:
- **LRU (Least Recently Used):** evict the key that **hasn't been accessed** (read or written) **for the longest time**.
- **LFU (Least Frequently Used):** evict the key with the **lowest access frequency**.

> ❓ **The big question:** *"Say I have 1 million keys. LRU/LFU needs some kind of sorting by idle time or frequency. How does Redis do that without adding latency or using lots of memory?"*
>
> Two pieces answer this: a tiny per-key field, and sampling.

### The 24-bit `lru` field: one field, two jobs

Every value's `redisObject` header (in `server.h`) carries one extra field:

```c
struct redisObject {
    void *ptr;              // points to the actual value/data
    ...
    unsigned lru:LRU_BITS;  // 24 bits
};
```

> Don't be fooled by the name. The **same 24-bit `lru` field** is used for **both LRU and LFU**. Only one eviction policy is active at a time, so one field is enough. What changes is **what it stores**.

```text
LRU mode:  [            24 bits: last access time            ]
LFU mode:  [ 16 bits: last decrement time | 8 bits: counter  ]
```

### LRU: idle time

In LRU mode, the 24 bits hold the key's **last access time**. From that, Redis computes:

```text
IDLE TIME = CURRENT TIME − KEY'S LAST ACCESS TIME
```

Every time the key is accessed, the field is updated to "now".

```text
127.0.0.1:6379> CONFIG SET maxmemory-policy allkeys-lru
OK
127.0.0.1:6379> SET a 1
OK
127.0.0.1:6379> SET b 2
OK
(wait about 30 seconds, then read a)
127.0.0.1:6379> GET a
"1"
127.0.0.1:6379> OBJECT IDLETIME a
(integer) 0
127.0.0.1:6379> OBJECT IDLETIME b
(integer) 31
```

`a` was just touched (idle 0s); `b` has been idle for 31s, so under LRU, `b` is the better eviction candidate.

### LFU: frequency + decay

In LFU mode the 24 bits are split:
- **16 bits** → last time the counter was decremented (a coarse timestamp, in minutes)
- **8 bits** → **access frequency counter** (0–255)

> The 8-bit counter is **logarithmic**, not a plain count: the more hits a key already has, the less likely each new hit increments it (tunable via `lfu-log-factor`). That's how 8 bits can represent millions of accesses. New keys start at 5, so they aren't evicted instantly.

#### Interview question: the "burst vs steady" problem

> - **Key1:** accessed **1000 times in 1 minute**, then **never again** for a month.
> - **Key2:** accessed only **1–2 times a day**, every day.
>
> Under LFU, which one should be evicted?

If we only looked at the raw counter, **Key2** would be evicted (3 < 1000). That's clearly wrong, because Key1 is dead.

Redis fixes this with **decay**: as time passes without access, a key **loses importance**.

```bash
CONFIG SET lfu-decay-time 2     # in minutes (default is 1)
```

- A **decay period** is one block of `lfu-decay-time` minutes.
- Each **full period** a key goes **without being accessed** costs it **1 point** on its frequency counter.

**Example:**

| | |
|---|---|
| Current frequency counter | 20 |
| Last access timestamp | 10:00 |
| Current time | 10:10 |
| `lfu-decay-time` | 2 minutes |

Decay periods elapsed = 10 / 2 = **5** → new counter = 20 − 5 = **15**.

So Key1's huge burst slowly fades away over the month, while Key2 keeps getting refreshed every day. LFU ends up evicting the right key. (Decay is applied lazily, whenever the key is accessed or considered for eviction.)

### How Redis avoids sorting a million keys

Now we know each key carries **idle time** (LRU) or a **counter** (LFU). But how does Redis "sort" 1M keys without latency or extra memory?

> **The answer: it doesn't sort all the keys at all.**

Instead it uses **random sampling**:

1. When eviction is needed, Redis picks a **small random sample** of keys (default **5**; configurable).
2. It sorts **only those sampled keys** and evicts the best candidate.

```bash
CONFIG SET maxmemory-samples 10    # bigger sample = closer to "true" LRU/LFU, slightly more CPU
```

This is an **approximation** of LRU/LFU, but in practice it's very close to perfect, and it costs almost nothing.

**When does sampling happen?** At eviction time, inside `performEvictions()` → `pickKeyToEvict()`:

1. **Sample** keys and (re)fill the **eviction pool**:
   ```c
   int sampled = evictionPoolPopulate(db, kvs, pool, &candidates);
   ```
2. Keep the pool **sorted in ascending order**.
3. Evict from the **best** end of the pool.

> The **eviction pool** (16 entries) survives between eviction rounds, so good candidates found earlier aren't forgotten. That makes the approximation even better.

### The eviction pool and the 255 − frequency trick

**LRU**: the pool is sorted by **idle time**, ascending:

| Key | Idle time |
|---|---|
| A | 10 s |
| B | 50 s |
| C | 100 s |
| D | 20 s |

Ascending: `A(10) → D(20) → B(50) → C(100)`.
The **highest idle time (C)** is the best candidate, and it's at the **end**.

Redis always evicts by walking the pool **from the back**:

```c
/* Go backward from best to worst element to evict. */
for (k = EVPOOL_SIZE-1; k >= 0; k--) { ... }
```

**LFU**: sorting by frequency, ascending:

| Key | Frequency |
|---|---|
| A | 10 |
| B | 2 |
| C | 5 |
| D | 15 |

Ascending: `B(2) → C(5) → A(10) → D(15)`.

But Redis walks **from the back**, so it would evict **D(15)**, the *most* used key. ❌ Wrong!

**The fix:** LFU doesn't put the raw frequency in the pool. It stores an **eviction score**:

```text
Eviction score = 255 − frequency
```

(255 because the counter is 8 bits, and 8 bits max out at 255.) In `evict.c → evictionPoolPopulate()`:

```c
idle = 255 - LFUDecrAndReturn(kv);   /* also applies decay */
```

| Key | LFU frequency | Eviction score (255 − freq) |
|---|---|---|
| A | 10 | 245 |
| B | 2 | **253** |
| C | 5 | 250 |
| D | 15 | 240 |

Ascending by score: `D(240) → A(245) → C(250) → B(253)`.
Walking from the back → **B is evicted first**, the key with the **lowest** access frequency. ✅

This trick lets **one** pool and **one** "evict from the back" loop serve LRU, LFU and TTL policies alike: higher number always means "better to evict".

---

## Which policy should I pick?

| Situation | Good choice |
|---|---|
| Pure **cache**, some keys are hotter than others | `allkeys-lfu` (or `allkeys-lru`) |
| Cache where **recency** matters most | `allkeys-lru` |
| Redis holds **both** cache (with TTL) and must-keep data (no TTL) | `volatile-lru` / `volatile-lfu` |
| Access is uniformly random | `allkeys-random` |
| Redis is a **primary store**, so data must never silently disappear | `noeviction` (and monitor memory!) |

---

## Key takeaways

- Redis tracks its memory through **zmalloc/zfree**, which keep per-thread counters summed into **`used_memory`**.
- **`used_memory_rss`** (what the OS sees) > `used_memory` usually means **fragmentation**; **<** means **swapping**, which is dangerous.
- Default `maxmemory 0` = **unlimited**, which is risky. Set a limit.
- Default policy **`noeviction`** → writes fail with **OOM**, reads still work.
- `processCommand()` → `performEvictions()` runs **before every command** when a limit is set.
- One **24-bit `lru` field** per key stores either the last access time (**LRU**) or a timestamp + 8-bit logarithmic counter (**LFU**, with **decay**).
- Redis **doesn't sort all keys**. It **samples** (`maxmemory-samples`), keeps a small **eviction pool**, and evicts from the back. LFU uses **255 − frequency** so the same loop works.

---

[← Previous: Sorted Sets](10-sorted-sets.md) | [🏠 Index](README.md) | [Next: Atomicity & Transactions →](12-atomicity-and-transactions.md)
