# 05 · RedisTemplate: How Spring Boot Talks to the Redis Server

[← Previous: Installation & Running](04-installation-and-running.md) | [🏠 Index](README.md) | [Next: Strings →](06-strings.md)

---

## Table of Contents

- [Where we are](#where-we-are)
- [Level 1: Plain TCP socket (no library)](#level-1-plain-tcp-socket-no-library)
- [Level 2: Using Lettuce directly](#level-2-using-lettuce-directly)
- [Level 3: RedisTemplate (Spring's abstraction)](#level-3-redistemplate-springs-abstraction)
- [How RedisTemplate works internally](#how-redistemplate-works-internally)
  - [1. Pick the helper for the data type](#1-pick-the-helper-class-for-the-data-type)
  - [2. Serialization](#2-serialization)
  - [3. Connection handling and execution](#3-connection-handling-and-execution)
- [Switching from Lettuce to Jedis](#switching-from-lettuce-to-jedis)
- [The complete flow](#the-complete-flow)
- [Key takeaways](#key-takeaways)

---

## Where we are

- From [Architecture](02-architecture-part-1.md): Redis speaks **RESP over TCP**.
- From [Installation](04-installation-and-running.md): Spring Boot can talk to Redis with just a few lines:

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

Now let's go one level deeper and see **what `RedisTemplate` is doing for us**. The easiest way is to see how painful life is *without* it.

```mermaid
flowchart LR
    L1["Level 1<br/>Raw TCP socket"] --> L2["Level 2<br/>Lettuce client"] --> L3["Level 3<br/>RedisTemplate"]
```

---

## Level 1: Plain TCP socket (no library)

```java
try (Socket socket = new Socket("localhost", 6379)) {

    // Manually encode "SET hello world" into RESP and write the bytes
    OutputStream out = socket.getOutputStream();
    out.write("*3\r\n$3\r\nSET\r\n$5\r\nhello\r\n$5\r\nworld\r\n"
              .getBytes(StandardCharsets.UTF_8));
    out.flush();

    // Read the response from the socket input stream
    BufferedReader in = new BufferedReader(
        new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
    String reply = in.readLine();   // "+OK"
}
```

It works, but we are now responsible for **everything**:

| Problem | What we'd have to build ourselves |
|---|---|
| **RESP encoding** | Convert every command into the correct RESP format |
| **Response parsing** | Parse RESP replies (`+OK`, `$5\r\nworld`, `*2...`, errors...) |
| **Serialization** | Convert Java objects → bytes and bytes → Java objects |
| **Connection management** | Open, reuse and close TCP connections |
| **Connection pooling** | Avoid opening a new TCP connection for every operation |
| **Error handling, timeouts, reconnects...** | All of it |

---

## Level 2: Using Lettuce directly

**Lettuce** is a Redis client library. It handles the protocol details for us.

```java
RedisClient client = RedisClient.create("redis://localhost:6379"); // manages communication
RedisCodec<String, String> codec = StringCodec.UTF8;                // (de)serialization
StatefulRedisConnection<String, String> connection = client.connect(codec); // opens the connection

try {
    RedisCommands<String, String> commands = connection.sync();
    commands.set("hello", "world");          // encodes to RESP and sends it
    String value = commands.get("hello");    // decodes the RESP reply
} finally {
    connection.close();
    client.shutdown();
}
```

### ✅ Advantages over raw sockets

- **RESP handled for us:** no manual encoding or parsing.
- **Serialization support:** a `RedisCodec` converts keys/values to bytes and back.
- **Thread safety:** one Lettuce connection can be **shared by many threads**, so many commands can use the same connection.
- **Sync, async and reactive APIs.**

### ❌ Disadvantages

- **Client-specific code:** our code depends directly on Lettuce types (`RedisClient`, `RedisCommands`...). Switching to **Jedis** later means rewriting code.
- **Manual lifecycle management:** we must create, reuse and shut down clients and connections correctly. For example, if many threads each call `client.connect(codec)`, we end up with many connections.
- **Codec selection:** we must choose the right codec for each type (`StringCodec`, `ByteArrayCodec`, custom codecs...).

> **Main problem:** we're working with a **low-level, client-specific API**. Our code is tied to one library, and we need to learn all of its APIs.

---

## Level 3: RedisTemplate (Spring's abstraction)

**pom.xml**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

**application.properties**

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

**Usage**

```java
@RestController
public class RedisTestController {

    @Autowired
    private StringRedisTemplate redisTemplate;

    @GetMapping("/redis")
    public void test() {
        redisTemplate.opsForValue().set("hello", "world");
    }
}
```

That **one line** internally:
- ✅ handles **serialization**
- ✅ does **RESP encoding**
- ✅ borrows/returns the **connection**
- ✅ **sends** the command to the server
- ✅ is **thread-safe** (the underlying Lettuce connection is shared across threads)

And our code doesn't depend on Lettuce or Jedis at all.

---

## How RedisTemplate works internally

Let's trace `redisTemplate.opsForValue().set("hello", "world")`.

### 1. Pick the helper class for the data type

```mermaid
sequenceDiagram
    participant Code as Our Code
    participant RT as RedisTemplate
    Code->>RT: opsForValue()
    RT-->>Code: helper object (ValueOperations)
```

There is **one helper class per Redis data type**:

| Method | Redis value type | Helper class |
|---|---|---|
| `opsForValue()` | String | `ValueOperations` |
| `opsForHash()` | Hash | `HashOperations` |
| `opsForList()` | List | `ListOperations` |
| `opsForSet()` | Set | `SetOperations` |
| `opsForZSet()` | Sorted Set | `ZSetOperations` |
| … | Geo, HyperLogLog, Stream... | `GeoOperations`, `HyperLogLogOperations`, `StreamOperations` |

Each helper only exposes the operations that make sense for that type:

- `ValueOperations`: `set()`, `get()`, `increment()`...
- `ListOperations`: `range()`, `leftPush()`, `rightPush()`...
- `HashOperations`: `hasKey()`, `put()`, `get()`...

### 2. Serialization

![Serialization flow](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/05-serialization-flow.png)

```mermaid
sequenceDiagram
    participant Code as Our Code
    participant VO as ValueOperations
    participant RT as RedisTemplate
    Code->>VO: set("hello", "world")
    VO->>VO: serialize key & value (Java → bytes)
    VO->>RT: execute( conn -> conn.set(keyBytes, valueBytes) )
```

1. The helper **serializes** the Java key and value into **bytes**.
2. It then calls `RedisTemplate.execute(...)` and passes a **callback**: `(RedisConnection conn) -> conn.set(keyBytes, valueBytes)`.

> **What's a callback?** A piece of code passed to another method, which that method runs **later**. The helper knows *which* operation to run (`set`, `get`...), and the template knows *how to get a connection*. So the helper says: *"once you have a connection, call `set` on it."*

#### Doubt: we never configured a serializer, so how does it know the types?

We used **`StringRedisTemplate`**, which Spring Boot auto-configures. It's just a `RedisTemplate<String, String>` with **String serializers** already set:

```java
public class StringRedisTemplate extends RedisTemplate<String, String> {
    public StringRedisTemplate() {
        setKeySerializer(RedisSerializer.string());
        setValueSerializer(RedisSerializer.string());
        setHashKeySerializer(RedisSerializer.string());
        setHashValueSerializer(RedisSerializer.string());
    }
}
```

#### Doubt: what if I want Integer, Long or my own Java objects?

Define **your own `RedisTemplate` bean** with the right serializers:

```java
@Configuration
public class RedisConfig {

    @Bean
    RedisTemplate<String, Integer> intRedisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Integer> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        template.setKeySerializer(new StringRedisSerializer());                         // key   → String
        template.setValueSerializer(new GenericToStringSerializer<>(Integer.class));    // value → Integer
        return template;
    }
}
```

Three commonly used serializers:

| Data type | Serializer | Example |
|---|---|---|
| `String` | `StringRedisSerializer` | `new StringRedisSerializer()` |
| `Integer`, `Long`, `Double`, `Boolean`, `Enum`... | `GenericToStringSerializer` | `new GenericToStringSerializer<>(Integer.class)` |
| Java object (POJO) | `Jackson2JsonRedisSerializer` | `new Jackson2JsonRedisSerializer<>(Product.class)` |

> ⚠️ **Gotcha:** a plain `RedisTemplate<Object, Object>` with no serializers configured falls back to **JDK serialization**. Keys then look like `\xac\xed\x00\x05t\x00\x05hello` in `redis-cli`. Always set serializers explicitly (or use `StringRedisTemplate`).

### 3. Connection handling and execution

Now `RedisTemplate.execute(callback)` does three things:

```text
execute(callback) {
    1. Borrow a connection
    2. Run the callback with it
    3. Give the connection back
}
```

Simplified framework code:

```java
public <T> T execute(RedisCallback<T> action) {
    RedisConnection connection = RedisConnectionUtils.getConnection(connectionFactory); // borrow
    try {
        return action.doInRedis(connection);                                          // run callback
    } finally {
        RedisConnectionUtils.releaseConnection(connection, connectionFactory);        // give back
    }
}
```

Where does the connection come from? A **`RedisConnectionFactory`**:

```mermaid
sequenceDiagram
    participant RT as RedisTemplate
    participant F as RedisConnectionFactory
    RT->>F: getConnection()
    F-->>RT: RedisConnection (LettuceConnection by default)
```

![Connection factory hierarchy](https://raw.githubusercontent.com/notnotnithin/Redis-Notes/main/notes/images/05-connection-factory.png)

```mermaid
classDiagram
    RedisConnectionFactory <|-- LettuceConnectionFactory
    RedisConnectionFactory <|-- JedisConnectionFactory
    RedisConnection <|-- LettuceConnection
    RedisConnection <|-- JedisConnection
    LettuceConnectionFactory ..> LettuceConnection : creates
    JedisConnectionFactory ..> JedisConnection : creates
```

`RedisConnectionFactory` and `RedisConnection` are Spring **interfaces**. Lettuce and Jedis each provide an implementation. RedisTemplate only knows the interfaces, which is why our code is client-independent.

#### Doubt: how did it pick Lettuce? We never configured that

Whether we use the auto-configured `StringRedisTemplate`, or our own bean that receives a `RedisConnectionFactory` parameter, the factory comes from **Spring Boot auto-configuration**. Because `spring-boot-starter-data-redis` ships with **Lettuce** on the classpath, Spring Boot creates a **`LettuceConnectionFactory`**, which creates **`LettuceConnection`s**.

---

## Switching from Lettuce to Jedis

Exclude Lettuce and add Jedis. **No Java code changes are needed.**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
    <exclusions>
        <exclusion>
            <groupId>io.lettuce</groupId>
            <artifactId>lettuce-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
</dependency>
```

Spring Boot now sees Jedis on the classpath and auto-configures a `JedisConnectionFactory` instead.

---

## The complete flow

```mermaid
sequenceDiagram
    participant Code as Our Code
    participant VO as ValueOperations
    participant RT as RedisTemplate
    participant F as RedisConnectionFactory
    participant LC as LettuceConnection
    participant S as Redis Server
    Code->>RT: opsForValue()
    RT-->>Code: ValueOperations
    Code->>VO: set("hello","world")
    VO->>VO: serialize key/value → bytes
    VO->>RT: execute(conn -> conn.set(k,v))
    RT->>F: getConnection()
    F-->>RT: LettuceConnection
    RT->>LC: run callback: set(keyBytes, valueBytes)
    LC->>S: RESP over TCP: *3 $3 SET $5 hello $5 world
    S-->>LC: +OK
    LC-->>RT: result
    RT->>F: release connection
    RT-->>Code: done
```

---

## Key takeaways

- Without a library we'd hand-write **RESP**, parsing, serialization and connection pooling.
- **Lettuce/Jedis** solve the protocol work but tie our code to one client's API.
- **RedisTemplate** is Spring's client-independent abstraction:
  1. `opsForXxx()` returns a **type-specific helper**,
  2. the helper **serializes** key/value and passes a **callback**,
  3. `execute()` **borrows a connection** from the `RedisConnectionFactory`, runs the callback, and **releases** it.
- `StringRedisTemplate` = `RedisTemplate<String, String>` with String serializers. For other types, define your own bean with the right serializers.
- Spring Boot uses **Lettuce** by default. Switch to Jedis with a dependency change only.

---

[← Previous: Installation & Running](04-installation-and-running.md) | [🏠 Index](README.md) | [Next: Strings →](06-strings.md)
