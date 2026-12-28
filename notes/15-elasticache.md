# 15 · Amazon ElastiCache (Managed Redis / Valkey on AWS)

[← Previous: Optimistic and Pessimistic Locking](14-optimistic-and-pessimistic-locking.md) | [🏠 Index](README.md) | [Next: Redis as a Cache Part 1 →](16-redis-as-cache-part-1.md)

---

## Table of Contents

- [Why a cache, in one minute](#why-a-cache-in-one-minute)
- [What is ElastiCache?](#what-is-elasticache)
- [The three engines](#the-three-engines)
- [Ways to run it](#ways-to-run-it)
- [1. Node-based, cluster mode enabled](#1-node-based-cluster-mode-enabled)
  - [Shards and hash slots](#shards-and-hash-slots)
  - [Creating the cluster on AWS](#creating-the-cluster-on-aws)
  - [Q1: Are a primary and its replica in the same AZ?](#q1-are-a-primary-and-its-replica-in-the-same-az)
  - [Q2: Which key goes to which shard?](#q2-which-key-goes-to-which-shard)
  - [Q3: Does the client need to know the shards?](#q3-does-the-client-need-to-know-the-shards)
  - [Q4: Multi-key commands across slots (CROSSSLOT)](#q4-multi-key-commands-across-slots-crossslot)
  - [Q5: How are reads and writes split between primary and replicas?](#q5-how-are-reads-and-writes-split-between-primary-and-replicas)
  - [Hands-on: connecting from EC2](#hands-on-connecting-from-ec2)
- [2. Node-based, cluster mode disabled](#2-node-based-cluster-mode-disabled)
- [3. Serverless](#3-serverless)
- [Connecting from Spring Boot](#connecting-from-spring-boot)
- [Which option should I choose?](#which-option-should-i-choose)
- [Key takeaways](#key-takeaways)

> **Prerequisite:** basic AWS networking (VPC, subnets, route tables, security groups) and EC2. The course covers these in its AWS topics.

---

## Why a cache, in one minute

**Problem: the database is slow and shared.** A typical Spring Boot app reads from a database (like RDS) on every request.

- A database read costs **milliseconds** (disk, network, query work).
- Many users ask for **the same data again and again** (a product page, a user profile, a config value).
- The database becomes the **bottleneck**.

**Solution: caching.** A cache is a small, very fast store that keeps **copies** of data we read often. It lives in **memory (RAM)**.

```mermaid
sequenceDiagram
    participant App as Spring Boot App
    participant C as ElastiCache
    participant DB as Database
    App->>C: GET product:42
    C-->>App: MISS (no data)
    App->>DB: SELECT product 42
    DB-->>App: row (in 2 seconds)
    App->>C: SET product:42 (with expiry)
    Note over App,C: the next request for product 42 is a HIT, answered in about 1 ms
```

| Term | Meaning | Result |
|---|---|---|
| **Cache hit** | The data **was** in the cache | Fast answer, database not touched |
| **Cache miss** | The data was **not** in the cache | Read the database, save a copy in the cache, return it |
| **Hit ratio** | hits ÷ (hits + misses) | The one number that says whether your cache is useful. **90%+** is healthy for read-heavy data. |

Caching strategies are covered in depth in [Redis as a Cache Part 1](16-redis-as-cache-part-1.md). This chapter is about **running** Redis as a managed service on AWS.

---

## What is ElastiCache?

**Amazon ElastiCache** is AWS's **managed in-memory cache service**. We don't have to worry about:

- Installation
- Patching and maintenance
- Replication and automatic failover
- Monitoring
- …and more

All we provide is the configuration:

- **Cache node type** (RAM, CPU, network)
- **Cluster settings** (shards, replicas, subnets)
- **Eviction policy** (memory management, see [Memory Management Part 2](12-memory-management-part-2.md))
- Our **business logic** (what to cache, and for how long)

> **Why is an AWS topic in Redis notes?** Because ElastiCache *is* Redis (or its fork Valkey) under the hood. Clustering, hash slots, `MOVED` redirects, replicas and read routing are **Redis concepts**. You'll meet them on any production Redis, on AWS or not.

---

## The three engines

When creating an ElastiCache cache, you choose one of three engines:

| | **Valkey** | **Redis OSS** | **Memcached** |
|---|---|---|---|
| What it is | Open-source fork of Redis, backed by the **Linux Foundation** | The original open-source Redis (up to 7.x on ElastiCache) | A simple key-value cache |
| Data structures | ✅ All Redis types | ✅ All Redis types | ❌ Plain strings only |
| Replication / persistence | ✅ | ✅ | ❌ |
| Client code | Same Redis clients, same commands (`GET`, `SET`, `HSET`…), same `RedisTemplate` / `StringRedisTemplate` | Same | Different client |

- **Valkey and Redis OSS are interchangeable** for our code: same client dependency, same commands, same Spring classes.
- **Memcached** has very limited capability, so it's not the right pick for most use cases.

**Course pick: Valkey.** AWS recommends it, and it's **cheaper** than Redis OSS on ElastiCache. At the time of writing the console advertised savings of up to 33% (serverless) and 20% (node-based).

---

## Ways to run it

```mermaid
flowchart TD
    E[ElastiCache] --> N["Node-based<br/>(our own cluster of cache nodes)"]
    E --> S["Serverless<br/>(AWS manages everything)"]
    N --> CE["Cluster mode: Enabled<br/>many shards"]
    N --> CD["Cluster mode: Disabled<br/>1 shard"]
```

| | **Node-based** | **Serverless** |
|---|---|---|
| Who manages the nodes | **We** define the cluster settings | **AWS** manages everything |
| Scaling | Manual: we resize it | Automatic, up and down |
| Billing | Per node, per hour (running or idle) | Data stored + requests processed |

---

## 1. Node-based, cluster mode enabled

### Shards and hash slots

With **cluster mode enabled**, data is split across **multiple shards**:

- **One shard holds part of the data.**
- Each shard has **1 primary** and **up to 5 replicas**.
- Redis Cluster divides the key space into **16,384 hash slots**. Each shard owns a **range of slots**.

Example: **2 shards with 1 replica each**:

| Shard | Nodes | Slot range |
|---|---|---|
| Shard-1 | 1 primary + 1 replica | 0 – 8191 |
| Shard-2 | 1 primary + 1 replica | 8192 – 16383 |

Here's how that looks in a VPC with two Availability Zones. The cache nodes live in the **private subnets**, and each shard's primary and replica sit in **different AZs**:

![Cluster mode enabled: 2 shards spread across two AZs](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/15-cluster-enabled-network.png)

```mermaid
flowchart LR
    subgraph AZa["AZ-1a · private subnet 192.168.1.0/25"]
      S1P["Shard1 Primary"]
      S2R["Shard2 Replica"]
    end
    subgraph AZb["AZ-1b · private subnet 192.168.1.128/25"]
      S1R["Shard1 Replica"]
      S2P["Shard2 Primary"]
    end
    S1P -. replicates .-> S1R
    S2P -. replicates .-> S2R
```

### Creating the cluster on AWS

**Step 1: Create a subnet group.** A subnet group tells ElastiCache **which subnets** it may place cache nodes in.

> ElastiCache → Subnet groups → Create → give it a name → select the VPC → select the subnets.

Choose **only the private subnets**: nothing outside the VPC should talk to the cache directly.

**Step 2: Create the cache.**

> ElastiCache → Valkey caches → Create → *Node-based cluster* → *Cluster cache* (configure everything yourself) → Cluster mode **Enabled**

The important settings:

![ElastiCache cluster settings: node type, shards, replicas, subnets](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/15-create-cluster-settings.png)

| Setting | What it means |
|---|---|
| **Multi-AZ** | Keep replicas in other AZs and fail over automatically if a primary dies |
| **Node type** (e.g. `cache.r6g.large`) | RAM, CPU and network of **each** cache node |
| **Number of shards** | How many slices the data is split into (1–500) |
| **Replicas per shard** | 0–5 read copies of each shard |
| **Subnet group** | Which subnets the nodes are created in (from step 1) |

When the cluster is ready, note its **Configuration endpoint**: a single DNS name like `clustercfg.<cluster-name>.<id>.<region>.cache.amazonaws.com:6379`. Clients use it to **discover** the whole cluster.

> 💰 Cache nodes are billed per hour while they exist. Delete demo clusters when you're done.

Some questions naturally come up at this point:

1. Are a shard's primary and replica in the same AZ?
2. How is it decided which **key** goes to which **shard**?
3. Does the client need to know the shard details to talk to the right shard?
4. What happens when one command touches keys in **different** shards or slots?
5. With primaries and replicas, how are **reads and writes** handled?

### Q1: Are a primary and its replica in the same AZ?

Generally **no**. AWS keeps a primary and its replicas in **different AZs**, so if a primary fails (say a whole AZ goes down), a replica in another AZ is promoted to primary.

### Q2: Which key goes to which shard?

```text
Hash slot = CRC16(key) mod 16384
```

- **CRC16** is a checksum algorithm. It takes the key and produces a **16-bit number** (0–65535).
- `mod 16384` folds that into one of the **16,384 slots**.
- The slot tells us the shard.

Example:

```text
SET user:1 "shrayansh"

Hash slot = CRC16("user:1") mod 16384
          = 27162 mod 16384
          = 10778          → in range 8192–16383 → Shard-2
```

> ⚠️ **Correction:** the course PDF computes `CRC16("user:1")` as 22162 (slot 5778, Shard-1). The real value is **27162**, so the slot is **10778** and the key lives on **Shard-2**. That's consistent with the `MOVED 10778` error the PDF shows later. You can check any key yourself with `CLUSTER KEYSLOT user:1`.

### Q3: Does the client need to know the shards?

There are two kinds of client.

#### Cluster-aware client (e.g. Lettuce, JedisCluster)

**Step 1: discover the topology.** At startup the client connects to the **configuration endpoint** and runs **`CLUSTER SLOTS`** (or `CLUSTER SHARDS`). It keeps a local map:

```text
Shard-1: slots 0-8191      primary: <dns>   replica: <dns>
Shard-2: slots 8192-16383  primary: <dns>   replica: <dns>
```

```mermaid
flowchart TD
    C["Cluster-aware client"] -- "CLUSTER SLOTS" --> CE["Configuration endpoint"]
    CE -- "topology response" --> C
    CE --- S1["Shard-1 · slots 0-8191<br/>primary node + replica node"]
    CE --- S2["Shard-2 · slots 8192-16383<br/>primary node + replica node"]
```

**Step 2: execute commands.** For each command the client computes the slot **itself** and sends the command **straight to the owning node**. There's no extra hop.

```mermaid
sequenceDiagram
    participant App as Spring Boot app
    participant L as Cluster-aware client (Lettuce)
    participant S2 as Shard-2 primary
    App->>L: SET user:1 shrayansh
    Note over L: slot = CRC16("user:1") mod 16384 = 10778<br/>slot map says 8192-16383 is Shard-2<br/>look up Shard-2 primary DNS
    L->>S2: SET user:1 shrayansh
    S2-->>L: OK (key stored)
    L-->>App: OK
```

**Step 3: the topology changes.** Slots can move (resharding, failover). If the client sends a command to the old owner, Redis answers with a **`MOVED`** redirect, and the client fixes itself automatically:

```mermaid
sequenceDiagram
    participant L as Cluster-aware client
    participant Old as Old owner of slot 10778
    participant New as New owner of slot 10778
    L->>Old: SET user:1 shrayansh
    Old-->>L: MOVED 10778 new-owner-dns:6379
    Note over L: update slot map<br/>(calls CLUSTER SLOTS again)
    L->>New: SET user:1 shrayansh (automatic retry)
    New-->>L: OK
```

> 💡 While a slot is *being* migrated you may also see **`ASK`** (a one-off redirect for that single command). Cluster-aware clients handle both.

#### Non-cluster-aware client (e.g. plain `redis-cli` without `-c`)

1. It connects to **any** node, regardless of which slots that node owns. Say it lands on Shard-1 and runs `SET user:1 "Shrayansh"`.
2. Redis computes the slot (**10778**). Shard-1 owns 0–8191, so it doesn't own this slot and replies:

   ```text
   (error) MOVED 10778 shard2-primary:6379
   ```

3. **We** must connect to the correct node and retry manually.

### Q4: Multi-key commands across slots (CROSSSLOT)

```text
MGET key1 key2
```

If the keys hash to **different slots**, Redis refuses, **even if both slots happen to live on the same shard**:

```text
(error) CROSSSLOT Keys in request don't hash to the same slot
```

**Why?** Redis Cluster doesn't support native multi-key commands across hash slots. Slots can move between shards at any time, so Redis only guarantees multi-key operations **within one slot**. (The same rule applies to `MULTI`/`EXEC` transactions and Lua scripts.)

Two solutions:

**1. Client-side scatter-gather.** Some cluster-aware clients support cross-slot operations in their cluster API (Lettuce does this for `MGET`, `DEL` and similar). Internally they:

- split the request by hash slot,
- send the pieces to the right nodes **in parallel**,
- collect and combine the responses.

**2. Hash tags.** Force related keys into the **same slot** by wrapping part of the key in `{}`:

```text
SET {user:101}:name "Rahul"
SET {user:101}:age  "30"
MGET {user:101}:name {user:101}:age      ✅ works natively
```

When a key contains a valid hash tag, Redis hashes **only the content inside the first `{...}`**. Both keys hash `user:101`, land in the same slot, and `MGET` works.

> ⚠️ Don't overdo hash tags: if millions of keys share one tag, they all pile onto **one shard** (a "hot shard").

### Q5: How are reads and writes split between primary and replicas?

**By default:**

- All **writes and reads go to the primary**.
- Replicas stay in sync with the primary **asynchronously**, and mainly serve as **failover** candidates.

**But** if **eventual consistency** is acceptable (replication takes a little time, so a replica may briefly return old data), we can **read from replicas** and spread the load. With Lettuce, we set the **`ReadFrom`** option when building the connection:

| `ReadFrom` option | Behaviour |
|---|---|
| `MASTER` / `UPSTREAM` | Read only from the primary (default) |
| `MASTER_PREFERRED` | Prefer the primary; use a replica if the primary is unavailable |
| `REPLICA` | Read only from replicas |
| `REPLICA_PREFERRED` | Prefer replicas; use the primary if no replica is available |
| `LOWEST_LATENCY` | Read from the node with the lowest measured latency |
| `ANY` | Read from any primary or replica |

(See [Connecting from Spring Boot](#connecting-from-spring-boot) for the code.)

### Hands-on: connecting from EC2

The cache lives in private subnets, so we test it from an **EC2 instance in a public subnet** of the same VPC, protected by **security groups**:

![Network with EC2 and security groups](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/15-network-with-ec2.png)

| Security group | Inbound rules |
|---|---|
| **EC2 SG** | SSH `22` (to log in and install the JDK and Redis client; ideally from your own IP only)<br/>TCP `8080` (to call our Spring Boot API from Postman) |
| **Cache SG** | TCP `6379` **from the EC2 security group only** |

Attach the cache SG to the cluster: *ElastiCache → select the cluster → Security groups → Modify → select the SG → Save.*

**1. Log into the EC2 machine and install the tools:**

```bash
ssh -i ~/.ssh/my-ec2-keypair.pem ec2-user@<ec2-public-ip>

sudo dnf install -y java-21-amazon-corretto-headless   # Java, to run our Spring Boot jar
sudo dnf install -y redis6                              # gives us redis6-cli for the demo
```

**2. Connect through the configuration endpoint in cluster mode (`-c`):**

```bash
redis6-cli -h clustercfg.<cluster-name>.<id>.<region>.cache.amazonaws.com --tls -c
```

- `--tls`: ElastiCache encrypts traffic in transit (enabled by default on new caches).
- `-c`: **cluster mode**. On a `MOVED` reply, `redis-cli` automatically follows the redirect to the right node.

The configuration endpoint connects us to **some** node in the cluster. Ask it for the topology:

```text
CLUSTER SLOTS
```

![CLUSTER SLOTS output: 2 shards, each with a primary and a replica](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/15-cluster-slots-output.png)

The output lists **two slot ranges** (0–8191 and 8192–16383), and for each one the **primary** (`…-0001-001`, `…-0002-001`) and **replica** (`…-0001-002`, `…-0002-002`) with their IPs and AZs. Notice each primary and its replica sit in **different AZs** (Q1).

```text
SET user:1 shrayansh   → OK
GET user:1             → "shrayansh"
```

Both work, because `-c` follows redirects for us.

**3. Now connect again *without* `-c`:**

```bash
redis6-cli -h clustercfg.<cluster-name>.<id>.<region>.cache.amazonaws.com --tls
```

![MOVED error without -c, then connecting to the right node directly](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/15-moved-error.png)

`GET user:1` now returns `(error) MOVED 10778 <shard-2-primary-dns>:6379`. The client doesn't follow it, so **we** disconnect and connect to that node ourselves, and then `GET user:1` works. This is exactly the non-cluster-aware flow from Q3.

---

## 2. Node-based, cluster mode disabled

With cluster mode **disabled** there is **only one shard**: **1 primary + up to 5 replicas**. Every node holds **all** the data. In the console you can't choose a number of shards, only the number of replicas.

Example: one primary in AZ-a and one replica in AZ-b:

| Item | Where | Note |
|---|---|---|
| **Primary** | 192.168.1.0/25, cache subnet in AZ-a | Accepts **writes** |
| **Replica 1** | 192.168.1.128/25, cache subnet in AZ-b | Read only |
| **Primary endpoint** | Points to the primary | Always the **current** primary |
| **Reader endpoint** | Points to the replicas | **Round-robin DNS**, one replica per lookup |
| **Replication** | Primary → replicas, across AZs | **Asynchronous** |

```mermaid
flowchart TD
    C[Client] --> PE[Primary endpoint]
    C --> RE[Reader endpoint]
    PE --> P[Primary node]
    RE --> R1[Replica 1]
    RE --> R2[Replica 2]
    RE --> R3[Replica 3]
    RE --> R4[Replica 4]
```

- **Primary endpoint:** always points to the current primary. If the primary changes after a failover, AWS **updates the DNS** to the new primary. No client configuration change is needed.
- **Reader endpoint:** resolves to one of the available replicas using round-robin DNS, which spreads reads across them.

There are no slots and no `MOVED` redirects here, so a **non-cluster** client configuration works. The trade-off: you can only scale **up** (bigger nodes) and add read replicas. Write capacity and memory are limited to **one** primary node.

---

## 3. Serverless

**AWS manages the cluster for us.** We don't pick node types, shards or replicas. Capacity scales automatically.

> ElastiCache → Valkey caches → Create → **Serverless** → give it a name → under **Default settings** choose **Customize** to pick our VPC and subnets.

After creation, there's a **single endpoint**:

```bash
redis6-cli -h <cache-name>-<id>.serverless.<region>.cache.amazonaws.com --tls -c -p 6379
```

```mermaid
flowchart TD
    C[Redis client] --> E[Serverless endpoint]
    E --> W["Port 6379<br/>read + write"]
    E --> R["Port 6380<br/>read-optimized"]
    W --> PN[Primary nodes]
    R --> PR["Prefers replicas<br/>(eventually consistent reads)"]
```

| Port | Use |
|---|---|
| **6379** | Reads **and** writes, served by the primaries |
| **6380** | **Read-optimized**: reads are served from replicas where possible (eventually consistent) |

- Serverless caches always use **TLS**, and they behave like a **cluster** from the client's point of view (hence `-c`).
- The cache's security group needs **both** inbound rules: allow `6379` **and** `6380` from the EC2 security group.

---

## Connecting from Spring Boot

Spring Data Redis + Lettuce handles all of this for us. A minimal `application.yml` for a **cluster-mode-enabled** cache:

```yaml
spring:
  data:
    redis:
      ssl:
        enabled: true                 # ElastiCache in-transit encryption
      cluster:
        nodes: clustercfg.<cluster-name>.<id>.<region>.cache.amazonaws.com:6379
      lettuce:
        cluster:
          refresh:
            adaptive: true            # refresh the slot map on MOVED/ASK and reconnects
            period: 30s               # ...and periodically
```

With `cluster.nodes` set, Spring Boot creates a **cluster-aware** Lettuce connection: it runs `CLUSTER SLOTS`, routes each command to the right shard and follows redirects.

To **read from replicas** (Q5), customize the Lettuce client:

```java
@Bean
public LettuceClientConfigurationBuilderCustomizer readFromReplicas() {
    return builder -> builder.readFrom(ReadFrom.REPLICA_PREFERRED);
}
```

| Deployment | Spring Boot connection |
|---|---|
| Cluster mode **enabled** | `spring.data.redis.cluster.nodes` = configuration endpoint |
| Cluster mode **disabled** | `spring.data.redis.host` = primary endpoint (or use the reader endpoint for a read-only connection) |
| **Serverless** | `spring.data.redis.cluster.nodes` = serverless endpoint, with SSL enabled |

---

## Which option should I choose?

| Situation | Good choice |
|---|---|
| Unpredictable or spiky traffic, small team, want zero capacity planning | **Serverless** |
| Data and write traffic fit on one node; want simple, cheap read scaling | **Node-based, cluster mode disabled** |
| Data or write traffic too big for one node | **Node-based, cluster mode enabled** (scale out with more shards) |
| Steady, high traffic where cost per hour matters | Node-based (pay for nodes, not per request) |

---

## Key takeaways

- **ElastiCache** is AWS's managed Redis-compatible cache: AWS handles installation, patching, replication, failover and monitoring.
- Pick the **Valkey** engine: same commands and same Spring code as Redis, and cheaper on AWS. Memcached is too limited for most uses.
- **Cluster mode enabled** splits the key space into **16,384 hash slots** across shards: `slot = CRC16(key) mod 16384`. Each shard = 1 primary + up to 5 replicas, spread across AZs.
- **Cluster-aware clients** (Lettuce, JedisCluster) cache the slot map from `CLUSTER SLOTS`, send each command straight to the right node, and follow **`MOVED`** redirects automatically. `redis-cli` needs `-c` to do the same.
- Multi-key commands across slots fail with **`CROSSSLOT`**. Use client-side scatter-gather or **hash tags** (`{user:101}:name`).
- By default everything goes to the **primary**. `ReadFrom` lets you read from **replicas** if eventual consistency is acceptable.
- **Cluster mode disabled** = one shard, with a **primary endpoint** (writes) and a **reader endpoint** (round-robin replicas).
- **Serverless** = one endpoint, automatic scaling, port **6379** for read/write and **6380** for read-optimized.
- Keep caches in **private subnets** and allow port 6379 only from your application's security group.

---

[← Previous: Optimistic and Pessimistic Locking](14-optimistic-and-pessimistic-locking.md) | [🏠 Index](README.md) | [Next: Redis as a Cache Part 1 →](16-redis-as-cache-part-1.md)
