# 02 · Redis Architecture: Part 1 (I/O Multiplexing, Event Loop, RESP)

[← Previous: What is Redis](01-what-is-redis.md) | [🏠 Index](README.md) | [Next: Architecture Part 2 →](03-architecture-part-2.md)

---

## Table of Contents

- [Why is Redis so fast?](#why-is-redis-so-fast)
- [Process vs Thread (quick refresher)](#process-vs-thread-quick-refresher)
- [What "single-threaded" really means](#what-single-threaded-really-means)
- [Step 1: Redis server starts (socket → bind → listen → epoll)](#step-1-redis-server-starts)
- [Step 2: A client connects (handshake → accept queue → accept)](#step-2-a-client-connects)
- [Step 3: The client prepares the command (RESP)](#step-3-the-client-prepares-the-command-resp)
- [Key takeaways](#key-takeaways)

---

## Why is Redis so fast?

You've probably heard these interview questions:

- *Why is Redis so fast?*
- *Redis is single-threaded, so how is it still so fast?*

The usual answer is: **"Because Redis stores data in RAM."**

That's true, but it's **not the complete answer**. RAM is only one part of the story. Redis is fast because of several design decisions working together:

![Why Redis is fast](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/02-why-redis-is-fast.png)

```mermaid
flowchart TD
    F[Redis is fast because of] --> A[I/O Multiplexing]
    F --> B[Event Loop]
    F --> C[RESP protocol]
    F --> D[RAM storage]
    F --> E[I/O Threads]
    F --> G["fork() for persistence"]
```

| Reason | One-line meaning |
|---|---|
| **I/O multiplexing** | One thread can watch thousands of connections at once (via `epoll`/`kqueue`). |
| **Event loop** | A single main thread reacts to "ready" events instead of blocking on any one client. |
| **RESP protocol** | A very simple wire format that is extremely cheap to parse. |
| **RAM storage** | Data lives in memory, so there are no disk seeks on reads/writes. |
| **I/O threads** | Extra threads help with reading/writing socket bytes in parallel. |
| **`fork()` for persistence** | Saving to disk happens in a child process, so the main thread never freezes. |

To understand these properly, let's go one level deeper and follow a request from start to finish.

---

## Process vs Thread (quick refresher)

![Process vs Thread](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/02-process-vs-thread.png)

**Process**
- Think of a process as a **sealed apartment**. It has its own private memory space and its own resources.
- Nothing outside can read or write into it directly. It must go through a proper "door": OS-provided mechanisms like **sockets** or **shared memory**.

**Thread**
- A thread **lives inside a process** and runs code.
- All threads in the same process **share** that process's memory.

> **Why this matters:** Redis (one process) and our Spring Boot app (another process, the JVM) may run on the *same physical machine*, but they still have to talk over a **network connection (socket)**, because they are different processes.

---

## What "single-threaded" really means

When people say **"Redis is single-threaded"**, they mean:

> The thread that runs the **event loop** and **executes commands** is a single thread, the **main thread**.

- Only this main thread processes (executes) commands.
- Because only **one** thread executes commands, **no two commands ever run at the exact same time**. That's why every individual Redis command is **atomic**.
- Redis *does* have other threads (I/O threads, background threads for freeing memory, persistence helpers and so on), but **command execution** is single-threaded.

The actors we'll keep seeing:

| Actor | Role |
|---|---|
| **Redis Event Loop (main thread)** | Runs commands one by one; sleeps when nothing is ready. |
| **Kernel** | The OS. Owns sockets, buffers and the TCP stack. |
| **epoll** (Linux) / **kqueue** (macOS) | Kernel mechanism for **I/O multiplexing**: "wake me up when any of these sockets has something for me." |

---

## Step 1: Redis server starts

Let's say the Redis server starts on port **6912** (just an example port).

```mermaid
sequenceDiagram
    participant EL as Redis Event Loop (main thread)
    participant K as Kernel
    participant EP as epoll (inside kernel)
    EL->>K: socket()
    K-->>EL: fd 100 (empty socket object)
    EL->>K: bind(fd 100, port 6912)
    EL->>K: listen(fd 100)
    Note over K: socket state = LISTENING<br/>accept queue allocated
    EL->>EP: epoll_ctl(ADD, fd 100)
    Note over EP: watch list = [100]
    EL->>EP: epoll_wait()
    Note over EL: main thread sleeps until something is ready
```

### 1. `socket()`: create an empty socket

Redis asks the kernel to create a socket. The kernel returns a **file descriptor (fd)**, say `fd: 100`.

> A **file descriptor** is just a number that acts as a *reference* (handle) to the socket object living inside the kernel.

At this point the socket is empty:

```
fd: 100
  Remote IP & port : -
  Local IP & port  : -
  protocol         : -
  state            : -
  input buffer     : -
  output buffer    : -
```

### 2. `bind()`: attach the socket to a port

The kernel associates `fd: 100` with port **6912**:

```
fd: 100
  Remote IP & port : 0.0.0.0:0
  Local IP & port  : 0.0.0.0:6912
  protocol         : TCP
```

### 3. `listen()`: start accepting connections

- The socket's state becomes **LISTENING**.
- The kernel allocates an **accept queue** for this socket. This queue holds **fully established connections** that Redis hasn't picked up yet.
- For each listening socket the kernel keeps an **independent** accept queue. Redis opened one listening socket (port 6912), so one accept queue exists for it.

### 4. `epoll_ctl(ADD, fd:100)`: register interest

Redis tells epoll:

> "Please **add fd 100** to your watch list and **wake me up** when there is something for me on it."

### 5. `epoll_wait()`: go to sleep

The main thread now **sleeps**. It uses zero CPU until the kernel says some watched fd is ready. This is the heart of the **event loop**: *sleep → wake on event → handle it → sleep again.*

---

## Step 2: A client connects

Our Spring Boot app (client IP `10.0.0.5`, port `54321`) wants to connect to Redis (`192.168.1.50:6912`).

```mermaid
sequenceDiagram
    participant C as Client (10.0.0.5:54321)
    participant K as Kernel
    participant EP as epoll
    participant EL as Redis main thread
    C->>K: SYN
    K-->>C: SYN-ACK
    C->>K: ACK
    Note over K: connection established,<br/>placed in fd 100's accept queue
    K->>EP: listening socket fd 100 is READABLE
    EP-->>EL: epoll_wait() returns fd 100
    EL->>K: accept()
    K-->>EL: new socket fd 200 (ESTABLISHED)
    Note over EL: keeps calling accept()<br/>until the queue is drained
    EL->>EP: epoll_ctl(ADD, fd 200)
    Note over EP: watch list = [100, 200]
    EL->>EP: epoll_wait() (sleep again)
```

### 1. TCP 3-way handshake (done by the kernel)

`SYN → SYN-ACK → ACK`. Redis itself isn't involved yet. The kernel completes the handshake and places the new connection in **fd 100's accept queue**.

> **The accept queue size is configurable:**
> - Redis: `tcp-backlog 511`
> - Kernel (Linux): `net.core.somaxconn = 4096`
>
> Effective size = **min(tcp-backlog, somaxconn)** = **511** pending connections.
>
> (On macOS you may see a startup warning that the backlog of 511 can't be enforced because `kern.ipc.somaxconn` is lower, for example 128. That's this exact limit.)

### 2. epoll wakes Redis

The kernel marks the listening socket as **readable** (a connection is waiting). `epoll_wait()` returns with `fd 100`.

### 3. `accept()`: create a dedicated socket for this client

Redis calls `accept()`. The kernel removes the connection from the top of the accept queue and creates a **brand-new socket** just for this client:

```
fd: 200
  Remote IP & port : 10.0.0.5:54321
  Local IP & port  : 192.168.1.50:6912
  protocol         : TCP
  state            : ESTABLISHED
  input buffer     : (empty)
  output buffer    : (empty)
```

> **Two kinds of sockets:**
> - `fd 100` is the **listening socket**. It only accepts new connections.
> - `fd 200` is a **connected socket**. Actual data for this one client flows here.

Redis runs `accept()` **in a loop** to drain all waiting connections from the queue.

> **Max clients:** by default Redis allows **10,000** client connections. Once the limit is reached, new connections are rejected (with an error) until slots free up. It's configurable: `maxclients 20000`.

### 4. Register the new socket with epoll

`epoll_ctl(ADD, fd:200)`. Now the watch list contains `fd 100` (new connections) and `fd 200` (data from client 1). Then Redis goes back to sleep with `epoll_wait()`.

**This is I/O multiplexing:** one thread, thousands of sockets, and the kernel tells us which ones are ready, so we never block waiting on a slow client.

---

## Step 3: The client prepares the command (RESP)

In our Spring Boot code we write:

```java
redisTemplate.opsForValue().set("name", "Shrayansh");
```

The Redis client library (**Lettuce** or **Jedis**) turns this into the Redis command:

```
SET name Shrayansh
```

…and then **encodes** it using **RESP** before sending it over TCP:

```
*3\r\n$3\r\nSET\r\n$4\r\nname\r\n$9\r\nShrayansh\r\n
```

### What is RESP?

**RESP = REdis Serialization Protocol.** It's the format Redis clients and servers use to talk to each other. Its biggest strength is that it is **extremely easy and cheap to parse**.

The building blocks:

| Symbol | Meaning |
|---|---|
| `*N` | An **array** of N elements follows |
| `$N` | A **bulk string** of N bytes follows |
| `\r\n` | Line terminator (tells the parser where one piece ends and the next begins) |
| `+` | Simple string reply, e.g. `+OK\r\n` |
| `-` | Error reply, e.g. `-ERR unknown command\r\n` |
| `:` | Integer reply, e.g. `:42\r\n` |

Decoding our command line by line:

```
*3\r\n            → an array of 3 elements follows
$3\r\n            → next element is a string of 3 bytes
SET\r\n           → "SET"
$4\r\n            → next element is a string of 4 bytes
name\r\n          → "name"
$9\r\n            → next element is a string of 9 bytes
Shrayansh\r\n     → "Shrayansh"
```

### Why do we even need this encoding?

TCP is a **byte stream**. It does **not** preserve message boundaries. A single command might arrive split across **multiple TCP packets**.

**Without RESP:** the client sends `SET name Shrayansh`, which arrives as two packets: `SET name` and `Shrayansh`.

> Redis receives `SET name` and has no idea: *is this the whole command, or is more coming? One packet, two, more?*

**With RESP:** the same command arrives as `*3\r\n$3\r\nSET\r\n` and then `$4\r\nname\r\n$9\r\nShrayansh\r\n`.

> TCP guarantees **order**. After the first packet Redis already knows:
> - Total **3 elements** are expected.
> - It got the first one (`SET`).
> - **2 are still pending**, so the command is not complete yet. Keep the bytes and wait for the rest.

Because every piece announces its own length up front, Redis never has to guess or scan for delimiters inside the data. That makes parsing fast and safe, even for values that contain spaces, newlines or binary data.

---

## Key takeaways

- "Redis is fast because of RAM" is only part of the answer. **I/O multiplexing + event loop + RESP + RAM + I/O threads + fork()** together make it fast.
- **Single-threaded** = commands are **executed** by one main thread. That's why each command is **atomic**.
- Startup: `socket → bind → listen → epoll_ctl(ADD) → epoll_wait`.
- New client: kernel handshake → **accept queue** (size = `min(tcp-backlog, somaxconn)`) → `accept()` creates a dedicated socket → registered with epoll.
- **RESP** prefixes every piece with its type and length, so Redis can rebuild complete commands from a fragmented TCP stream.

---

[← Previous: What is Redis](01-what-is-redis.md) | [🏠 Index](README.md) | [Next: Architecture Part 2 →](03-architecture-part-2.md)
