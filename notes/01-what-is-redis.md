# 01 · What is Redis and Why Does It Exist?

[🏠 Index](README.md) | [Next: Redis Architecture Part 1 →](02-architecture-part-1.md)

---

## Table of Contents

- [The problem Redis solves](#the-problem-redis-solves)
- [So what exactly is Redis?](#so-what-exactly-is-redis)
  - [In-memory](#1-in-memory)
  - [Key-value](#2-key-value)
  - [Data structure store](#3-data-structure-store)
  - [Server](#4-server)
- [Where Redis is used](#where-redis-is-used)
  - [As a cache](#use-case-1-as-a-cache)
  - [As a primary database](#use-case-2-as-a-primary-database)
  - [As a message broker](#use-case-3-as-a-message-broker-pubsub)
  - [As a distributed coordination tool](#use-case-4-as-a-distributed-coordination-tool)
- [Key takeaways](#key-takeaways)

---

## The problem Redis solves

Let's start with a very ordinary Spring Boot endpoint that returns a product by its id:

```java
@GetMapping("/products/{id}")
public ProductDto getProduct(@PathVariable Long id) {
    return productRepository.findById(id)
        .map(ProductMapper::toDto)
        .orElseThrow(() -> new ProductNotFoundException(id));
}
```

Nothing is wrong with this code. When traffic is low, it works perfectly.

Now imagine a **sale goes live**. One product (`id = 101`) suddenly receives **50,000 requests in 2 minutes**. Every one of those requests fires exactly the same query:

```sql
SELECT * FROM products WHERE id = 101;
```

### Problem 1: The database repeats the same work every time

For each request, PostgreSQL has to walk the B-Tree index, find the table page, check whether that page is already in its buffer (RAM), and if not, read it from disk.

![Database page lookup flow](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/01-db-page-lookup.png)

> PostgreSQL stores table data in fixed-size **pages**. Frequently used pages are kept in a RAM buffer, but the database still has to do the index lookup, buffer check and query execution for *every single request*.

### Problem 2: The connection pool becomes a bottleneck

A typical connection pool (for example **HikariCP**) holds only **10–20 connections** per service instance. If 50,000 requests are fighting for 10–20 connections, most of them simply wait in a queue. Those that wait too long time out and fail.

![HikariCP connection pool queueing](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/01-connection-pool-queue.png)

```mermaid
flowchart LR
    A[Request for id=101] --> B{Free HikariCP<br/>connection?}
    B -- Yes --> C[Run query]
    B -- No --> D[Wait in queue]
    D -- connection freed --> C
    D -- timeout exceeded --> E[Request fails]
    C --> F[Return connection to pool]
```

### Problem 3: We are paying to repeat ourselves

- The data for product `101` **has not changed** in the last 5 minutes, yet we ask the database to build the same answer 50,000 times.
- We *could* scale the database vertically (bigger machine, more money), but the real problem is not **capacity**, it is **repetition**.

**This is exactly the kind of problem Redis solves.** Keep the answer somewhere very fast, and stop asking the database the same question again and again.

---

## So what exactly is Redis?

**REDIS** = **RE**mote **DI**ctionary **S**erver

In one line:

> Redis is an **in-memory**, **key-value**, **data structure store** that we access as a **server**.

Let's break that sentence into its four parts.

### 1. In-memory

Redis keeps its data in **RAM**, not on a hard disk or SSD. Reading from RAM takes nanoseconds to microseconds, while a disk read takes far longer. This is one of the reasons Redis is so fast.

> **Note:** Redis can *also* save data to disk (persistence) so that we don't lose everything on a restart. We'll see how in the architecture notes (RDB and AOF).

### 2. Key-value

Every piece of data is stored against a **unique key**, and we fetch it back using that same key. There are no tables, rows or columns.

```bash
SET user:42:name "Rahul"
GET user:42:name
# → "Rahul"
```

**Why it matters:** there's no query planner, no scanning through rows and no searching. If we know the key, Redis goes straight to the value. That's why Redis operations are both **fast** and **predictable**.

> 💡 The `user:42:name` style (parts separated by `:`) is just a naming convention, not a Redis feature. It keeps keys readable and grouped.

### 3. Data structure store

This is what makes Redis different from a plain key-value cache such as **Memcached**.

A Redis *value* is not limited to plain text. It can be a real data structure:

- **String**
- **List**
- **Hash**
- **Set**
- **Sorted Set**
- … and more (Bitmap, HyperLogLog, Geo, Stream)

And, most importantly:

> **Redis lets us operate on these structures directly, without pulling the whole value out first.** This is one of the biggest advantages of Redis.

#### Traditional storage: Pull → Modify → Push

Say we want to change only the `age` of a user.

**MySQL flow**
1. Fetch the complete row: `SELECT * FROM user WHERE id = 101`
2. Map it to an object and change the one field (`age`)
3. Write the modified row back

**Memcached flow**
1. Read the value by key. It's stored as a plain blob (a sequence of bytes).
2. Deserialize it and change the one field (`age`)
3. Serialize it again and overwrite the whole value

#### Redis flow: update in place

Redis *understands the structure* of the value, so we can touch just the field we care about.

```
user:101  ──►  { name → "Shray", city → "Pune" }      (a HASH)
```

```bash
HGET user:101 city                 # read only one field  → "Pune"
HSET user:101 city "Bangalore"     # update only one field
```

Only the `city` field changes. Nothing else is read, deserialized or rewritten. The same idea applies to Lists, Sets, Sorted Sets and so on (push to a list, add to a set, increment a score...).

### 4. Server

Redis is **not a library** we import into our code. It runs as a **separate server process**, and our application talks to it over the network (**TCP**), just like it talks to a database.

**Why it matters:** because Redis is a separate server, **every instance of our application can talk to the same Redis server**, so they all see the same data. This shared view is what makes the use cases below possible.

---

## Where Redis is used

### Use-case 1: As a cache

The most common pattern is **cache-aside** (also called *lazy loading*):

![Cache-aside pattern](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/01-cache-aside.png)

```mermaid
sequenceDiagram
    participant App as Application
    participant R as Redis
    participant DB as PostgreSQL
    App->>R: GET product:101
    alt Cache hit
        R-->>App: data found
    else Cache miss
        R-->>App: (nil)
        App->>DB: SELECT * FROM products WHERE id=101
        DB-->>App: row
        App->>R: SET product:101 data EX 600 (TTL 10 min)
    end
    App-->>App: return data to user
```

1. The application first asks Redis.
2. **Hit:** return the data straight away. The database is never touched.
3. **Miss:** read from the database, store the result in Redis with a **TTL** (time-to-live), then return it.

#### How much does this actually help?

Assume:
- 50,000 requests/minute for `product:101`
- A database query takes about **15 ms**
- A Redis lookup takes about **0.5 ms**

| | Database time per minute |
|---|---|
| **Without cache** | 50,000 × 15 ms = **750 seconds** (just for one product!) |
| **With cache** (say only ~500 requests/minute miss and reach the DB) | 500 × 15 ms = **7.5 seconds** |

That's roughly a **100× drop in database load**, just by not repeating the same work.

#### ⚠️ Watch out: Cache Stampede

When a popular cached key **expires**, thousands of requests can arrive at almost the same moment, all **miss** the cache together, and all hit the database at once. This is called a **cache stampede** (or *thundering herd*).

Common fixes (covered in later topics):
- Let only **one** request rebuild the cache (using a lock) while others wait or serve stale data.
- Add a small **random jitter** to TTLs so many keys don't expire at the same instant.
- **Refresh hot keys early**, before they expire.

### Use-case 2: As a primary database

Here Redis is not sitting *in front of* another database. For **particular** (not all) pieces of data, Redis is the **only place the data lives**.

**Example 1: user sessions**
- Temporary (expires after some time)
- Even if lost, the user just logs in again (not critical)
- No complex queries needed. Lookup is always by session id.

**Example 2: real-time gaming (leaderboards, player state)**
- Extremely high read/write frequency
- Very low latency requirement
- Key-based access
- Frequent atomic updates (for example incrementing a score)

If losing this data is **not** acceptable, we must configure durability and availability:
- **Persistence** (RDB snapshots / AOF log), so data survives a **restart**
- **Replication**, so data survives a **node failure**

### Use-case 3: As a message broker (Pub/Sub)

Redis has a built-in **Publish/Subscribe** feature. Services subscribe to a *channel*; when someone publishes to that channel, every subscriber receives the message instantly.

![Redis Pub/Sub flow](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/01-pubsub.png)

```mermaid
sequenceDiagram
    participant O as Order Service
    participant R as Redis
    participant N as Notification Service
    participant I as Inventory Service
    N->>R: SUBSCRIBE order-created
    I->>R: SUBSCRIBE order-created
    O->>R: PUBLISH order-created {id:501}
    R-->>N: order-created {id:501}
    R-->>I: order-created {id:501}
```

- **Without Pub/Sub**, the Notification Service would have to keep polling ("any new orders yet?") every few seconds, which wastes resources.
- **With Pub/Sub**, the moment an order is created, every subscriber hears about it.

> ⚠️ **Redis Pub/Sub is "fire and forget".** If the Inventory Service is down at the exact moment a message is published, **that message is lost forever**. There's no queue holding it and no way to replay it.
>
> This is very different from tools like **Kafka**, which store messages durably until they are processed. (If you need durable messaging inside Redis, look at **Redis Streams**.)

### Use-case 4: As a distributed coordination tool

Because every app instance shares the same Redis, Redis can coordinate work *across* instances.

#### a) Distributed locking

Make sure **only one instance** of our app runs a scheduled job, even when several copies of the app are running.

![Distributed lock flow](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/01-distributed-lock.png)

```mermaid
sequenceDiagram
    participant I1 as Instance 1
    participant I2 as Instance 2
    participant R as Redis
    I1->>R: SET lock instance-1 NX EX 30
    R-->>I1: OK (lock acquired)
    I2->>R: SET lock instance-2 NX EX 30
    R-->>I2: nil (lock already taken)
    I1->>R: release lock when done
```

- `NX` means "set only if the key does **not** exist", so only the first instance wins.
- `EX 30` gives the lock an expiry, so a crashed instance can't hold it forever.
- When releasing, an instance should delete the lock **only if it still owns it** (compare the stored value with its own id, usually in a small Lua script), so it never deletes someone else's lock.

#### b) Rate limiting

Limit how many requests **one user** can make **across all our app instances combined**.

![Rate limiting with and without Redis](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/01-rate-limiting.png)

- **Without Redis:** each instance keeps its own counter. With 2 instances and a limit of 100, the user effectively gets **200** requests.
- **With Redis:** all instances share **one central counter** in Redis and update it **atomically** (for example with `INCR`), so the limit really is 100.

---

## Key takeaways

- Redis exists to stop us from **repeating expensive work**, mainly repeated database reads.
- It is an **in-memory, key-value, data-structure store accessed as a server**.
- Unlike Memcached, Redis understands its values (Hash, List, Set...) and can **modify them in place**.
- Because it is a **shared server**, it works as a cache, a primary store for specific data, a Pub/Sub broker, and a coordination tool (locks, rate limits).
- Watch out for **cache stampedes**, and remember **Pub/Sub does not store messages**.

---

[🏠 Index](README.md) | [Next: Redis Architecture Part 1 →](02-architecture-part-1.md)
