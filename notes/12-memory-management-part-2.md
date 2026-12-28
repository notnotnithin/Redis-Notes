# 12 · Redis Memory Management Part 2: Eviction Policies

[← Previous: Memory Management Part 1](11-memory-management-part-1.md) | [🏠 Index](README.md) | [Next: Atomicity and Transactions →](13-atomicity-and-transactions.md)

---

## Table of Contents

- [3. Eviction policies](#3-eviction-policies)
  - [The policies](#the-policies)
  - [The 24-bit lru field](#the-24-bit-lru-field-one-field-two-jobs)
  - [LRU: idle time](#lru-idle-time)
  - [LFU: frequency + decay](#lfu-frequency--decay)
  - [How Redis avoids sorting a million keys](#how-redis-avoids-sorting-a-million-keys)
  - [The eviction pool and the 255 − frequency trick](#the-eviction-pool-and-the-255--frequency-trick)
- [Which policy should I pick?](#which-policy-should-i-pick)
- [Key takeaways](#key-takeaways)

> **Prerequisite:** [Memory Management Part 1](11-memory-management-part-1.md), especially `maxmemory`, the `noeviction` OOM error and `performEvictions()`.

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

- When `maxmemory` is reached, `performEvictions()` picks victims according to `maxmemory-policy`. `allkeys-*` policies consider every key; `volatile-*` policies only consider keys with a TTL.
- One **24-bit `lru` field** per key stores either the last access time (**LRU**) or a timestamp + 8-bit logarithmic counter (**LFU**, with **decay**).
- Redis **doesn't sort all keys**. It **samples** (`maxmemory-samples`), keeps a small **eviction pool**, and evicts from the back. LFU uses **255 − frequency** so the same loop works.
- For a pure cache, start with `allkeys-lfu` or `allkeys-lru`. When Redis is the primary store, keep `noeviction` and monitor memory.

---

[← Previous: Memory Management Part 1](11-memory-management-part-1.md) | [🏠 Index](README.md) | [Next: Atomicity and Transactions →](13-atomicity-and-transactions.md)
