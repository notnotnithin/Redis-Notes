# 04 · Installing and Running Redis

[← Previous: Architecture Part 2](03-architecture-part-2.md) | [🏠 Index](README.md) | [Next: RedisTemplate →](05-redistemplate.md)

---

## Table of Contents

- [What we want to set up](#what-we-want-to-set-up)
- [Ways to run the Redis server](#ways-to-run-the-redis-server)
- [Option A: Install Redis on macOS (Homebrew)](#option-a-install-redis-on-macos-homebrew)
- [Connect with redis-cli](#connect-with-redis-cli)
- [Check and customise configuration](#check-and-customise-configuration)
- [Option B: Run Redis with Docker (recommended)](#option-b-run-redis-with-docker-recommended)
- [Connect from Spring Boot](#connect-from-spring-boot)
- [Cheat sheet](#cheat-sheet)

---

## What we want to set up

![Setup overview](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-setup-overview.png)

```mermaid
flowchart LR
    CLI["redis-cli (client)"] -- port 6379 --> S[(redis-server)]
    APP["Spring Boot app (client)"] -- port 6379 --> S
```

- **Redis is a separate server.** It runs as its own process.
- **`redis-cli`** is just a ready-made command-line client. Our **Spring Boot app** will be another client.
- Redis listens on port **6379** by default.

---

## Ways to run the Redis server

![Install options](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-install-options.png)

| Option | Linux | macOS | Windows |
|---|:---:|:---:|:---:|
| Install the package directly on the machine | ✅ | ✅ | ❌ (no native support) |
| Run it in **Docker** | ✅ | ✅ | ✅ |

**Why no native Windows?** In the [architecture notes](02-architecture-part-1.md) we saw that Redis relies on OS features like **epoll** (Linux) / **kqueue** (macOS) for I/O multiplexing. Native Windows has only limited support, so on Windows we use **Docker** (or WSL2).

In these notes we'll do both: a **native macOS install** (very similar on Linux) and **Docker**. From here on, all later topics use **Docker**, so everyone has the same setup.

---

## Option A: Install Redis on macOS (Homebrew)

### Step 1: Check that Homebrew is installed

```bash
brew --version
```

![brew --version](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-brew-version.png)

### Step 2: Install Redis

```bash
brew install redis
```

Homebrew downloads Redis and installs **both** `redis-server` and `redis-cli`.

> **Linux (Ubuntu/Debian):** `sudo apt-get install redis` does the same job.

### Step 3: Validate

```bash
redis-server --version
redis-cli --version
```

![Redis versions](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-redis-versions.png)

### Step 4: Start the Redis server

There are two ways:

| | **Way 1: background service** | **Way 2: foreground** |
|---|---|---|
| Command | `brew services start redis`<br/>`brew services stop redis` | `redis-server` |
| Behaviour | Keeps running after you close the terminal | Shows live logs; **Ctrl-C** stops it |
| Use when | Building apps | Learning or debugging |

Running in the foreground shows the familiar Redis banner, including the **version**, **mode** (standalone), **port** and **PID**:

![redis-server startup banner](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-redis-server-banner.png)

> Notice the warning *"The TCP backlog setting of 511 cannot be enforced because kern.ipc.somaxconn is set to the lower value of 128."* That's the accept-queue limit we discussed in [Architecture Part 1](02-architecture-part-1.md#step-2-a-client-connects): effective size = `min(tcp-backlog, somaxconn)`.

---

## Connect with redis-cli

```bash
redis-cli
```

```text
127.0.0.1:6379> PING
PONG
127.0.0.1:6379> SET greeting "hello redis"
OK
127.0.0.1:6379> GET greeting
"hello redis"
127.0.0.1:6379> exit
```

- `PING` is a **health check**. If Redis is alive, it replies `PONG`.
- `SET` / `GET` just store a value under the key `greeting` and read it back.

![redis-cli PING/SET/GET](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-redis-cli-ping.png)

---

## Check and customise configuration

### See the current configuration

```bash
redis-cli CONFIG GET '*'           # every setting
redis-cli CONFIG GET port          # one setting
redis-cli CONFIG GET maxmemory
```

### Use your own config file

The defaults are fine for learning, but in real life we want control. We write our own config file and tell `redis-server` to use it when it starts.

```bash
mkdir -p ~/redis-lab/data
cd ~/redis-lab
# create ~/redis-lab/my-redis.conf
```

**`~/redis-lab/my-redis.conf`**

```conf
port 6380
bind 127.0.0.1
dir /Users/<your-username>/redis-lab/data
loglevel notice
maxmemory 256mb
```

| Line | Meaning |
|---|---|
| `port 6380` | Listen on port 6380 instead of 6379 |
| `bind 127.0.0.1` | Accept connections only from this machine |
| `dir ...` | Folder where Redis saves its data files (RDB/AOF) |
| `loglevel notice` | How much detail the log shows |
| `maxmemory 256mb` | Redis may use at most 256 MB of RAM for data |

Start the server with this file:

```bash
redis-server ~/redis-lab/my-redis.conf
```

![redis-server with custom config](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-server-with-config.png)

> ⚠️ Notice the first attempt in the screenshot failed with **`FATAL CONFIG FILE ERROR ... No such file or directory`**: the `dir` folder must **exist** before Redis starts. Create it with `mkdir -p` first.

Connect to the new port:

```bash
redis-cli -h 127.0.0.1 -p 6380 PING
```

![PING on port 6380](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-ping-6380.png)

---

## Option B: Run Redis with Docker (recommended)

> Docker is a big topic of its own. For now, we only need two terms.

| Term | Meaning |
|---|---|
| **Image** | A ready-made package (Redis + everything it needs to run). |
| **Container** | A **running copy** of an image. We can start, stop and delete containers freely. |

- **Without Docker:** install Redis on our machine, configure it, start the server.
- **With Docker:** download the Redis **image** and start a **container** from it.

### Step 1: Install Docker

Install **Docker Desktop** from Docker's official site. Redis's own docs link to the guide for each OS:
<https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/docker/>

```bash
docker --version
```

![docker --version](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-docker-version.png)

### Step 2: Run Redis

```bash
docker run -d --name redis -p 6379:6379 redis
```

| Part | Meaning |
|---|---|
| `docker run` | Create and start a new container |
| `-d` | Run in the background (detached) |
| `--name redis` | Name the container `redis` so we can refer to it later |
| `-p 6379:6379` | Port mapping: **host port : container port** |
| `redis` | The image to use. Docker downloads it the first time. |

![Port mapping](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-port-mapping.png)

```mermaid
flowchart LR
    A["redis-cli on our Mac<br/>connects to 6379"] --> B["Mac port 6379"]
    B -- "-p 6379:6379" --> C["Container port 6379<br/>redis-server running inside"]
```

![docker run output](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-docker-run.png)

### Step 3: Connect to the server

**Way 1: use `redis-cli` installed on your machine**

```bash
redis-cli -h 127.0.0.1 -p 6379
```

**Way 2: run `redis-cli` *inside* the container** (no local install needed)

```bash
docker exec -it redis redis-cli
```

| Part | Meaning |
|---|---|
| `docker exec` | Run a command inside an existing, running container |
| `-it` | Interactive terminal, so we can type commands |
| `redis` | Name of the running container |
| `redis-cli` | The command to run inside that container |

![docker exec redis-cli](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-docker-exec.png)

Useful container commands:

```bash
docker ps                # list running containers
docker stop redis        # stop
docker start redis       # start again (data inside the container is kept)
docker rm -f redis       # delete the container
```

---

## Connect from Spring Boot

### Step 1: Add the dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

This also brings in **Lettuce**, the Redis client library Spring uses by default.

### Step 2: Tell the app where Redis is

**`application.properties`**

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

### Step 3: Write a quick test endpoint

That's all the setup we need. Spring Boot creates the connection for us automatically.

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redis;

    @GetMapping("/redis/test")
    public String test() {
        redis.opsForValue().set("greeting", "hello from springboot");
        return redis.opsForValue().get("greeting");
    }
}
```

### Step 4: Call the API

```bash
curl http://localhost:8080/redis/test
# hello from springboot
```

![Calling the API from Postman](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-postman.png)

### Step 5: Double-check from redis-cli

```bash
docker exec -it redis redis-cli GET greeting
# "hello from springboot"
```

![GET greeting from redis-cli](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/04-get-greeting.png)

The value written by Spring Boot is visible from `redis-cli`, which proves both clients are talking to the **same Redis server**.

---

## Cheat sheet

| Task | Command |
|---|---|
| Install (macOS) | `brew install redis` |
| Start as service / stop | `brew services start redis` / `brew services stop redis` |
| Start in foreground | `redis-server` |
| Start with config | `redis-server ~/redis-lab/my-redis.conf` |
| Run in Docker | `docker run -d --name redis -p 6379:6379 redis` |
| CLI (local) | `redis-cli -h 127.0.0.1 -p 6379` |
| CLI (inside Docker) | `docker exec -it redis redis-cli` |
| Health check | `PING` → `PONG` |
| Read config | `CONFIG GET <name>` |

---

[← Previous: Architecture Part 2](03-architecture-part-2.md) | [🏠 Index](README.md) | [Next: RedisTemplate →](05-redistemplate.md)
