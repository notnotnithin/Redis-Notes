# 14 · Redis Optimistic and Pessimistic Locking

[← Previous: Atomicity and Transactions](13-atomicity-and-transactions.md) | [🏠 Index](README.md) | [Next: Amazon ElastiCache →](15-elasticache.md)

---

## Table of Contents

- [Why we need locking](#why-we-need-locking)
- [Optimistic locking with WATCH](#optimistic-locking-with-watch)
  - [The problem: deciding on a stale value](#the-problem-deciding-on-a-stale-value)
  - [The fix: WATCH](#the-fix-watch)
  - [Rules of WATCH](#rules-of-watch)
  - [Optimistic locking in Spring Boot](#optimistic-locking-in-spring-boot)
  - [Inside Redis: what EXEC actually checks (multi.c)](#inside-redis-what-exec-actually-checks-multic)
- [Interviewer follow-up: what if the critical section has no Redis commands?](#interviewer-follow-up-what-if-the-critical-section-has-no-redis-commands)
- [Pessimistic locking (a distributed lock)](#pessimistic-locking-a-distributed-lock)
- [Problem 1: a plain DEL can delete someone else's lock](#problem-1-a-plain-del-can-delete-someone-elses-lock)
  - [Safe delete with WATCH](#safe-delete-with-watch)
  - [Safe delete with DELEX (Redis 8.4+)](#safe-delete-with-delex-redis-84)
  - [Safe delete with a Lua script (any version)](#safe-delete-with-a-lua-script-any-version)
- [Problem 2: the lock expires while the owner is still working](#problem-2-the-lock-expires-while-the-owner-is-still-working)
  - [Solution 1: a big expiry time](#solution-1-a-big-expiry-time)
  - [Solution 2: keep extending the expiry (watchdog)](#solution-2-keep-extending-the-expiry-watchdog)
  - [Solution 3: fencing tokens](#solution-3-fencing-tokens)
- [Problem 3: deadlocks with multiple locks](#problem-3-deadlocks-with-multiple-locks)
- [Optimistic vs pessimistic: which one?](#optimistic-vs-pessimistic-which-one)
- [Key takeaways](#key-takeaways)

> **Prerequisite:** [Atomicity and Transactions](13-atomicity-and-transactions.md), especially `MULTI`/`EXEC`, the per-connection transaction queue and Spring's `SessionCallback`.

---

## Why we need locking

In the last chapter we saw that `MULTI`/`EXEC` runs a group of commands **back-to-back** with no other client in between. That protects the **execution**. It does **not** protect the **decision** we made *before* the transaction, based on data we read earlier.

Whenever several clients **read → decide → write** the same data, we need some kind of locking. There are two styles:

| Style | Attitude | How it works in Redis |
|---|---|---|
| **Optimistic** | "Conflicts are rare. I'll go ahead, and check at the end whether someone interfered." | `WATCH` + `MULTI`/`EXEC`. If a watched key changed, `EXEC` is cancelled and we **retry**. |
| **Pessimistic** | "Conflicts are likely. I'll grab a lock first so nobody else can even start." | A lock key: `SET lock:... <token> NX EX <seconds>`, released when done. |

---

## Optimistic locking with WATCH

- Optimistic locking is a concurrency-control mechanism that **prevents conflicts when multiple clients try to modify the same data at the same time**.
- It is also called **Check-and-Set (CAS)**.
- In other words: **before updating, check whether another client has modified the same key since you read it.**

In Redis, we get optimistic locking with **`WATCH`**.

### The problem: deciding on a stale value

Client A wants to withdraw 100 from `account:A`, but only if the balance is enough.

| Time | Client A | Client B | `account:A` |
|---|---|---|---|
| t1 | `GET account:A` → returns 500.<br/>A decides that 500 is enough. | | 500 |
| t2 | | `DECRBY account:A 450` | 50 |
| t3 | `MULTI`<br/>`DECRBY account:A 100`<br/>`EXEC` | | **-50** ❌ |

Client A made its decision using a **stale** value. A transaction guarantees that nobody interrupts the `EXEC`, but it does **not** guarantee that the data you read **earlier** is still the same.

### The fix: WATCH

The idea is simple: with **`WATCH`**, Redis **tracks whether a key was modified**.

```text
WATCH key1 [key2 ...]
```

During `EXEC`, Redis checks the watch result. If **any** watched key was modified after `WATCH` (it doesn't matter whether the new value is the same or different), the **whole transaction is aborted**.

| Time | Client A | Client B | `account:A` |
|---|---|---|---|
| t1 | `WATCH account:A`<br/>Redis starts monitoring the key.<br/>*modified = false* | | 500 |
| t2 | `GET account:A` → returns 500.<br/>A decides that 500 is enough. | | 500 |
| t3 | *modified = **true*** | `DECRBY account:A 450` | 50 |
| t4 | `MULTI`<br/>`DECRBY account:A 100`<br/>`EXEC` → **(nil)** | | **50** ✅ |

During `EXEC`, Redis finds that the watched key was modified, so the transaction is **aborted** and `EXEC` returns **nil**. Nothing was deducted. Client A should now **retry**: watch again, read the fresh balance (50), and decide again (this time: not enough).

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Redis
    participant B as Client B
    A->>R: WATCH account:A
    A->>R: GET account:A
    R-->>A: 500 (enough, let's withdraw 100)
    B->>R: DECRBY account:A 450
    Note over R: account:A = 50<br/>watched key is now dirty
    A->>R: MULTI
    A->>R: DECRBY account:A 100
    R-->>A: QUEUED
    A->>R: EXEC
    R-->>A: (nil), transaction aborted
    Note over A: retry with fresh data
```

### Rules of WATCH

- **`EXEC` or `DISCARD` removes all watches automatically.** Every retry must call `WATCH` again.
- If we decide **not** to continue (for example, the balance is too low), call **`UNWATCH`** to clear the watches. After `UNWATCH`, changes to those keys no longer abort anything.
- `WATCH` must be called **before** `MULTI` (calling it inside `MULTI` is an error).
- Watches belong to the **connection**, just like the transaction queue. `WATCH`, `GET`, `MULTI` and `EXEC` must all go over the **same connection**.
- A watched key that **expires** or is **deleted** also counts as modified.
- `WATCH` costs almost nothing, and the client never blocks. That's why it's called *optimistic*: we only pay (a retry) when a conflict really happens.

### Optimistic locking in Spring Boot

Because everything must happen on one connection, we put the whole read → decide → write cycle inside a **`SessionCallback`**, and wrap it in a **retry loop**:

```java
@Service
public class WalletService {

    private static final int MAX_RETRIES = 5;

    private final StringRedisTemplate redis;

    public WalletService(StringRedisTemplate redis) {
        this.redis = redis;
    }

    public boolean transfer(long amount) {
        for (int attempt = 1; attempt <= MAX_RETRIES; attempt++) {

            SessionCallback<List<Object>> callback = new SessionCallback<>() {
                @Override
                @SuppressWarnings("unchecked")
                public List<Object> execute(RedisOperations operations) throws DataAccessException {
                    RedisOperations<String, String> ops = operations;

                    ops.watch(List.of("account:A", "account:B"));

                    // real value: we are not inside MULTI yet
                    String raw = ops.opsForValue().get("account:A");
                    long balance = raw == null ? 0 : Long.parseLong(raw);

                    if (balance < amount) {
                        ops.unwatch();                          // clean exit
                        throw new InsufficientFundsException("account:A");
                    }

                    ops.multi();
                    ops.opsForValue().decrement("account:A", amount);
                    ops.opsForValue().increment("account:B", amount);
                    return ops.exec();                          // empty/null if a watched key changed
                }
            };

            List<Object> results = redis.execute(callback);

            // depending on the version, an aborted EXEC gives null or an empty list, so check both
            if (results != null && !results.isEmpty()) {
                return true;                                    // success
            }
            // cancelled by a conflict: loop and try again with fresh data
        }
        return false;                                           // too much contention, give up
    }
}
```

> 💡 Under heavy contention, add a small random sleep between retries so the competing clients don't keep colliding in lockstep.
>
> *(Small fixes compared with the course code: the template is injected through the constructor, since an `@Autowired private final` field can't compile, and the same `redis` variable is used throughout.)*

### Inside Redis: what EXEC actually checks (multi.c)

Let's confirm our understanding against the Redis source code ([`src/multi.c`](https://github.com/redis/redis/blob/unstable/src/multi.c#L35)). Simplified:

![Annotated multi.c: queueMultiCommand and execCommand](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/14-multi-c-source.png)

```c
/* src/multi.c (simplified) */
void queueMultiCommand(client *c /* ... */) {
    /* The transaction is already doomed, so do not waste memory storing more. */
    if (c->flags & (CLIENT_DIRTY_CAS | CLIENT_DIRTY_EXEC))
        return;

    /* ... copy the command name and arguments into c->mstate.commands ... */
    c->mstate.count++;                          /* one more command in the queue */
}

void execCommand(client *c) {
    if (!(c->flags & CLIENT_MULTI)) {
        addReplyError(c, "EXEC without MULTI");
        return;
    }

    /* Doomed transaction? Run nothing. */
    if (c->flags & (CLIENT_DIRTY_CAS | CLIENT_DIRTY_EXEC)) {
        if (c->flags & CLIENT_DIRTY_EXEC)
            addReplyErrorObject(c, shared.execaborterr);   /* EXECABORT ... */
        else
            addReply(c, shared.nullarray[c->resp]);        /* nil: WATCH failed */
        discardTransaction(c);
        return;
    }

    unwatchAllKeys(c);                                     /* watches are over */
    addReplyArrayLen(c, c->mstate.count);                  /* one reply per command */

    for (int j = 0; j < c->mstate.count; j++) {            /* THE LOOP */
        c->mstate.executing_cmd = j;
        call(c, CMD_CALL_FULL);                            /* an error is just a reply */
    }
    discardTransaction(c);                                 /* clear queue and flags */
}
```

| Code | What it means |
|---|---|
| `queueMultiCommand` returns early when the client is dirty | If the transaction is already doomed, there's no point queueing more commands. |
| `c->mstate.count++` | Insert the command into the client's queue and increase the count. |
| `EXEC without MULTI` | Calling `EXEC` without `MULTI` is an error. |
| `CLIENT_DIRTY_CAS` | Set when **a watched key was modified**. `EXEC` replies **nil** and discards the transaction. |
| `CLIENT_DIRTY_EXEC` | Set when a command failed at **queue time** (e.g. a syntax error). `EXEC` replies **`EXECABORT`** (see [chapter 13](13-atomicity-and-transactions.md#use-case-2-all-or-nothing-submission)). |
| `unwatchAllKeys(c)` | All good: first **UNWATCH all keys**... |
| the `for` loop + `call(...)` | ...then execute the queued commands **one by one**. A failing command just produces an error reply. That's why there's no rollback. |

How does `CLIENT_DIRTY_CAS` get set? Every command that modifies a key calls a "touch" hook. If any client is watching that key, Redis marks that client `CLIENT_DIRTY_CAS`. So the check at `EXEC` time is just a flag test: very cheap.

---

## Interviewer follow-up: what if the critical section has no Redis commands?

> "Okay, using `WATCH` you detect that someone else changed the key you're working on, and you abort at `EXEC`. But what if there's **no Redis command in the critical section**? How would you handle that?"

Example critical section:

1. Read order 42 from **PostgreSQL**.
2. Call the **payment API**.
3. `UPDATE orders ... WHERE id = 42` in **PostgreSQL**.

A first attempt might look like this:

```text
WATCH order:42
MULTI
   a. Read order 42 from PostgreSQL       ← not a Redis command!
   b. Call the payment API                 ← not a Redis command!
   c. UPDATE order 42 in PostgreSQL        ← not a Redis command!
EXEC
```

This doesn't work:

- `WATCH` only tells us whether a **Redis key** was modified.
- `MULTI`/`EXEC` can only queue **Redis commands**. Steps a, b and c run in our application, against PostgreSQL and an HTTP API. Redis never sees them, so it can't queue, isolate or cancel them.

So how do we solve it? With **pessimistic locking**: take a lock *before* entering the critical section, so no other client can enter at the same time.

---

## Pessimistic locking (a distributed lock)

In pessimistic locking, we **manually acquire a lock** (a Redis key) so that multiple clients **cannot work on the same data at the same time**. The lock key protects *anything*, including PostgreSQL and HTTP calls, because every client agrees to take the lock first.

```text
SET lock:order:42 <unique-token> NX EX 30
```

- **`NX`**: set only if the key does **not** exist, so only one client can win.
- **`EX 30`**: the lock **expires after 30 seconds**, so a crashed client can't hold it forever.
- **`<unique-token>`**: a random value (e.g. a UUID) that proves **who owns** the lock. We'll see why this matters very soon.

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Redis
    participant B as Client B
    A->>R: SET lock:order:42 client-A-token NX EX 30
    R-->>A: OK
    Note over R: lock:order:42 = client-A-token<br/>valid for 30 s
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: (nil), key already exists, B is refused
    Note over A: A does its work
    A->>R: DEL lock:order:42
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: OK
    Note over R: lock:order:42 = client-B-token<br/>valid for 30 s
```

### In Spring Boot

`SET ... NX EX` is `setIfAbsent` (covered in [Strings](06-strings.md#string-commands--spring-methods)):

```java
String key = "lock:order:42";
String token = UUID.randomUUID().toString();

Boolean acquired = stringRedisTemplate.opsForValue()
        .setIfAbsent(key, token, Duration.ofSeconds(30));

if (Boolean.TRUE.equals(acquired)) {
    try {
        // critical section: read order from PostgreSQL, call payment, update order in PostgreSQL
    } finally {
        stringRedisTemplate.delete(key);        // ⚠️ unsafe, see Problem 1
    }
} else {
    // someone else holds the lock: wait and retry, or return "busy"
}
```

This simple lock has three problems. Let's fix them one by one.

---

## Problem 1: a plain DEL can delete someone else's lock

This is the **worst** problem: **`DEL` does not check who owns the key.**

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Redis
    participant B as Client B
    participant C as Client C
    A->>R: SET lock:order:42 client-A-token NX EX 30
    R-->>A: OK
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: (nil), refused
    Note over A: A is slow, takes more than 30 s
    Note over R: 30 s pass, lock expires
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: OK (B is in the critical section)
    A->>R: DEL lock:order:42
    Note over R: A deleted B's lock!
    C->>R: SET lock:order:42 client-C-token NX EX 30
    R-->>C: OK
    Note over B,C: B and C are both in the critical section ❌
```

What we want is a **safe delete**: *I should only delete the lock if it still holds **my** token.*

A naive `GET` → compare → `DEL` in application code is **not** safe, because the lock could expire and be taken by someone else between our `GET` and our `DEL`. The check and the delete must happen **atomically**. There are three ways to do that.

### Safe delete with WATCH

If anybody changes the lock key after we start watching it, our `EXEC` is cancelled and **nothing is deleted**.

![Safe delete with WATCH: flowchart](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/14-safe-delete-watch-flow.png)

```mermaid
flowchart TD
    S["SET lock:order:42 client-A-token NX EX 30"] --> W["WATCH lock:order:42"]
    W --> CS["Critical section business logic"]
    CS --> G["GET lock:order:42"]
    G --> Q{"Is it my token?"}
    Q -- No --> U["UNWATCH and stop: not mine"]
    Q -- Yes --> M["MULTI, queue DEL lock:order:42"]
    M --> E["EXEC"]
    E --> R{"EXEC result"}
    R -- "[1]" --> L["Lock released ✅"]
    R -- nil --> K["Key changed: nothing deleted"]
    K -- "read again, decide again" --> W
```

> ℹ️ The course diagram loops straight back to `GET`. Since `EXEC` always clears the watches, the retry has to **`WATCH` again** before the `GET`, so the loop above goes back to `WATCH`.

Walking through the dangerous case (Client A is slow, its lock expires, and Client B takes the lock):

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Redis
    participant B as Client B
    A->>R: SET lock:order:42 client-A-token NX EX 30
    R-->>A: OK
    A->>R: WATCH lock:order:42
    Note over A: critical section takes more than 30 s
    A->>R: GET lock:order:42
    R-->>A: client-A-token (still mine, proceed)
    Note over R: 30 s pass, lock expires
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: OK
    A->>R: MULTI, DEL lock:order:42, EXEC
    R-->>A: (nil), watched key was modified
    A->>R: WATCH + GET lock:order:42 (read again)
    R-->>A: client-B-token
    A->>R: UNWATCH
    Note over A: not mine anymore, STOP<br/>B's lock is untouched ✅
```

This works, but it's **five commands and a retry loop** just to delete a key. There are simpler ways.

### Safe delete with DELEX (Redis 8.4+)

From **Redis 8.4.0**, we don't need `WATCH`, token validation, `MULTI` or `EXEC` any more. There's one atomic command:

```text
DELEX key IFEQ value
```

*"Delete the key only if its value equals this value."* It returns `1` if the key was deleted, `0` if not.

So each client simply does:

```text
DELEX lock:order:42 IFEQ client-A-token
```

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Redis
    participant B as Client B
    A->>R: SET lock:order:42 client-A-token NX EX 30
    R-->>A: OK
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: (nil), refused
    Note over A: A is slow, takes more than 30 s
    Note over R: 30 s pass, lock expires
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: OK
    A->>R: DELEX lock:order:42 IFEQ client-A-token
    R-->>A: 0, value doesn't match, nothing deleted
    Note over R: B's lock is safe ✅
```

> If your Spring Data Redis version has no method for `DELEX` yet, you can send it as a raw command, e.g. `connection.execute("DELEX", key, "IFEQ", token)` inside a `RedisCallback`.

### Safe delete with a Lua script (any version)

Before Redis 8.4, the standard solution (and still a perfectly good one) is a tiny **Lua script**. Redis runs a script **atomically**: no other command runs while it executes. *(This option isn't in the course PDF, but it's the most widely used.)*

```text
EVAL "if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end" 1 lock:order:42 client-A-token
```

```java
private static final RedisScript<Long> UNLOCK = new DefaultRedisScript<>(
        "if redis.call('GET', KEYS[1]) == ARGV[1] then " +
        "  return redis.call('DEL', KEYS[1]) " +
        "else return 0 end",
        Long.class);

public boolean unlock(String key, String token) {
    Long deleted = stringRedisTemplate.execute(UNLOCK, List.of(key), token);
    return deleted != null && deleted == 1L;
}
```

| Safe-delete option | Commands | Works on |
|---|---|---|
| `WATCH` + `GET` + `MULTI`/`DEL`/`EXEC` | 5, plus a retry loop | All versions |
| Lua script (`EVAL`) | 1 | All versions |
| `DELEX key IFEQ token` | 1 | Redis **8.4+** |

---

## Problem 2: the lock expires while the owner is still working

Safe delete stops A from deleting B's lock. But look at the timeline again: after A's lock expired, **B entered the critical section while A was still in it**.

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Redis
    participant B as Client B
    A->>R: SET lock:order:42 client-A-token NX EX 30
    R-->>A: OK
    Note over A: A is in the critical section,<br/>takes more than 30 s
    Note over R: 30 s pass, lock expires
    B->>R: SET lock:order:42 client-B-token NX EX 30
    R-->>B: OK
    Note over A,B: BOTH A and B are in the critical section ❌
```

How do we handle this? Three solutions.

### Solution 1: a big expiry time

- Set the timer **much longer** than the slowest work we expect.
- For example, if the work normally takes 2 s and 20 s at worst, use **60 s**.

```java
redis.opsForValue().setIfAbsent(key, token, Duration.ofSeconds(60));
```

**The cost:** if a client **crashes** while it holds the lock, the key stays until the timer ends, and **every other client waits** that long. And there's still no real guarantee: a long GC pause or a slow network call could still exceed 60 s.

### Solution 2: keep extending the expiry (watchdog)

The idea:

- Keep the timer **short**, for example **10 s**.
- While the work runs, a **background thread extends the timer** every ~3 s.
- If the client crashes, the background thread dies with it, so the lock expires quickly (within 10 s).

```mermaid
sequenceDiagram
    participant W as Worker thread (Client A)
    participant T as Renew thread (Client A)
    participant R as Redis
    W->>R: SET lock:order:42 token NX EX 10
    R-->>W: OK
    W->>T: start renewing every ~3 s
    loop while the work runs
        T->>R: still my token? then EXPIRE lock:order:42 10
        R-->>T: renewed
    end
    W->>T: stop renewing
    W->>R: safe delete (DELEX / Lua)
```

**LockService.java**: renew only if **we still hold the lock**. Most of this method is validation:

```java
public boolean renew(String key, String token, Duration ttl) {
    Boolean result = redis.execute(new SessionCallback<Boolean>() {
        @Override
        @SuppressWarnings("unchecked")
        public Boolean execute(RedisOperations operations) throws DataAccessException {
            RedisOperations<String, String> ops = operations;

            // monitor this key for any modification
            ops.watch(key);

            // do I still hold the lock? compare the token
            String current = ops.opsForValue().get(key);

            // if not, I must not touch the expiry
            if (!token.equals(current)) {
                ops.unwatch();
                return false;
            }

            // if yes, extend the expiry, but only if the key wasn't modified meanwhile
            ops.multi();
            ops.expire(key, ttl);
            List<Object> results = ops.exec();
            return results != null && !results.isEmpty();
        }
    });
    return Boolean.TRUE.equals(result);
}
```

> The same check-then-extend could also be a one-line Lua script: `if GET == token then PEXPIRE`.

**LockScheduler.java**: runs `renew` on a timer. (`ScheduledExecutorService` runs tasks after a delay; `newSingleThreadScheduledExecutor()` creates one worker thread.)

```java
public class LockScheduler implements AutoCloseable {

    private final ScheduledExecutorService timer = Executors.newSingleThreadScheduledExecutor();

    public LockScheduler(LockService lockService, String key, String token, Duration ttl) {
        // renew three times per TTL, e.g. every ~3.3 s for a 10 s lock
        long interval = ttl.toMillis() / 3;

        // scheduleWithFixedDelay(task, initialDelay, delay, unit)
        timer.scheduleWithFixedDelay(() -> {
            try {
                lockService.renew(key, token, ttl);
            } catch (Exception e) {
                // log it; the next run will try again
            }
        }, interval, interval, TimeUnit.MILLISECONDS);
    }

    @Override
    public void close() {
        timer.shutdownNow();        // stop renewing
    }
}
```

**Usage:**

```java
String key = "lock:order:42";
String token = UUID.randomUUID().toString();

if (Boolean.TRUE.equals(redis.opsForValue().setIfAbsent(key, token, Duration.ofSeconds(10)))) {
    // start the renewer just before entering the critical section
    try (LockScheduler renewer = new LockScheduler(lockService, key, token, Duration.ofSeconds(10))) {
        // critical section
    } finally {
        lockService.unlock(key, token);     // safe delete
    }
}
```

> ⚠️ If `renew` ever returns `false`, **we have lost the lock**. A careful implementation tells the worker to stop instead of carrying on.
>
> 💡 Libraries such as **Redisson** do exactly this for you (Redisson calls it the *lock watchdog*).

Even a watchdog can't help if the **whole process freezes** (a long GC pause, or the VM being paused): the renew thread freezes too, the lock expires, and the client wakes up still believing it holds the lock. That's what Solution 3 handles.

### Solution 3: fencing tokens

The idea:

- Every client that takes the lock also gets a **number that only goes up** (a *fencing token*).
- Every write to the database **carries that number**, and the database accepts the write **only if the number is higher** than the one already stored.
- The check lives **in the database**, because that's the one place every writer must pass through. Even a client that wrongly believes it holds the lock can't do any damage.

We need **one extra column** in the table:

```sql
ALTER TABLE orders ADD COLUMN fence BIGINT NOT NULL DEFAULT 0;
```

The number comes from Redis `INCR`, which is atomic, so no two clients ever get the same number.

| Time | Client A | Client B | DB `fence` column |
|---|---|---|---|
| 0 s | Takes the lock: `SET lock:order:42 <A> NX EX 10`<br/>Gets a number: `INCR fence:order:42` → **33** | | 0 |
| 2 s | Starts the work, then **freezes** | | 0 |
| 31 s | *(frozen, lock expired)* | Takes the lock: `SET lock:order:42 <B> NX EX 10`<br/>Gets a number: `INCR fence:order:42` → **34** | 0 |
| 32 s | *(frozen)* | `UPDATE ... SET fence = 34 WHERE id = 42 AND fence < 34`<br/>→ changes **1 row** ✅ | 34 |
| 40 s | Wakes up:<br/>`UPDATE ... SET fence = 33 WHERE id = 42 AND fence < 33`<br/>→ changes **0 rows** (34 is not < 33) | | 34 |

A's write is **rejected**, so A knows it lost the lock and stops. The table data stays correct.

A real update looks like:

```sql
UPDATE orders
SET    status = 'PAID', fence = :myFence
WHERE  id = 42 AND fence < :myFence;
-- 0 rows updated → someone with a newer lock already wrote: stop
```

| Solution | Protects against | Cost |
|---|---|---|
| Big expiry | Slow but normal work | Long wait after a crash |
| Watchdog renewal | Work of unknown length | A background thread, and the client must stop if renewal fails |
| Fencing token | Even frozen / paused clients | An extra column and a conditional write in the database |

---

## Problem 3: deadlocks with multiple locks

Some work needs **more than one lock**, for example a transfer between two accounts. If two clients take the same locks in a **different order**, each one ends up waiting for a lock the other holds. Neither can move: a **deadlock**.

| Time | Client A (transfer 1 → 2) | Client B (transfer 2 → 1) |
|---|---|---|
| 0 s | Locks `lock:acct:1` ✅ | Locks `lock:acct:2` ✅ |
| 1 s | Wants `lock:acct:2`. B holds it, so A waits. | Wants `lock:acct:1`. A holds it, so B waits. |
| 2 s – 30 s | Still waiting | Still waiting |
| 30 s | Timers expire, the work is lost or retried | Timers expire, the work is lost or retried |

(The lock expiry at least breaks the deadlock eventually, but only after both clients have wasted 30 seconds.)

### Solution: always lock in sorted order

Every client **sorts the keys** (for example by key name) and always takes the locks in that order.

| Time | Client A (1 → 2), locks 1 then 2 | Client B (2 → 1), keys sorted: locks 1 then 2 |
|---|---|---|
| 0 s | Locks acct 1 ✅ | Tries acct 1. It's taken, so B waits **holding nothing**. |
| 1 s | Locks acct 2 ✅ | Still waiting for acct 1 |
| 2 s | Work done, unlocks both | Gets acct 1 ✅ |
| 3 s | | Gets acct 2 ✅, starts its own work |

Because nobody ever holds a "later" lock while waiting for an "earlier" one, a cycle can't form.

```java
List<String> keys = new ArrayList<>(List.of("lock:acct:2", "lock:acct:1"));
Collections.sort(keys);            // always the same order for every client
for (String k : keys) {
    // acquire k (wait/retry until acquired or timeout)
}
```

### Alternative: back off and retry

If a client cannot acquire **all** the locks it needs within a timeout, it should:

1. **Stop** trying to acquire more locks.
2. **Release** every lock it already holds.
3. **Wait a random time** (jitter), so the clients don't collide again in lockstep.
4. **Retry** acquiring all the locks.

---

## Optimistic vs pessimistic: which one?

| | Optimistic (`WATCH`) | Pessimistic (lock key) |
|---|---|---|
| Waits for others? | Never blocks; retries on conflict | Others wait (or are refused) while the lock is held |
| Protects | Redis keys only | Anything: DB, APIs, files... |
| Best when | Conflicts are **rare**, and the work is all Redis commands | Conflicts are **common**, or the critical section is outside Redis |
| Cost of a conflict | Redo the work | Waiting time |
| Main pitfalls | Retry storms under heavy contention | Lock expiry, unsafe delete, deadlocks |

> 💡 If the logic is "read some Redis keys, decide, write some Redis keys", a **Lua script** is often simpler than either: it runs atomically on the server, so there's nothing to watch and nothing to lock.

---

## Key takeaways

- `MULTI`/`EXEC` protects the **execution**, not the **decision** made from data read earlier.
- **Optimistic locking** = `WATCH` keys → read → decide → `MULTI` … `EXEC`. If a watched key changed, `EXEC` returns **nil** and we **retry**. `EXEC`/`DISCARD` clear the watches; `UNWATCH` clears them manually.
- Inside Redis, a modified watched key just sets the `CLIENT_DIRTY_CAS` flag on the watching client, and `EXEC` checks that flag before running anything.
- `WATCH` can't protect work **outside Redis** (DB queries, API calls). For that, use **pessimistic locking**: `SET lock:<id> <token> NX EX <ttl>`.
- **Never release a lock with a plain `DEL`.** Delete only if the value is still **your token**: `DELEX key IFEQ token` (Redis 8.4+), a **Lua script**, or `WATCH` + `MULTI`/`EXEC`.
- A lock can **expire while its owner is still working**. Mitigate with a generous TTL, a **watchdog** that renews the TTL, and **fencing tokens** checked by the database.
- Avoid **deadlocks** by taking multiple locks in **sorted order**, or by releasing everything and retrying after a random delay.

---

[← Previous: Atomicity and Transactions](13-atomicity-and-transactions.md) | [🏠 Index](README.md) | [Next: Amazon ElastiCache →](15-elasticache.md)
