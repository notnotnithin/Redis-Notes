# 13 · Redis Atomicity and Transactions

[← Previous: Memory Management Part 2](12-memory-management-part-2.md) | [🏠 Index](README.md) | [Next: Optimistic and Pessimistic Locking →](14-optimistic-and-pessimistic-locking.md)

---

## Table of Contents

- [Every command is atomic](#every-command-is-atomic)
- [But multiple commands are not one unit](#but-multiple-commands-are-not-one-unit)
- [Fix #1: prefer a single atomic command](#fix-1-prefer-a-single-atomic-command)
- [When one command isn't enough](#when-one-command-isnt-enough)
- [Redis transactions: MULTI / EXEC / DISCARD](#redis-transactions-multi--exec--discard)
- [Use-case #1: Isolation (step by step)](#use-case-1-isolation-step-by-step)
- [Transactions in Spring: the connection trap](#transactions-in-spring-the-connection-trap)
- [Use-case #2: All-or-nothing submission](#use-case-2-all-or-nothing-submission)
- [Use-case #3: No all-or-nothing execution (no rollback!)](#use-case-3-no-all-or-nothing-execution-no-rollback)
- [Summary: what transactions do and don't guarantee](#summary-what-transactions-do-and-dont-guarantee)
- [Key takeaways](#key-takeaways)

> **Prerequisite:** a good understanding of [Redis Architecture Part 1](02-architecture-part-1.md) and [Part 2](03-architecture-part-2.md), especially the single main thread and per-client buffers.

---

## Every command is atomic

![Single-threaded command execution](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/13-single-thread-model.png)

```mermaid
flowchart LR
    A[Client A] --> SA["Socket A buffer:<br/>INCR stock"]
    B[Client B] --> SB["Socket B buffer:<br/>INCR stock"]
    C[Client C] --> SC["Socket C buffer:<br/>GET stock"]
    SA -- 1st --> M["Main thread (event loop)<br/>read bytes → parse → execute → reply"]
    SB -- 2nd --> M
    SC -- 3rd --> M
    M --> K[(Keys in memory)]
```

- **Every Redis command is atomic**, because Redis runs commands **one at a time** on a single main thread.
- While one command is running, **no other command can start**. Nobody ever sees a "half-done" `INCR`.

---

## But multiple commands are not one unit

> Redis executes **each command** atomically, but it **doesn't treat several commands as one unit**.

**Example: two tickets sold from a stock of one.** Each individual command below is atomic, and the result is **still wrong**:

| Time | Client A | Client B | `ticket:stock` |
|---|---|---|---|
| t1 | `GET ticket:stock` → 1 | | 1 |
| t2 | | `GET ticket:stock` → 1 | 1 |
| t3 | `SET ticket:stock 0` (sold!) | | 0 |
| t4 | | `SET ticket:stock 0` (sold!) | 0 |

Both clients think they bought the **last ticket**. 😱

The race happens **in the gaps between commands**: the app **reads** a value, **thinks** about it, and **writes** back, and another client sneaks in between.

---

## Fix #1: prefer a single atomic command

Let Redis do the read-modify-write **inside one command**:

```text
127.0.0.1:6379> SET ticket:stock 1
OK
```

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Redis
    participant B as Client B
    A->>R: DECR ticket:stock
    R-->>A: 0  (got the last ticket ✅)
    B->>R: DECR ticket:stock
    R-->>B: -1 (stock was empty → undo + "sold out")
```

The **returned value** tells each client exactly what happened:
- **Client A** got `0`, so it bought the last ticket.
- **Client B** got `-1`, so the stock was already empty. It gives the unit back with `INCR` and shows **"sold out"**.

```java
Long left = redisTemplate.opsForValue().decrement("ticket:stock");
if (left != null && left >= 0) {
    confirmOrder();                                            // we got a ticket
} else {
    redisTemplate.opsForValue().increment("ticket:stock");     // -1 → 0 again
    throw new SoldOutException();
}
```

**Rule of thumb:** before writing multi-step logic, check whether **one built-in command** already does the whole job.

| What we want | ✅ Use this atomic command | ❌ Instead of this racy pair |
|---|---|---|
| Counter | `INCR`, `DECR`, `INCRBY`, `DECRBY` | `GET` then `SET` |
| Create only if absent (locks, dedupe) | `SET key value NX EX 30` | `EXISTS` then `SET` |
| Store a value and a timeout together | `SET key value EX 60` | `SET` then `EXPIRE` |
| Replace a value and read the old one | `SET key value GET` | `GET` then `SET` |
| Write many keys so nobody sees half of them | `MSET k1 v1 k2 v2` | several `SET` calls |
| Push many items to a list | `LPUSH list a b c` | three `LPUSH` calls |
| Counter inside a hash | `HINCRBY user:1 visits 1` | `HGET` then `HSET` |

---

## When one command isn't enough

Sometimes the job needs **several** commands that must change together:

- **Transfer money:** `DECRBY account:A 100` **and** `INCRBY account:B 100`.
  If the app crashes between the two, 100 units **vanish**.
- **Place an order:** reduce stock, add the order to a list, **and** add loyalty points. All three keys must change **as one unit**.

That's where **Redis transactions** come in.

---

## Redis transactions: MULTI / EXEC / DISCARD

> A Redis transaction lets us **collect several commands in a queue**, and then **run all of them in one uninterrupted step**.

Redis transactions give **two guarantees**:

| Guarantee | Meaning |
|---|---|
| **Isolation** | The commands in a transaction run **one after another with no other client's command in between**. |
| **All-or-nothing *submission*** | If any command has a **queue-time error** (e.g. wrong syntax), Redis marks the transaction **dirty** and **rejects the entire transaction**. Nothing runs. |

And three commands:

| Command | What it does |
|---|---|
| **`MULTI`** | Starts the transaction. From now on, this connection only **queues** commands (they are **not executed yet**). Each reply is `QUEUED`. |
| **`EXEC`** | Runs all queued commands **in order** and returns **all results in one array**. |
| **`DISCARD`** | Throws the queue away and leaves the transaction. **Nothing runs.** |

**Example: transfer ₹100 from account A to account B**

```text
127.0.0.1:6379> SET account:A 500
OK
127.0.0.1:6379> SET account:B 200
OK
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379(TX)> DECRBY account:A 100
QUEUED
127.0.0.1:6379(TX)> INCRBY account:B 100
QUEUED
127.0.0.1:6379(TX)> EXEC
1) (integer) 400
2) (integer) 300
```

---

## Use-case #1: Isolation (step by step)

Let's follow `MULTI → DECRBY → INCRBY → EXEC` through the architecture we already know.

```mermaid
sequenceDiagram
    participant C as Client1 (fd 200)
    participant EP as Kernel / epoll
    participant IO as I/O threads
    participant M as Main thread

    C->>EP: *1\r\n$5\r\nMULTI\r\n
    EP-->>M: fd 200 READABLE
    M->>IO: read + parse fd 200
    IO-->>M: Client1 buffer: [MULTI]
    M->>M: open Client1 transaction queue,<br/>set flag CLIENT_MULTI
    M-->>C: +OK

    C->>EP: DECRBY account:A 100
    EP-->>M: fd 200 READABLE
    M->>IO: read + parse
    IO-->>M: Client1 buffer: [DECRBY account:A 100]
    M->>M: CLIENT_MULTI set → append to queue (don't execute)
    M-->>C: +QUEUED

    C->>EP: INCRBY account:B 100
    Note over M: same flow → appended to queue
    M-->>C: +QUEUED

    C->>EP: EXEC
    EP-->>M: fd 200 READABLE
    M->>M: run queue in order, no other client in between:<br/>1) DECRBY account:A 100<br/>2) INCRBY account:B 100
    M->>M: discard queue, clear CLIENT_MULTI
    M-->>C: array of 2 replies [400, 300]
```

1. **MULTI**: the main thread sees `MULTI`, **opens a queue** for Client1 and sets the flag **`CLIENT_MULTI`** on this client. Reply: `OK`.
2. **DECRBY / INCRBY**: the main thread sees the `CLIENT_MULTI` flag, so instead of executing, it **appends the command to Client1's queue**. Reply: `QUEUED`.
3. **EXEC**: the main thread **runs every queued command back-to-back**. Since execution is single-threaded and Redis doesn't stop halfway through `EXEC`, **no other client's command can run in between**. The queue is then discarded and the client gets **one array** with all the replies.

> ⭐ **Very important:** there is **one transaction queue per client connection.**
> - Two clients on two connections → two separate client structures, each with its **own** queue.
> - All commands between `MULTI` and `EXEC` **must be sent on the same connection**, or they won't land in the same queue.

---

## Transactions in Spring: the connection trap

### ❌ Wrong way

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redisTemplate;

    @PostMapping("/transaction")
    public void transactionExample() {
        redisTemplate.multi();
        redisTemplate.opsForValue().decrement("account:A", 100);
        redisTemplate.opsForValue().increment("account:B", 100);
        List<Object> response = redisTemplate.exec();
    }
}
```

**`RedisTemplate` does not guarantee that these separate calls use the same physical connection.** Each call may borrow a connection from the pool and give it back afterwards.

![Wrong way: commands spread over different connections](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/13-wrong-way-connections.png)

Conceptually we could end up with:

```text
Application
  └─ Connection Pool
       ├─ Connection 1 : MULTI            → transaction queue opened on conn 1
       ├─ Connection 2 : DECR account:A   → runs immediately as a NORMAL command ❌
       ├─ Connection 2 : INCR account:B   → runs immediately as a NORMAL command ❌
       └─ Connection 1 : EXEC             → executes an empty transaction
```

The "transaction" protected nothing. (In practice Spring usually throws an error here, e.g. *"ERR EXEC without MULTI"*, which is still not what we want.)

### ✅ Right way: `SessionCallback`

`SessionCallback` makes RedisTemplate run **all the operations inside one callback on one connection**.

```mermaid
flowchart LR
    subgraph SC["SessionCallback.execute (same connection)"]
      a["multi()"] --> b["decrement(account:A, 100)"] --> c["increment(account:B, 100)"] --> d["exec()"]
    end
    SC --> C1["Connection 1<br/>(transaction queue)"]
```

```java
@PostMapping("/transaction")
public void transactionExample() {

    // implementation using an anonymous class
    SessionCallback<List<Object>> sessionCallbackObj = new SessionCallback<>() {
        @Override
        public List<Object> execute(RedisOperations operations) throws DataAccessException {
            operations.multi();
            operations.opsForValue().decrement("account:A", 100);
            operations.opsForValue().increment("account:B", 100);
            return operations.exec();      // results of both commands
        }
    };

    // pass the callback to redisTemplate: everything runs on ONE connection
    List<Object> results = redisTemplate.execute(sessionCallbackObj);
}
```

> Inside the callback, operations return `null` immediately (they're only queued). The real results come from `exec()`.
>
> *Alternative:* `redisTemplate.setEnableTransactionSupport(true)` + Spring's `@Transactional` also binds one connection to the current thread, but `SessionCallback` is the simplest and most explicit option.

---

## Use-case #2: All-or-nothing submission

```text
MULTI
DECRBY account:A 100
INCRBY account:B          ← syntax error: the increment value is missing
EXEC
```

```mermaid
sequenceDiagram
    participant C as Client A
    participant R as Redis
    C->>R: MULTI
    R-->>C: OK (queue created)
    C->>R: DECRBY account:A 100
    R-->>C: QUEUED
    C->>R: INCRBY account:B
    R-->>C: ERR wrong number of arguments
    Note over R: queue-time error → transaction marked DIRTY
    C->>R: EXEC
    R-->>C: EXECABORT (queue destroyed, NOTHING executed)
```

Even though `DECRBY account:A 100` was perfectly valid, Redis **rejects the entire transaction** because of the **queue-time** error. Nothing ran, so no money moved. ✅

---

## Use-case #3: No all-or-nothing execution (no rollback!)

Now suppose **both commands have correct syntax**, but the **data** is wrong:

```text
account:A = "5000"   (a number)
account:B = "ABC"    (a plain string!)
```

```java
@PostMapping("/transaction")
public void transactionExample() {
    redisTemplate.opsForValue().set("account:A", "5000");
    redisTemplate.opsForValue().set("account:B", "ABC");

    SessionCallback<List<Object>> sessionCallbackObj = new SessionCallback<>() {
        @Override
        public List<Object> execute(RedisOperations operations) throws DataAccessException {
            operations.multi();
            operations.opsForValue().decrement("account:A", 1000);
            operations.opsForValue().increment("account:B", 1000);
            return operations.exec();
        }
    };

    List<Object> results = redisTemplate.execute(sessionCallbackObj);
}
```

```mermaid
flowchart TD
    A[MULTI] --> B[Queue all commands] --> C[EXEC]
    C --> D["DECRBY account:A 1000<br/>✅ SUCCESS → account:A = 4000"]
    D --> E["INCRBY account:B 1000<br/>❌ ERROR: 'ABC' is not an integer"]
    E -- "NO rollback, keeps going" --> F[Any remaining commands still execute]
    F --> G["Transaction completes<br/>(Spring throws an exception for the failed command)"]
```

Final state, which is **inconsistent**:

| Account | Initial value | Final value |
|---|---|---|
| account:A | 5000 | **4000** |
| account:B | ABC | **ABC** |

1000 units left A but never arrived at B. 💸

**Why no rollback?** The error only shows up at **run time** (the value's type is only checked when the command executes). Redis deliberately doesn't support rollback, which keeps it simple and fast. Such errors are usually **programming bugs** (wrong key type), which should be caught in development.

> 💡 If you need "check, then act" logic (for example *only transfer if balance ≥ 100*), look at:
> - **`WATCH`**: optimistic locking. `EXEC` fails if a watched key changed after `WATCH`.
> - **Lua scripts / Redis Functions** (`EVAL`): run custom logic **atomically** on the server, including conditionals.

---

## Summary: what transactions do and don't guarantee

| Property | Redis `MULTI`/`EXEC` |
|---|---|
| **Isolation** (no other client's command in between) | ✅ Yes |
| **All-or-nothing submission** (queue-time/syntax errors abort everything) | ✅ Yes (`EXECABORT`) |
| **All-or-nothing execution** (rollback if a command fails at run time) | ❌ **No**. Other commands still run. |
| Conditional logic inside the transaction | ❌ No (use `WATCH` or Lua) |
| Requires the **same connection** for all commands | ⚠️ Yes. In Spring, use `SessionCallback`. |

---

## Key takeaways

- **Every single command is atomic** (single-threaded execution), but **a sequence of commands is not**.
- First choice: use a **single atomic command** (`INCR`, `DECR`, `SET NX EX`, `MSET`, `HINCRBY`...).
- `MULTI` queues commands per **connection**; `EXEC` runs them **back-to-back, isolated**; `DISCARD` drops them.
- **Queue-time errors** → whole transaction rejected (`EXECABORT`).
- **Run-time errors** → **no rollback**; the other commands still run.
- In Spring, **always run transactions inside `SessionCallback`**, or the commands may go to different pooled connections.

---

[← Previous: Memory Management Part 2](12-memory-management-part-2.md) | [🏠 Index](README.md) | [Next: Optimistic and Pessimistic Locking →](14-optimistic-and-pessimistic-locking.md)
