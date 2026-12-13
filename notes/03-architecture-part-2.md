# 03 · Redis Architecture: Part 2 (Client Buffers, I/O Threads, Hash Table, Response, Persistence)

[← Previous: Architecture Part 1](02-architecture-part-1.md) | [🏠 Index](README.md) | [Next: Installation & Running Redis →](04-installation-and-running.md)

---

## Table of Contents

- [Recap](#recap)
- [Step 4: The client sends data to Redis](#step-4-the-client-sends-data-to-redis)
- [Why I/O threads?](#doubt-1-whats-the-real-benefit-of-io-threads)
- [Why a buffer per client?](#doubt-2-why-keep-a-buffer-for-every-client)
- [Step 5: The main thread executes the command](#step-5-the-main-thread-executes-the-command)
  - [The main dictionary and redisObject](#the-main-dictionary-and-redisobject)
  - [type vs encoding](#type-vs-encoding)
  - [Is lookup really O(1)?](#interview-question-is-lookup-really-o1)
  - [Incremental rehashing](#incremental-rehashing-redis-never-stops-the-world)
- [Step 6: Sending the response](#step-6-sending-the-response)
- [Step 7: Persistence with fork() and copy-on-write](#step-7-persistence-with-fork-and-copy-on-write)
- [The full picture](#the-full-picture)
- [Key takeaways](#key-takeaways)

---

## Recap

From [Part 1](02-architecture-part-1.md):
- Redis has a listening socket (`fd 100`) and a connected socket for our client (`fd 200`), both watched by **epoll**.
- The client encoded `SET name Shrayansh` into **RESP**.
- The main thread is asleep in `epoll_wait()`.

Now the bytes actually travel.

---

## Step 4: The client sends data to Redis

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kernel (socket fd 200)
    participant EP as epoll
    participant EL as Main thread
    participant IO as I/O threads
    C->>K: TCP packets (RESP bytes)
    Note over K: bytes land in fd 200's<br/>kernel INPUT buffer
    K->>EP: fd 200 is ready to read
    EP-->>EL: epoll_wait() returns fd 200 READABLE
    EL->>IO: submit read task for fd 200
    IO->>K: read(fd 200)
    Note over IO: 1) read bytes from socket input buffer<br/>2) parse RESP<br/>3) put command in Client buffer (Redis memory)
    Note over EL: main thread waits for I/O threads to finish
    EL->>EL: read client buffers one by one → setCommand()
```

1. The RESP bytes arrive and sit in **fd 200's input buffer** inside the kernel.
2. The kernel tells epoll that `fd 200` is **ready to read**, and `epoll_wait()` returns.
3. The main thread hands out **read tasks** to I/O threads (or does them itself if I/O threads are disabled).
4. Reading means: copy bytes out of the socket → **parse RESP** → store the decoded command in that client's **client buffer** (inside Redis's own memory). For example, *Client1 buffer: `[SET name Shrayansh]`*.
5. The main thread waits until the I/O threads are done, then goes through the client buffers **one by one** and executes each complete command (here, `setCommand()`).

Two very common doubts come up here.

### Doubt 1: What's the real benefit of I/O threads?

Imagine data arrives on **200 connections at once** (fd 200 … fd 400). `epoll_wait()` returns all of them as readable.

![I/O threads and client buffers](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/03-io-threads-client-buffer.png)

Redis can **split the reading work**:

| Worker | Reads |
|---|---|
| I/O thread 1 | fd 200 – 275 |
| I/O thread 2 | fd 276 – 350 |
| Main thread | fd 351 – 400 |

Each thread runs on a different CPU core, so the **slow part** (copying bytes from sockets and parsing RESP) happens **in parallel**. Only the **execution** of commands stays on the single main thread. That's why command execution is still atomic.

> In practice, I/O threads are **off by default**. You enable them with `io-threads N` in `redis.conf`. They help most when there are many clients and large payloads, where network I/O, not command execution, is the bottleneck.

### Doubt 2: Why keep a buffer for every client?

Say we have 1,000 clients. Why maintain 1,000 buffers?

1. **Redis works in phases:**
   - first **read** the bytes from the sockets (in parallel, across many connections),
   - then **parse** them,
   - then **execute** (one by one, on the main thread).

   Since reading happens for many connections in parallel but execution happens one at a time, each client's parsed commands must wait somewhere: its **own** buffer.

2. **Partial commands:** remember the "multiple TCP packets" case from RESP? If only part of a command has arrived (say just `*3\r\n$3\r\nSET\r\n`), those bytes wait in that client's buffer. When the rest arrives, it's merged and parsed into a complete command. Without a per-client buffer, partial data from different clients would get mixed up.

---

## Step 5: The main thread executes the command

What actually happens when Redis runs `SET name Shrayansh`? Where does the data go?

### The main dictionary and redisObject

Redis keeps one big **hash table in RAM**, called the **main dictionary** (the *keyspace*).

```
Key = hash("name") → bucket K1

 Key  | Value
------+---------------------------------------------------------
 K1   | redisObject {
      |    type     : what kind of value (STRING, LIST, HASH, SET, ZSET ...)
      |    encoding : HOW the value is physically stored internally
      |    ptr      : pointer to the actual data
      | }
```

Every value is wrapped in a small header called a **`redisObject`**.

### type vs encoding

- **type** is what *we* see: STRING, LIST, HASH, SET, ZSET...
- **encoding** is an **internal** decision Redis makes to save memory and time.

Example:

```bash
HSET user:101 name "RJ" age "30" city "Pune"
```

```
redisObject {
    type     : HASH
    encoding : listpack
    ptr      : address 1000, size 80 bytes
}
```

![Listpack encoding for a small hash](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/03-listpack.png)

Because this hash is **small**, Redis doesn't build a real hash table for it. It stores the fields and values **back-to-back in one compact block of memory** called a **listpack**:

```
| name | RJ | age | 30 | city | Pune |
 start=1000                     end=1080
```

If the hash **grows large** (by default more than 128 fields, or any value longer than 64 bytes), Redis automatically **converts** it to a real hash table. The **type stays HASH**, and only the **encoding** changes. We never notice the switch.

> You can see the encoding yourself: `OBJECT ENCODING user:101` → `"listpack"`

### Interview question: "Is lookup really O(1)?"

> *"The main dictionary is a hash table, so lookups are O(1). But is that always true?"*

What the interviewer is getting at is **hash collisions**:

```
hash(name) = K1
hash(age)  = K1
...every key lands in K1

 Key | Value
-----+------------------------------------------------------
 K1  | redisObject1 → redisObject2 → redisObject3 → … → redisObjectN
```

If many keys land in the **same bucket**, Redis has to walk a chain, and the lookup becomes **O(N)**.

This has even been used as an attack: **Hash-Flooding DoS (HashDoS)**. An attacker who knows the hash function deliberately crafts thousands of keys that all hash to the same bucket, forcing worst-case behaviour.

That's why Redis says lookup is **O(1) on average**. Redis works hard to keep it that way:

- **Strong, seeded hash function (SipHash)**: the attacker can't predict which bucket a key will land in.
- **Rehashing**: when the table fills up, Redis grows it (roughly doubling), which spreads keys out and keeps chains short.

**True worst case is still O(N)**, but in practice you'll see O(1).

### Incremental rehashing: Redis never "stops the world"

Rehashing means every existing key must move to the new, bigger table. With millions of keys, doing that in one go would freeze Redis. So **does Redis stop while rehashing? No.**

```mermaid
flowchart LR
    A["ht[0] (old table)"] -- "a few buckets moved<br/>on every operation" --> B["ht[1] (new, ~2x bigger)"]
```

1. Redis creates a **second, bigger, empty** table alongside the current one: `ht[0]` (old) and `ht[1]` (new).
2. Instead of moving everything at once, Redis moves a **small number of buckets** from `ht[0]` to `ht[1]` **every time it processes a command** that touches that table (plus a little extra work in the background when idle).
3. During the transition **both tables exist**. A lookup checks `ht[0]` first and, if not found, `ht[1]`. New keys go straight into `ht[1]`.
4. When every bucket has been migrated, `ht[0]` is thrown away and `ht[1]` becomes the main table.

The cost of rehashing is spread thinly across many operations, so no single command pays a big price.

---

## Step 6: Sending the response

After `setCommand()` runs, Redis must reply with `+OK\r\n`. Replies are written into the socket's **output buffer** in the kernel, but that buffer has a **limited size**.

> If the client is slow to read and the kernel output buffer is already full, the kernel **won't accept** more bytes right now. **Will Redis wait?** No, because a single-threaded server can never afford to block.

```mermaid
flowchart TD
    A["Command executed → reply '+OK\r\n'"] --> B{"Space in kernel<br/>socket output buffer?"}
    B -- Yes --> C[Write reply bytes to socket] --> D[Kernel sends them to client]
    B -- No --> E["Store reply in Redis's<br/>Client output buffer"]
    E --> F["Ask epoll: tell me when fd 200 is WRITABLE"]
    F --> G[Main thread moves on to other clients]
    G -. "socket becomes writable" .-> H[epoll wakes Redis → write pending reply]
    H --> D
```

- **If there's space:** Redis writes the reply into the socket and the kernel sends it.
- **If not:** Redis parks the reply in the client's **own output buffer** (in Redis memory), asks epoll *"tell me when fd 200 can accept writes"*, and **moves on** to serve other clients. When epoll later reports the socket as **writable**, Redis flushes the pending reply.

After replying, Redis:
- checks the client buffers for any other **pending commands**, and if there are none,
- goes back to `epoll_wait()` and sleeps.

> 💡 This is why a slow client can't freeze Redis, but it *can* make Redis use extra memory for its output buffer. Redis protects itself with `client-output-buffer-limit` and disconnects clients that fall too far behind.

---

## Step 7: Persistence with fork() and copy-on-write

Redis can save data to disk in two ways (covered in depth in a later topic):

- **RDB (Redis Database)**: a point-in-time **snapshot** of all data.
- **AOF (Append Only File)**: a **log** of every write command.

**The problem:** writing gigabytes to disk takes time, and it must **not freeze the main thread**.

**The answer: `fork()`.** Redis creates a **child process** that does the saving while the parent keeps serving clients.

### "But won't fork() copy all 10 GB of memory?"

**No.** The OS uses **Copy-on-Write (CoW)**:

![Copy-on-write after fork](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/03-copy-on-write.png)

- Right after `fork()`, the child does **not** copy the parent's memory. Both processes' virtual memory simply **point to the same physical pages** in RAM.
- The child only needs to **read** memory and write it to disk, so sharing is perfect.
- Only when the **parent modifies** a page (because a client wrote some data) does the OS **copy that one page**, so the child still sees the original snapshot.

So `fork()` is fast, and extra memory is used **only for pages that change** while the snapshot is being written.

---

## The full picture

```mermaid
flowchart LR
    subgraph Client
      A[Spring Boot app] -->|Lettuce/Jedis encodes RESP| B[TCP socket]
    end
    B --> C[Kernel input buffer]
    C --> D{epoll says READABLE}
    D --> E[I/O threads: read + parse RESP]
    E --> F[Per-client query buffer]
    F --> G[Main thread executes<br/>one command at a time]
    G --> H[(Main dictionary<br/>hash table in RAM)]
    G --> I[Reply → output buffer]
    I --> J[Kernel output buffer → client]
    H -. fork + copy-on-write .-> K[(RDB / AOF on disk)]
```

---

## Key takeaways

- **I/O threads** parallelise the slow part (socket reads/writes + RESP parsing). **Execution stays single-threaded**, so commands stay atomic.
- Each client has its **own buffer**: reading happens in parallel and execution happens serially, and partial RESP commands need a place to wait.
- All keys live in the **main dictionary** (a hash table). Each value is a **`redisObject`** with a `type`, an internal `encoding` and a pointer.
- Lookups are **O(1) on average** (SipHash + rehashing); the true worst case is O(N).
- **Incremental rehashing** moves a few buckets per operation, so Redis never stalls.
- If a socket can't take the reply yet, Redis parks it in the client **output buffer** and waits for a **writable** event. It never blocks.
- Persistence uses **`fork()` + copy-on-write**, so saving to disk doesn't freeze the main thread.

---

[← Previous: Architecture Part 1](02-architecture-part-1.md) | [🏠 Index](README.md) | [Next: Installation & Running Redis →](04-installation-and-running.md)
