# 11 · Redis Memory Management Part 1: Tracking and maxmemory

[← Previous: Sorted Sets](10-sorted-sets.md) | [🏠 Index](README.md) | [Next: Memory Management Part 2 →](12-memory-management-part-2.md)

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
- [Key takeaways](#key-takeaways)


## Why memory management matters

From the [Architecture](02-architecture-part-1.md) notes we know that **Redis keeps all of its data in RAM**, and **RAM is limited**.

So memory management answers two questions:

1. **How much RAM may Redis use?**
2. **What should it do when that limit is reached?**

We'll cover it in three steps. Steps 1 and 2 are in this chapter; step 3 (eviction policies) is in [Part 2](12-memory-management-part-2.md).

```mermaid
flowchart LR
    A["Step 1: Memory Tracking"] --> B["Step 2: Memory Limit & Configuration"] --> C["Step 3: Eviction Policies"]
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

## Key takeaways

- Redis tracks its memory through **zmalloc/zfree**, which keep per-thread counters summed into **`used_memory`**.
- **`used_memory_rss`** (what the OS sees) > `used_memory` usually means **fragmentation**; **<** means **swapping**, which is dangerous.
- Default `maxmemory 0` = **unlimited**, which is risky. Set a limit.
- Default policy **`noeviction`** → writes fail with **OOM**, reads still work.
- `processCommand()` → `performEvictions()` runs **before every command** when a limit is set.
- What happens when the limit is reached depends on the **eviction policy**, covered next in [Part 2](12-memory-management-part-2.md).

---

[← Previous: Sorted Sets](10-sorted-sets.md) | [🏠 Index](README.md) | [Next: Memory Management Part 2 →](12-memory-management-part-2.md)
