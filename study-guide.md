# Redis: Complete Study Notes

> **Created:** 2026-12-18 · **Version:** every command here was run on Redis 7.4. Anything marked **8.x** comes from the official docs.  
> **Code in:** Node.js, with the method names of the official `redis` package (version 6). It was tested against a real Redis through a small stand-in for that package. The ideas are the same in Java, Python or Go.  
> **The eight design patterns** have their own files. Start from [Which Pattern Do I Need?](#which-pattern-do-i-need) or the [README](./README.md).

**How to read this doc**

Redis is easy to start with and easy to misuse. For each topic, these notes answer:

1. **What problem does it solve?** Why you'd reach for it.
2. **How does it work?** Just enough of the inside to predict what it will do.
3. **What does it look like?** Commands you can type yourself. Lines starting with `>` are what you type, the lines below are what Redis answers.
4. **What goes wrong?** The **Common mistakes** at the end of each topic.

Parts 0 and 1 are enough to use Redis. Part 2 explains why it behaves the way it does. Parts 3 and 4 are what interviews and production ask for. Part 5 is the revision sheet.

## Contents

- **[Part 0: The Big Picture](#part-0-the-big-picture)**
  - [What Redis Is](#what-redis-is)
  - [Redis or Something Else?](#redis-or-something-else)
  - [Versions and Licences](#versions-and-licences)
  - [Setup and a Short Tour](#setup-and-a-short-tour)
- **[Part 1: Keys and Data Types](#part-1-keys-and-data-types)**
  - [Keys and Expiry](#keys-and-expiry)
  - [Strings](#strings)
  - [Hashes](#hashes)
  - [Lists](#lists)
  - [Sets](#sets)
  - [Sorted Sets](#sorted-sets)
  - [Streams](#streams)
  - [The Small Specialists](#the-small-specialists)
  - [What Redis 8 Adds](#what-redis-8-adds)
  - [Which Type Do I Need?](#which-type-do-i-need)
- **[Part 2: How Redis Works](#part-2-how-redis-works)**
  - [One Command at a Time](#one-command-at-a-time)
  - [Pipelining](#pipelining)
  - [Transactions: MULTI, EXEC and WATCH](#transactions-multi-exec-and-watch)
  - [Lua Scripts and Functions](#lua-scripts-and-functions)
  - [Pub/Sub and Key Events](#pubsub-and-key-events)
  - [Memory and Eviction](#memory-and-eviction)
  - [Persistence: RDB and AOF](#persistence-rdb-and-aof)
  - [Replication and Failover](#replication-and-failover)
  - [Redis Cluster](#redis-cluster)
- **[Part 3: Patterns](#part-3-patterns)**
  - [Which Pattern Do I Need?](#which-pattern-do-i-need)
  - [Idempotency Keys](#idempotency-keys)
  - [Job Queues](#job-queues)
  - [Delayed Jobs](#delayed-jobs)
  - [Counting and Unique Visitors](#counting-and-unique-visitors)
  - [Finding What's Nearby](#finding-whats-nearby)
  - [Live Updates Across Servers](#live-updates-across-servers)
- **[Part 4: Running It for Real](#part-4-running-it-for-real)**
  - [The Node.js Client Done Right](#the-nodejs-client-done-right)
  - [Redis with Spring Boot](#redis-with-spring-boot)
  - [When Redis Is Down](#when-redis-is-down)
  - [Big Keys and Hot Keys](#big-keys-and-hot-keys)
  - [Security](#security)
  - [Monitoring](#monitoring)
  - [Production Checklist](#production-checklist)
- **[Part 5: Revision Sheet](#part-5-revision-sheet)**
  - [Which Command Do I Need?](#which-command-do-i-need)
  - [Numbers to Remember](#numbers-to-remember)
  - [Commonly Confused Pairs](#commonly-confused-pairs)
  - [Interview Questions](#interview-questions)

________________________________________________________________________________

# Part 0: The Big Picture

What Redis is, when to use it, and how to start it.

## What Redis Is

**The problem:** a database keeps the truth on disk and answers rich questions. That's slow and wasteful when 10,000 people a second ask the same small question. And some jobs are awkward in SQL: "count this, but forget it after a minute", "who is in third place right now", "only one server may do this job".

**What it is:** Redis is a server that keeps **data structures in memory**. A key points to a value, and the value can be a text, a counter, an object, a list, a set, a ranking or a log. Every command works directly on one of these, in millionths of a second.

Think of a whiteboard next to a filing cabinet. The cabinet (your database) keeps everything. The whiteboard shows what people ask for all day, and it can be wiped.

| Good for | Not for |
|---|---|
| Answers that are expensive to get (cache) | The only copy of data you can't lose |
| Counters, limits, one-time codes | Searching by many columns, joins, reports |
| Sessions | Data much bigger than your memory |
| Rankings, "latest 100", places nearby | Large files and images |
| Short queues and live updates | Months of events for many teams |
| Letting only one worker do a job | Rules that need a full database transaction |

**How fast:** on my laptop, one Redis answered about **100,000 reads a second** from 50 connections, each in about 0.3 ms. When the commands were sent in groups of 50, it was over **a million a second**. So Redis itself is rarely the slow part. The **network trip** is, which is why [Pipelining](#pipelining) matters.

### Common mistakes

- "Redis is a cache" → it's a data structure server, and cache is one use. A cache may lose data. A queue may not. They need different settings
- Adding Redis before measuring → an index or a better query is often enough. Every cache is a second copy that can be wrong

________________________________________________________________________________

## Redis or Something Else?

**The problem:** every new system is one more thing to run, pay for and repair. Often you already have something that does the job.

| You need | Start with | Why |
|---|---|---|
| A tiny cache, one server | A `Map` in your app | No network. But every server has its own copy, and it's gone after a restart |
| A shared cache and nothing else | Redis, Valkey or Memcached | Memcached only stores plain values and loses them on restart |
| A small queue, and you run PostgreSQL | A table with `FOR UPDATE SKIP LOCKED` | No new system, and it's in the same transaction as your data |
| Event streams for many teams, kept for weeks | Kafka | Built for disk and for reading again later |
| Messages with complex routing | RabbitMQ | Exchanges, confirmations and dead-letter queues |
| Text search | PostgreSQL or OpenSearch | Ranking, languages, typing errors |
| **Counters, limits, rankings, sessions, locks, shared cache** | **Redis** | One fast server for all of them |

________________________________________________________________________________

## Versions and Licences

**The problem:** a tutorial uses a command and your Redis says `unknown command`. It's usually the version.

| Version | Year | What it brought |
|---|---|---|
| 5.0 | 2018 | Streams |
| 6.0 | 2020 | Users with permissions (ACL), TLS, client-side caching |
| 6.2 | 2021 | `GETEX`, `GETDEL`, `LMOVE`, `GEOSEARCH`, one `ZRANGE` for everything |
| 7.0 | 2022 | Functions, sharded pub/sub, a safer append-only file |
| 7.4 | 2024 | An expiry for single hash fields |
| 8.0 | 2025 | JSON, time series, Bloom filters and search built in |
| 8.4 | 2025 | Compare and delete in one command: `DELEX key IFEQ value` |
| 8.8 | 2026 | `INCREX`: a counter with a limit and an expiry in one command |
| 8.12 | Nov 2026 | The newest |

**Licences in one minute:**

- Up to **7.2**: BSD, free for everything.
- **7.4:** two "source available" licences (RSALv2 or SSPLv1).
- **8.0 and later:** the same two, plus the open-source **AGPLv3**.
- **Valkey** is the community's copy of 7.2, still BSD, and has grown its own features since. Cloud providers offer it as well.

Running Redis behind your own app is fine under all of them. The rules are aimed at companies that sell Redis itself as a service. Everything in this doc works on Valkey too, except what's marked 8.x. An expiry for single hash fields needs Valkey 9.

________________________________________________________________________________

## Setup and a Short Tour

```bash
docker run -d --name redis -p 127.0.0.1:6379:6379 redis:8
docker exec -it redis redis-cli
```

Keep the `127.0.0.1:` part. The Docker image has no password and has its safety mode off, so without it anyone on your network can get in.

```redis
> SET user:7:name "Asha"
OK
> GET user:7:name
"Asha"
> GET user:8:name
(nil)
> EXISTS user:7:name
(integer) 1
> TYPE user:7:name
string
> EXPIRE user:7:name 60
(integer) 1
> TTL user:7:name
(integer) 60
> DEL user:7:name
(integer) 1
```

`(nil)` isn't an error. It means there's no such key.

**How to name keys:** there are no tables, so the name does that job. Use `thing:id:part`, with colons:

| Key | Holds |
|---|---|
| `user:7` | The user as a hash |
| `user:7:sessions` | The user's sessions |
| `product:42:v3` | A cached product, version 3 of the format |
| `rl:login:203.0.113.9` | Login tries from one address |

Start with the thing, not with the app's layer. Put the app's name in front (`shop:user:7`) when several apps share one Redis.

### Common mistakes

- One key holding a list of everything (`all-users`) → one key for each thing, so you can read and expire them one by one
- Using numbered databases (`SELECT 3`) to separate apps → Redis Cluster has only database 0. Use a prefix, or a second Redis

________________________________________________________________________________

# Part 1: Keys and Data Types

Nine types, when to use each, and the commands you'll really type.

## Keys and Expiry

**The problem:** memory is limited, and old data is wrong data. A cached page, a one-time code or a session should disappear by itself.

```redis
> SET code:user:7 "482913" EX 300
OK
> TTL code:user:7
(integer) 300
> SET code:user:7 "111111"
OK
> TTL code:user:7
(integer) -1
```

Look at the last line: **a plain `SET` removed the expiry.** `-1` means "lives forever", `-2` means "no such key". To change a value and keep its time, say so:

```redis
> SET code:user:7 "482913" EX 300
OK
> SET code:user:7 "111111" KEEPTTL
OK
> TTL code:user:7
(integer) 300
> EXPIRE code:user:7 60 GT
(integer) 0
> EXPIRE code:user:7 600 GT
(integer) 1
```

`GT` means "only if the new time is longer". There's also `LT`, `NX` (only if it has none) and `XX` (only if it has one).

**How expired keys leave:**

1. **When someone asks for one,** Redis sees that it's too old, deletes it and answers `(nil)`.
2. **Ten times a second,** Redis checks 20 random keys that have an expiry. If more than a quarter were dead, it goes on at once.

So nobody ever reads an expired key, but its memory may come back a little later.

**Finding keys:** use `SCAN`, which returns a few at a time. `KEYS` reads every key in one go, and nobody else is served in the meantime.

```redis
> MSET shop:1 a shop:2 b user:1 c
OK
> SCAN 0 MATCH user:* COUNT 100
1) "0"
2) 1) "user:1"
```

The first answer is the next cursor. `"0"` means you've seen everything.

### Common mistakes

- `KEYS *` in production → blocks everyone; use `SCAN`
- `DEL` on a huge list or set → use `UNLINK`, which frees the memory in the background
- A million keys saved at once with the same expiry → they all end in the same second. Add a random part ([Pattern 02](./Pattern_02_Invalidation_TTL.md))

________________________________________________________________________________

## Strings

**What it is:** the simplest type. A text, a number, JSON or plain bytes, up to 512 MB.

```redis
> INCR visits
(integer) 1
> INCRBY visits 10
(integer) 11
> SET lock:report "worker-1" NX EX 30
OK
> SET lock:report "worker-2" NX EX 30
(nil)
> SET otp:7 "482913" EX 300
OK
> GETDEL otp:7
"482913"
> GETDEL otp:7
(nil)
> MSET a 1 b 2
OK
> MGET a b c
1) "1"
2) "2"
3) (nil)
```

| You want | Command |
|---|---|
| A counter that many servers share | `INCR`, `INCRBY` |
| "Only the first one wins" | `SET ... NX` |
| A value that can be used once | `GETDEL` |
| Read it and make it live longer | `GETEX key EX 1800` |
| Many at once | `MGET`, `MSET` |

**Why `INCR` is special:** in your app, "read 5, add 1, write 6" done by two servers at once gives 6 instead of 7. `INCR` is one step inside Redis, so no update gets lost.

### Common mistakes

- `SETNX` and then `EXPIRE` as two commands → if the app dies between them, the key stays forever. Use `SET key value NX EX 30`
- `INCR` on something that isn't a whole number → `ERR value is not an integer or out of range`

________________________________________________________________________________

## Hashes

**What it is:** an object with fields. Good for a user, a session or a cart, when you often read or change one field.

```redis
> HSET user:7 name "Asha" city "Pune" visits 0
(integer) 3
> HGET user:7 city
"Pune"
> HINCRBY user:7 visits 1
(integer) 1
> HMGET user:7 name email
1) "Asha"
2) (nil)
> HGETALL user:7
1) "name"
2) "Asha"
3) "city"
4) "Pune"
5) "visits"
6) "1"
```

**Since 7.4, a single field can expire.** Before that, only the whole key could:

```redis
> HSET user:7 promo "WELCOME10"
(integer) 1
> HEXPIRE user:7 3600 FIELDS 1 promo
1) (integer) 1
> HTTL user:7 FIELDS 2 promo name
1) (integer) 3600
2) (integer) -1
```

**Hash or JSON in a string?**

| | Hash | JSON string |
|---|---|---|
| Change one field | One small command, safe with many writers | Read all, change, write all. Two writers can overwrite each other |
| Nested data | No, one level only | Yes |
| Read everything | `HGETALL` | `GET`, a little simpler |
| Types | Everything comes back as text | Numbers and booleans survive |

**Rule of thumb:** a cached API answer → JSON string. Something you update in pieces → hash.

### Common mistakes

- `HGETALL` on a hash with 100,000 fields → blocks everyone for a while. Use `HSCAN`, or split it
- `if (user.active)` after reading a hash → the text `"false"` is true in JavaScript. Compare with `=== 'true'`

________________________________________________________________________________

## Lists

**What it is:** items in order. Adding and taking at either end is instant, however long the list is.

**Keep the latest 100:** add at the front, cut the rest.

```redis
> LPUSH news "first" "second" "third"
(integer) 3
> LTRIM news 0 1
OK
> LRANGE news 0 -1
1) "third"
2) "second"
```

**A simple queue:** add on the right, take from the left. `BLPOP` waits until something arrives.

```redis
> RPUSH jobs "job-1" "job-2"
(integer) 2
> LMOVE jobs working LEFT RIGHT
"job-1"
> LRANGE working 0 -1
1) "job-1"
> LREM working 1 "job-1"
(integer) 1
```

**Why `LMOVE` and not `LPOP`?** After `LPOP` the job is only in the worker's memory. If the worker crashes, the job is gone. `LMOVE` puts it on a second list in the same step, and the worker removes it when it's done. For anything more serious, use [Streams](#streams).

### Common mistakes

- `LRANGE list 0 -1` on a long list → sends all of it. Ask for a page: `LRANGE list 0 49`
- A queue that only grows → nobody is reading it. Watch `LLEN`

________________________________________________________________________________

## Sets

**What it is:** a bag of unique things, in no order. Great for "is X in there?" and "what do they have in common?".

```redis
> SADD post:42:likes 7 8 9
(integer) 3
> SADD post:42:likes 7
(integer) 0
> SISMEMBER post:42:likes 8
(integer) 1
> SCARD post:42:likes
(integer) 3
> SADD user:7:follows 1 2 3
(integer) 3
> SADD user:8:follows 2 3 4
(integer) 3
> SINTER user:7:follows user:8:follows
1) "2"
2) "3"
```

The second `SADD` answered `0`: user 7 was already in. So a set gives you "count a like only once" for free.

| Question | Command |
|---|---|
| Common friends | `SINTER` |
| All tags of these posts | `SUNION` |
| People she follows and he doesn't | `SDIFF` |
| How many in common, up to 100 | `SINTERCARD 2 a b LIMIT 100` |
| A random winner | `SRANDMEMBER`, or `SPOP` to take them out |

### Common mistakes

- `SMEMBERS` on a set with a million members → use `SSCAN`
- Counting a million unique visitors in a set → 100,000 text IDs took 5.6 MB in my test. A HyperLogLog took 14 KB ([The Small Specialists](#the-small-specialists))

________________________________________________________________________________

## Sorted Sets

**What it is:** a set where every member has a **score**, always kept in order. This is the type that makes Redis special: rankings, time windows and schedules are all sorted sets.

```redis
> ZADD board 50 "asha" 70 "ravi" 60 "meera"
(integer) 3
> ZRANGE board 0 1 REV WITHSCORES
1) "ravi"
2) "70"
3) "meera"
4) "60"
> ZREVRANK board "asha"
(integer) 2
> ZINCRBY board 25 "asha"
"75"
> ZREVRANK board "asha"
(integer) 0
> ZRANGE board 65 +inf BYSCORE
1) "ravi"
2) "asha"
> ZCOUNT board 65 +inf
(integer) 2
```

**The trick is choosing the score:**

| Score is | You get |
|---|---|
| Points | A leaderboard ([Pattern 06](./Pattern_06_Leaderboard.md)) |
| Time of the request | A sliding window limit ([Pattern 04](./Pattern_04_Rate_Limiter.md)) |
| Time when it's due | Delayed jobs ([Delayed Jobs](#delayed-jobs)) |
| Time last seen | "Who is online": `ZCOUNT online <5 minutes ago> +inf` |
| Price | "Products between 500 and 1,000" |

**Good to know:**

- Adding, removing and finding a rank stay fast with millions of members (the cost grows with the logarithm of the size).
- Members with the same score are sorted by their text.
- A score is a floating-point number. Whole numbers are exact up to 9,007,199,254,740,992 (2^53).

### Common mistakes

- Ranks start at **0** → add 1 before you show it
- `ZADD` replaced a better score with a worse one → `ZADD board GT 65 "asha"` only goes up
- Using old commands from tutorials (`ZREVRANGE`, `ZRANGEBYSCORE`) → they still work, but `ZRANGE` with `REV` and `BYSCORE` replaced them

________________________________________________________________________________

## Streams

**The problem:** a list forgets a job when it's taken, and pub/sub forgets it at once. A stream is a **log**: entries stay after they're read, and Redis remembers which worker has which entry.

```redis
> XADD orders 1-1 id 42 total 500
"1-1"
> XADD orders 1-2 id 43 total 900
"1-2"
> XGROUP CREATE orders mailers 0
OK
> XREADGROUP GROUP mailers worker-1 COUNT 1 STREAMS orders >
1) 1) "orders"
   2) 1) 1) "1-1"
         2) 1) "id"
            2) "42"
            3) "total"
            4) "500"
> XPENDING orders mailers
1) (integer) 1
2) "1-1"
3) "1-1"
4) 1) 1) "worker-1"
      2) "1"
> XACK orders mailers 1-1
(integer) 1
```

In real life, write `XADD orders * ...` and Redis makes the ID from the clock, like `1766052000000-0`. I used `1-1` so you can repeat the example.

**The words:**

- A **group** (`mailers`) is one job to be done with the stream. Every group gets every entry.
- A **consumer** (`worker-1`) is one worker in the group. Each entry goes to one of them.
- **`>`** means "entries nobody in my group has seen".
- **Pending** entries were handed out and not confirmed yet. **`XACK`** confirms.
- **`XAUTOCLAIM`** takes over entries from a worker that died.

| | List | Stream | Pub/Sub |
|---|---|---|---|
| Message stays after reading | No | **Yes**, until you trim | No |
| Several groups read the same | No | **Yes** | Yes, but only live |
| Worker dies | Lost, unless `LMOVE` | **Can be taken over** | Lost |
| Nobody is listening | Waits | Waits | **Lost** |
| Good for | Simple queue | Job queue, event log | Live updates |

The full worker, tested, is in [Job Queues](#job-queues).

### Common mistakes

- "I confirmed it, so it's deleted" → `XACK` only clears the pending list. Limit the length: `XADD orders MAXLEN ~ 100000 * ...`
- A job that sends an email twice → a stream delivers **at least once**. The job must be safe to repeat ([Idempotency Keys](#idempotency-keys))
- One broken entry is tried forever → count the tries, then move it to a "dead" stream

________________________________________________________________________________

## The Small Specialists

Four types that do one thing with very little memory.

```redis
> PFADD visitors "u1" "u2" "u3" "u1"
(integer) 1
> PFCOUNT visitors
(integer) 3
> SETBIT active:today 7 1
(integer) 0
> SETBIT active:today 9 1
(integer) 0
> BITCOUNT active:today
(integer) 2
> GEOADD shops 73.8567 18.5204 "pune" 72.8777 19.0760 "mumbai"
(integer) 2
> GEOSEARCH shops FROMLONLAT 73.79 18.65 BYRADIUS 50 km ASC WITHDIST
1) 1) "pune"
   2) "16.0386"
```

| Type | Answers | Price |
|---|---|---|
| **HyperLogLog** (`PF...`) | "About how many different ones?" | At most 12 KB for any number, wrong by about 0.8%. It can't tell you who |
| **Bitmap** (`SETBIT`) | "Was user 7 active today?" One bit for each user | A million users fit in 125 KB. Only for whole-number IDs |
| **Geo** (`GEOADD`) | "Which shops are within 50 km?" | A sorted set inside. **Longitude comes first** |
| **Bloom filter** (`BF.ADD`, built in from 8.0) | "Have I seen this before?" | "No" is certain, "yes" is probably |

**I tried it:** 100,000 visitors in a HyperLogLog took 14 KB, and it counted 100,165.

### Common mistakes

- Latitude first → the shop ends up in the sea. Geo commands take **longitude, then latitude**
- `SETBIT key 4000000000 1` for one large ID → Redis makes the whole 500 MB string. Bitmaps need small, dense IDs

________________________________________________________________________________

## What Redis 8 Adds

Read this when your server runs 8.x. Nothing here is needed for the rest of the doc.

| Feature | Since | Use |
|---|---|---|
| **JSON** (`JSON.SET user:7 $.city '"Pune"'`) | 8.0 | Change one nested field without reading the whole document |
| **Search and indexes** (`FT.CREATE`, `FT.SEARCH`) | 8.0 | Find hashes and JSON by their fields |
| **Time series** (`TS.ADD`) | 8.0 | Sensor values and metrics, with averages for each minute |
| **Bloom, Cuckoo, Top-K, Count-min** | 8.0 | Approximate answers in little memory |
| **Vector sets** (`VADD`, `VSIM`) | 8.0, preview | "Most similar" for AI search |
| `DELEX key IFEQ value` | 8.4 | Release a lock without a script |
| `allkeys-lrm` | 8.6 | Throw out what wasn't **changed** for longest |
| `INCREX` | 8.8 | A rate limit in one command |

Before 8.0, the first five were an extra package called Redis Stack.

________________________________________________________________________________

## Which Type Do I Need?

| You want to store | Use |
|---|---|
| A cached answer | **String** with JSON and an expiry |
| A counter | **String** with `INCR` |
| An object you change in pieces | **Hash** |
| The latest 100 of something | **List** with `LPUSH` + `LTRIM` |
| A simple queue | **List** with `BLMOVE` |
| A queue that must not lose jobs | **Stream** with a group |
| Unique things, "is it in there?" | **Set** |
| A ranking, or anything sorted by a number or time | **Sorted set** |
| How many different visitors, roughly | **HyperLogLog** |
| Yes or no for each user ID | **Bitmap** |
| Places on a map | **Geo** |

________________________________________________________________________________

# Part 2: How Redis Works

Why it's fast, what makes it stop, and what it can lose.

## One Command at a Time

**The problem:** Redis is very fast, and one careless command can freeze every user. Both have the same cause.

**How it works:** one thread runs all commands, one after another. That makes every command **atomic**: nobody can see half of it, and you need no locks. Extra threads can help with reading and writing to the network, but the commands still take turns.

So when one command takes 100 ms, everybody waits 100 ms. At 100,000 commands a second, that's 10,000 commands in the queue.

| Slow with many items | Why | Do instead |
|---|---|---|
| `KEYS pattern` | Reads every key | `SCAN` |
| `HGETALL`, `SMEMBERS`, `LRANGE 0 -1` | Reads every item | `HSCAN`, `SSCAN`, a small range |
| `DEL` on a huge value | Frees every item | `UNLINK` |
| `SINTER` on big sets | Compares them all | `SINTERCARD ... LIMIT`, or prepare the answer earlier |
| A Lua script with a long loop | It's one command | Small batches |
| `FLUSHALL` | Deletes everything | `FLUSHALL ASYNC` |

**Reading the docs:** every command page shows its cost. `O(1)` is always fast. `O(log N)` is fine. `O(N)` means "ask yourself how big N can get".

**Finding the slow ones:** Redis keeps the last 128 commands that took more than 10 ms. Ask with `SLOWLOG GET 10`.

### Common mistakes

- "It's slow, let's give the server more cores" → one thread runs the commands. Fix the slow command, or spread the data ([Redis Cluster](#redis-cluster))
- `MONITOR` left running in production → it copies every command to you and can halve the speed

________________________________________________________________________________

## Pipelining

**The problem:** loading 10,000 values one by one means 10,000 trips over the network. Redis does nothing most of the time, it waits for your next question.

**The idea:** send many commands without waiting for each answer.

| 10,000 writes from Node.js, on one laptop | Time |
|---|---|
| One after another | 535 ms |
| Sent together | 64 ms |

That was without a real network. With a 1 ms trip, "one after another" takes more than 10 seconds.

```js
// Slow: waits for every answer before asking the next question.
for (const id of ids) users.push(await redis.get(`user:${id}`));

// Fast: the client sends them together.
const users = await Promise.all(ids.map((id) => redis.get(`user:${id}`)));

// Best for simple reads: one command.
const users = await redis.mGet(ids.map((id) => `user:${id}`));
```

**A pipeline isn't a transaction.** Other clients' commands can run in between. Use [MULTI](#transactions-multi-exec-and-watch) when that matters.

### Common mistakes

- `await` inside a loop → the most common reason for "Redis is slow"
- A million commands in one go → the answers pile up in memory. Send about 1,000 at a time

________________________________________________________________________________

## Transactions: MULTI, EXEC and WATCH

**The problem:** moving 100 points from one wallet to another takes two commands. Nobody should see the moment in between.

`MULTI` starts collecting commands, `EXEC` runs them all with nothing in between:

```redis
> MSET wallet:7 500 wallet:8 0
OK
> MULTI
OK
> DECRBY wallet:7 100
QUEUED
> INCRBY wallet:8 100
QUEUED
> EXEC
1) (integer) 400
2) (integer) 100
```

**There's no undo.** If one command fails, the others still run. This is the big difference from SQL:

```redis
> SET name "Asha"
OK
> MULTI
OK
> INCR name
QUEUED
> SET city "Pune"
QUEUED
> EXEC
1) (error) ERR value is not an integer or out of range
2) OK
> GET city
"Pune"
```

**"Only if nobody changed it":** inside `MULTI` you can't read a value and decide, because answers come only at the end. `WATCH` solves that. If a watched key changes before `EXEC`, nothing runs.

| Time | You | Someone else |
|---|---|---|
| 1 | `WATCH wallet:7` | |
| 2 | `GET wallet:7` → 400, enough | |
| 3 | | `DECRBY wallet:7 350` |
| 4 | `MULTI` ... `EXEC` → `(nil)`, nothing happened | |
| 5 | Start again | |

```js
// transfer.js
import { WatchError } from 'redis';

/** Moves points if there are enough. Starts again when someone else changed the wallet. */
export async function transfer(pool, from, to, points) {
  for (let attempt = 1; attempt <= 5; attempt++) {
    try {
      return await pool.execute(async (client) => {
        await client.watch(from); // WATCH belongs to a connection, so this one is only ours
        if (Number(await client.get(from)) < points) {
          await client.unwatch();
          return false;
        }
        await client.multi().decrBy(from, points).incrBy(to, points).exec();
        return true;
      });
    } catch (err) {
      if (!(err instanceof WatchError)) throw err;
    }
  }
  throw new Error('Too many people at once. Try again.');
}
```

`pool` comes from `createClientPool()` of the same package.

### Common mistakes

- Expecting a rollback → check first, or use a Lua script
- `WATCH` on a connection that the whole app shares → other requests mix into your transaction
- Busy keys with `WATCH` → everyone keeps starting again. A Lua script does it in one go

________________________________________________________________________________

## Lua Scripts and Functions

**The problem:** "check something, then change something" needs two steps, and another client can slip in between.

**The idea:** send a small program. Redis runs it like **one command**, so nobody can come in between. The same transfer, without any retries:

```lua
-- transfer.lua
-- KEYS[1] from, KEYS[2] to, ARGV[1] points
local balance = tonumber(redis.call('GET', KEYS[1]) or '0')
if balance < tonumber(ARGV[1]) then
  return 0
end
redis.call('DECRBY', KEYS[1], ARGV[1])
redis.call('INCRBY', KEYS[2], ARGV[1])
return 1
```

```redis
> SET stock:42 1
OK
> EVAL "if tonumber(redis.call('GET', KEYS[1])) > 0 then return redis.call('DECR', KEYS[1]) else return -1 end" 1 stock:42
(integer) 0
> EVAL "if tonumber(redis.call('GET', KEYS[1])) > 0 then return redis.call('DECR', KEYS[1]) else return -1 end" 1 stock:42
(integer) -1
> EVAL "return 3.7" 0
(integer) 3
```

The last line is a famous surprise: numbers lose their decimals on the way back. Return text instead: `return tostring(3.7)`.

**Rules for good scripts:**

1. **Keep them short.** While a script runs, nobody else is served. After 5 seconds, other clients get a `BUSY` error.
2. **Name every key in `KEYS`,** never build a key inside the script. Cluster needs to know them.
3. **No undo here either.** If line 5 fails, line 4 has already happened. Check everything first, write last.
4. **`EVALSHA`** sends a short fingerprint instead of the whole script. Redis forgets scripts on a restart, so clients fall back to `EVAL`.

**Functions** (since 7.0) are the grown-up version: you load a library once, Redis stores and copies it like data, and you call it by name with `FCALL`.

| Choose | When |
|---|---|
| One command (`INCR`, `SET NX`, `LMOVE`) | It already does it. Always look first |
| `MULTI` | Several writes, no decision in between |
| **Lua script** | Read, decide, write |
| `WATCH` | The decision needs your own code or another system |

________________________________________________________________________________

## Pub/Sub and Key Events

**What it is:** a radio. Whoever is listening now hears the message. Nobody else ever will.

```redis
> PUBLISH chat:7 "hello"
(integer) 0
```

`0` means nobody was listening, and the message is gone. With two listeners (`SUBSCRIBE chat:7`) the answer is `2`.

- **At most once.** If a listener loses its connection for a second, it misses that second.
- **Good for** live updates between your servers, where a lost message doesn't matter because the truth is in the database ([Live Updates Across Servers](#live-updates-across-servers)).
- **Not for** orders, emails or anything that must happen. Use [Streams](#streams).
- **In a cluster,** every message goes to every server. Sharded pub/sub (`SSUBSCRIBE`, `SPUBLISH`, since 7.0) keeps it on one shard.

**Key events:** Redis can publish "key X expired". It's off by default, and you turn it on with `notify-keyspace-events`. It looks like a free alarm clock, but two things spoil it: the event comes when Redis **deletes** the key, which can be later than its expiry, and if nobody is listening it's lost. For alarms use [Delayed Jobs](#delayed-jobs).

________________________________________________________________________________

## Memory and Eviction

**The problem:** memory is full. What happens now? That depends on two settings, and both defaults are wrong for a cache.

| Setting | Default | For a cache |
|---|---|---|
| `maxmemory` | 0, no limit. Linux may kill Redis when the machine is full | Set it, and leave room: about 60 to 75% of the machine |
| `maxmemory-policy` | `noeviction`: new writes fail | `allkeys-lru` |

This is how "full" looks with the default policy. Reading still works:

```redis
> SET a 1
OK
> CONFIG SET maxmemory 1
OK
> SET b 1
(error) OOM command not allowed when used memory > 'maxmemory'.
> GET a
"1"
> CONFIG SET maxmemory 0
OK
```

**The policies:**

| Policy | Throws out | Use for |
|---|---|---|
| `noeviction` | Nothing, writes fail | Queues, locks, sessions: data that matters |
| **`allkeys-lru`** | What wasn't **used** for longest | Most caches |
| `allkeys-lfu` | What is used least **often** | A few items are popular for a long time |
| `allkeys-lrm` (8.6) | What wasn't **changed** for longest | Read-heavy caches |
| `volatile-lru`, `volatile-ttl` and others | Only keys that have an expiry | Mixed data. Better: two Redis servers |
| `allkeys-random` | Anything | All keys are equally popular |

LRU here is a good guess, not exact: Redis looks at 5 random keys and removes the oldest.

**Saving memory:** small collections are packed tightly, up to 512 fields in a hash or 128 members in a sorted set, with values up to 64 bytes. `OBJECT ENCODING key` shows `listpack` while it's packed. Many small hashes cost less than one key for each field.

### Common mistakes

- Cache and queue in one Redis with `allkeys-lru` → when memory is full, Redis throws away **jobs**. Use two servers
- `volatile-lru`, and no key has an expiry → there's nothing to remove, so writes fail
- Using 100% of the machine's memory → saving to disk needs extra memory while it runs

________________________________________________________________________________

## Persistence: RDB and AOF

**The problem:** memory is empty after a restart. How much can you afford to lose?

| | RDB (snapshot) | AOF (diary) |
|---|---|---|
| What it writes | A photo of all data, every few minutes | Every write, as it happens |
| You can lose | Minutes | About **1 second** (`appendfsync everysec`) |
| Restart | Fast | Slower, it repeats the diary |
| File | Small, good for backups | Bigger, cleaned up from time to time |
| Default | **On** (after 1 hour with 1 change, 5 minutes with 100, 1 minute with 10,000) | **Off** |

**What to choose:**

- **Cache only** → both off (`save ""`). Nothing to lose, and no cost.
- **Sessions, queues, counters** → both on. The diary loses little, the snapshot is your backup.
- **Data you can never lose** → keep it in your database, and only a copy here.

**How a snapshot works:** Redis makes a copy of itself (`fork`), and the copy writes the file. Memory is shared until something changes, so a busy server needs extra memory during the save. That's why `maxmemory` must leave room.

### Common mistakes

- "Redis is in memory, so a restart loses everything" → snapshots are on by default, you lose the last minutes
- A primary **without** persistence that restarts automatically → it comes back empty, and its replicas copy the emptiness. Turn off auto-restart, or turn on persistence

________________________________________________________________________________

## Replication and Failover

**The problem:** one server is one point of failure.

**How it works:** one **primary** takes the writes and sends them on to **replicas**. If the primary dies, a replica takes over.

**The important detail: it says OK before the replica has it.**

```mermaid
sequenceDiagram
    participant App
    participant P as Primary
    participant R as Replica
    App->>P: SET order:42 paid
    P-->>App: OK
    Note over P: crashes before sending it on
    Note over R: becomes the new primary
    App->>R: GET order:42
    R-->>App: (nil)
```

So a failover can lose the last writes, even though your app was told OK. `WAIT 1 100` waits up to 100 ms for one replica to confirm. It makes a loss less likely, but not impossible.

**Who decides that the primary is dead?**

| | What it is |
|---|---|
| **Sentinel** | At least **three** small watcher processes. Enough of them (the quorum) must agree that the primary is down, and a majority must elect who does the failover |
| **Cluster** | The servers watch each other |
| **A managed service** | Your cloud provider does it. Usually the best choice |

**Reading from replicas** spreads the load, but a replica can be a little behind. Don't read your own write from one.

### Common mistakes

- Two Sentinels → when one is gone there's no majority, and no failover. Use three
- A lock or a payment that depends on one Redis never losing a write → see [Pattern 07](./Pattern_07_Distributed_Lock.md)

________________________________________________________________________________

## Redis Cluster

**The problem:** the data doesn't fit on one machine, or one core can't handle all the writes.

**How it works:** there are **16,384 slots**. A key's slot comes from a checksum of its name, and every primary owns a share of the slots.

```text
CLUSTER KEYSLOT user:7:cart        → 5538
CLUSTER KEYSLOT user:7:orders      → 14003
CLUSTER KEYSLOT {user:7}:cart      → 2780
CLUSTER KEYSLOT {user:7}:orders    → 2780
```

**Hash tags:** only the part in `{...}` counts, so the last two keys share a slot. You need that, because a command with several keys works only when they're all in **one** slot:

```text
MSET user:7:cart a user:7:orders b       → CROSSSLOT Keys in request don't hash to the same slot
MSET {user:7}:cart a {user:7}:orders b   → OK
```

The same goes for `MULTI`, Lua scripts and `SINTER`.

**When a key has moved,** the server answers `MOVED` (it lives there now, remember it) or `ASK` (only this time, the slot is being moved). Client libraries handle both.

**Do you need it?** Try these first: an expiry on everything, a bigger machine, replicas for reads, one Redis for each purpose (cache, queue, sessions). One good server does a lot.

### Common mistakes

- `{shop}` in every key → everything lands in one slot, on one server
- Moving to Cluster late → multi-key commands break. If you might need it, use hash tags from the start

________________________________________________________________________________

# Part 3: Patterns

How the pieces solve real problems. The eight big ones have their own files. Six smaller ones are here.

## Which Pattern Do I Need?

| Problem | Pattern |
|---|---|
| The database gets the same reads all day | [01 Cache-Aside](./Pattern_01_Cache_Aside.md) |
| The cache shows old data after a change | [02 Invalidation & TTL](./Pattern_02_Invalidation_TTL.md) |
| Too many writes, or the cache must always be fresh | [03 Write-Through vs Write-Behind](./Pattern_03_Write_Through_Write_Behind.md) |
| Someone calls the API 1,000 times a second | [04 Rate Limiter](./Pattern_04_Rate_Limiter.md) |
| Users are signed out when the next server answers | [05 Session Store](./Pattern_05_Session_Store.md) |
| "You are number 1,204 of 2 million" | [06 Leaderboard](./Pattern_06_Leaderboard.md) |
| A nightly job runs on all five servers | [07 Distributed Lock](./Pattern_07_Distributed_Lock.md) |
| A popular key expires and the database falls over | [08 Cache Stampede](./Pattern_08_Cache_Stampede.md) |
| The user pressed "Pay" twice | [Idempotency Keys](#idempotency-keys) |
| Work that should happen in the background | [Job Queues](#job-queues) |
| "Remind me in 30 minutes" | [Delayed Jobs](#delayed-jobs) |
| How many people visited this week | [Counting and Unique Visitors](#counting-and-unique-visitors) |
| Drivers within 3 km | [Finding What's Nearby](#finding-whats-nearby) |
| Chat with several WebSocket servers | [Live Updates Across Servers](#live-updates-across-servers) |

________________________________________________________________________________

## Idempotency Keys

**The problem:** the user taps "Pay", the train enters a tunnel, the app tries again. Two requests arrive and only one order may be made.

**The idea:** the app makes a random key for each **intention** and sends the same key with every retry. The server remembers which keys it has seen, with their answers.

```js
// idempotency.js
/** Runs `work` once for each key. A repeated request gets the saved answer. */
export async function once(redis, key, work) {
  const name = `idem:${key}`;
  const first = await redis.set(name, 'working', {
    condition: 'NX',
    expiration: { type: 'EX', value: 60 },
  });

  if (!first) {
    const saved = await redis.get(name);
    if (!saved || saved === 'working') throw new Error('Still working on it.'); // HTTP 409
    return JSON.parse(saved);
  }

  try {
    const answer = await work();
    const oneDay = { type: 'EX', value: 24 * 60 * 60 };
    await redis.set(name, JSON.stringify(answer), { expiration: oneDay });
    return answer;
  } catch (err) {
    await redis.del(name); // nothing was done, so a retry may try again
    throw err;
  }
}
```

**`SET ... NX` is the heart of it:** of two requests at the same moment, exactly one gets `OK`.

**For money, Redis is only the first line.** It can lose a key in a failover, or the work can take longer than the 60 seconds. Put a **unique constraint** on the same key in your database. Redis answers the repeats quickly, and the database makes sure.

________________________________________________________________________________

## Job Queues

**The problem:** sending an email takes two seconds. The user shouldn't wait for it, and it must not get lost when a worker crashes.

```mermaid
flowchart LR
    API -->|XADD| S[(Stream: jobs)]
    S -->|XREADGROUP| W1[worker-1]
    S -->|XREADGROUP| W2[worker-2]
    W1 -->|done: XACK| S
    W2 -.->|crashed: XAUTOCLAIM by worker-1| S
    W1 -->|failed 5 times| D[(Stream: jobs:dead)]
```

```js
// queue.js
const STREAM = 'jobs';
const GROUP = 'workers';

export const addJob = (redis, type, data) =>
  redis.xAdd(STREAM, '*', { type, data: JSON.stringify(data) }, {
    TRIM: { strategy: 'MAXLEN', strategyModifier: '~', threshold: 100_000 },
  });

/**
 * `handle(type, data)` does the work.
 * `redis` must be a connection of its own, because reading waits.
 */
export async function createWorker(redis, name, handle, options = {}) {
  const { waitMs = 5_000, deadAfterMs = 60_000, maxTries = 5 } = options;

  await redis.xGroupCreate(STREAM, GROUP, '0', { MKSTREAM: true }).catch((err) => {
    if (!err.message.startsWith('BUSYGROUP')) throw err; // BUSYGROUP: it exists already
  });
  let cursor = '0-0';

  async function run({ id, message }) {
    try {
      await handle(message.type, JSON.parse(message.data));
      await redis.xAck(STREAM, GROUP, id);
    } catch (err) {
      // Not confirmed, so it comes back after `deadAfterMs`. After too many tries, put it aside.
      const [entry] = await redis.xPendingRange(STREAM, GROUP, id, id, 1);
      if (entry?.deliveriesCounter >= maxTries) {
        await redis
          .multi()
          .xAdd('jobs:dead', '*', { ...message, error: err.message })
          .xAck(STREAM, GROUP, id)
          .exec();
      }
    }
  }

  /** One round. Call it in a loop. */
  return async function next() {
    // 1. Jobs of workers that died
    const left = await redis.xAutoClaim(STREAM, GROUP, name, deadAfterMs, cursor, { COUNT: 10 });
    cursor = left.nextId;
    for (const job of left.messages) if (job) await run(job);

    // 2. New jobs, waiting a little if there are none
    const unread = { key: STREAM, id: '>' };
    const fresh = await redis.xReadGroup(GROUP, name, unread, { COUNT: 10, BLOCK: waitMs });
    for (const job of fresh?.[0]?.messages ?? []) await run(job);
  };
}
```

**What to remember:**

- **At least once.** A worker can finish the job and crash before `XACK`. Then it runs again, so a job must be safe to repeat.
- **`deadAfterMs` must be longer than your slowest job.** Otherwise a second worker starts a job that's still running.
- **In a real Node.js project, use BullMQ.** It gives you retries, delays, schedules and a dashboard, also on Redis. Build your own once, to understand it.
- **Set `maxmemory-policy noeviction`** on a Redis that holds jobs.

________________________________________________________________________________

## Delayed Jobs

**The problem:** "Cancel the order if it isn't paid in 30 minutes." A timer in your app dies with the app.

**The idea:** a sorted set where the score is the **time it's due**. Once a second, move everything that's due to the job queue.

```js
// delayed.js
import { randomUUID } from 'node:crypto';

const MOVE_DUE = `
local due = redis.call('ZRANGE', KEYS[1], '-inf', ARGV[1], 'BYSCORE', 'LIMIT', 0, 100)
for _, item in ipairs(due) do
  local job = cjson.decode(item)
  redis.call('XADD', KEYS[2], '*', 'type', job.type, 'data', job.data)
  redis.call('ZREM', KEYS[1], item)
end
return #due`;

/** The random ID keeps two identical jobs apart: a set holds each member only once. */
export const runLater = (redis, type, data, delayMs) =>
  redis.zAdd('delayed', {
    score: Date.now() + delayMs,
    value: JSON.stringify({ id: randomUUID(), type, data: JSON.stringify(data) }),
  });

/** Call it every second, on as many servers as you like. Returns how many it moved. */
export const moveDue = (redis) =>
  redis.eval(MOVE_DUE, { keys: ['delayed', 'jobs'], arguments: [String(Date.now())] });
```

**Why a script?** Reading the due jobs, adding them to the stream and removing them happens in one step. No job can be moved twice, and none is lost between the two.

**When it runs, check again.** The order may have been paid a second ago. The job asks the database before it cancels anything.

________________________________________________________________________________

## Counting and Unique Visitors

**Page views, for each day:**

```redis
> INCR views:home:2026-12-18
(integer) 1
> EXPIRE views:home:2026-12-18 7776000 NX
(integer) 1
> INCR views:home:2026-12-18
(integer) 2
> EXPIRE views:home:2026-12-18 7776000 NX
(integer) 0
```

A new key every day, kept for 90 days. `NX` sets the expiry only the first time.

**Different people, for each day and for the whole week:** days can be added together without counting anyone twice.

```redis
> PFADD people:mon "u1" "u2"
(integer) 1
> PFADD people:tue "u2" "u3"
(integer) 1
> PFCOUNT people:mon people:tue
(integer) 3
```

**Who came back?** One bit for each user, then `AND` the days:

```redis
> SETBIT active:mon 1 1
(integer) 0
> SETBIT active:mon 2 1
(integer) 0
> SETBIT active:tue 2 1
(integer) 0
> BITOP AND active:both active:mon active:tue
(integer) 1
> BITCOUNT active:both
(integer) 1
```

**Writing the counts to your database** in batches is [Pattern 03](./Pattern_03_Write_Through_Write_Behind.md).

________________________________________________________________________________

## Finding What's Nearby

**The problem:** "Show drivers within 3 km" while thousands of drivers move every few seconds.

```js
// nearby.js
const DRIVERS = 'drivers';
const SEEN = 'drivers:seen';

/** A driver's phone sends this every few seconds. */
export const driverMoved = (redis, id, { longitude, latitude }) =>
  redis.multi()
    .geoAdd(DRIVERS, { longitude, latitude, member: id })
    .zAdd(SEEN, { score: Date.now(), value: id })
    .exec();

/** The closest drivers, nearest first, with their distance in km. */
export const driversNear = (redis, place, km = 3, count = 10) =>
  redis.geoSearchWith(DRIVERS, place, { radius: km, unit: 'km' }, ['WITHDIST'], {
    SORT: 'ASC',
    COUNT: count,
  });

/** Every minute: forget drivers that went quiet. */
export async function dropQuiet(redis, quietMs = 60_000) {
  const gone = await redis.zRange(SEEN, '-inf', Date.now() - quietMs, { BY: 'SCORE' });
  if (gone.length) await redis.multi().zRem(DRIVERS, gone).zRem(SEEN, gone).exec();
  return gone.length;
}
```

**Why a second sorted set?** Members of a geo key can't expire one by one. So you note when you last saw each driver, and clean up yourself. Geo data is a sorted set inside, so `ZREM` works on it.

**When it isn't enough:** delivery zones, shapes, "inside this area" → PostGIS.

________________________________________________________________________________

## Live Updates Across Servers

**The problem:** Asha is connected to server 1, Ravi to server 2. Asha writes a message, and server 1 doesn't know Ravi's browser.

```mermaid
flowchart LR
    A[Asha] --> S1[Server 1]
    S1 -->|PUBLISH room:7| R((Redis))
    R -->|message| S1
    R -->|message| S2[Server 2]
    S2 --> B[Ravi]
```

```js
// rooms.js
/** Every app server runs this. A message from one server reaches the browsers on all. */
export async function createRooms(redis) {
  const rooms = new Map(); // channel -> browsers connected to THIS server
  const subscriber = redis.duplicate(); // listening needs its own connection
  subscriber.on('error', (err) => console.error('redis', err.message));
  await subscriber.connect();

  const deliver = (text, channel) => {
    for (const browser of rooms.get(channel) ?? []) browser.send(text);
  };

  return {
    async join(room, browser) {
      const channel = `room:${room}`;
      if (!rooms.has(channel)) {
        rooms.set(channel, new Set());
        await subscriber.subscribe(channel, deliver);
      }
      rooms.get(channel).add(browser);
    },
    async leave(room, browser) {
      const channel = `room:${room}`;
      rooms.get(channel)?.delete(browser);
      if (rooms.get(channel)?.size === 0) {
        rooms.delete(channel);
        await subscriber.unsubscribe(channel);
      }
    },
    say: (room, message) => redis.publish(`room:${room}`, JSON.stringify(message)),
    close: () => subscriber.close(),
  };
}
```

**Messages can get lost** when a connection drops for a moment. So save the message in the database first, then publish it. When a browser reconnects, it loads what it missed from the API.

________________________________________________________________________________

# Part 4: Running It for Real

Connections, failure, safety, and what to watch.

## The Node.js Client Done Right

```js
// client.js
import { createClient } from 'redis';

export const redis = createClient({
  url: process.env.REDIS_URL ?? 'redis://localhost:6379', // rediss:// with TLS
  disableOfflineQueue: true, // while disconnected, fail at once instead of waiting
  socket: {
    connectTimeout: 2_000,
    reconnectStrategy: (tries) => Math.min(tries * 100, 3_000) + Math.random() * 200,
  },
});

// Without this line, an error stops the app.
redis.on('error', (err) => console.error('redis', err.message));
await redis.connect();
process.once('SIGTERM', () => redis.close());
```

| Rule | Why |
|---|---|
| **One shared connection** for normal commands | Redis runs them one by one anyway, and the client packs them together |
| **Its own connection** for subscribing, waiting reads (`BLMOVE`, `XREADGROUP` with `BLOCK`) and `WATCH` | They keep the connection busy, or change its state. Use `redis.duplicate()` or a pool |
| **Always an `error` listener** | Otherwise a short network problem ends the process |
| **Decide about the offline queue** | By default, commands wait while disconnected. Then a write can arrive minutes late, or twice |
| **Your own time limit** | The client's 5-second limit covers commands that are waiting to be sent, not ones Redis already has |

**`redis` or `ioredis`?** New project: `redis`, the official one. `ioredis` still works and some libraries need it (BullMQ, for example), but it only gets basic care now.

### Common mistakes

- `createClient()` inside a request handler → a new connection for every request, until Redis refuses more (10,000 by default)
- Passing numbers where text is expected → `redis.hSet('user:7', { age: 30 })` is fine, but `redis.get(42)` throws. Keys are text

________________________________________________________________________________

## Redis with Spring Boot

Add `spring-boot-starter-data-redis` and `spring-boot-starter-cache`. The client underneath is Lettuce.

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.password=${REDIS_PASSWORD:}
spring.cache.type=redis
spring.cache.redis.time-to-live=10m
```

**Caching with annotations** is cache-aside without the code. Put `@EnableCaching` on a configuration class once, then:

```java
@Service
public class ProductService {

    @Cacheable(cacheNames = "products", key = "#id")
    public Product find(long id) {          // runs only when the cache has no answer
        return repository.findById(id).orElseThrow();
    }

    @CacheEvict(cacheNames = "products", key = "#product.id")
    public Product save(Product product) {  // removes the old answer after saving
        return repository.save(product);
    }
}
```

**Everything else** goes through `StringRedisTemplate`:

```java
// SET lock:report <owner> NX EX 30
Boolean first = redis.opsForValue().setIfAbsent("lock:report", owner, Duration.ofSeconds(30));
// INCR visits
Long count = redis.opsForValue().increment("visits");
// ZINCRBY board 25 asha
redis.opsForZSet().incrementScore("board", "asha", 25);
```

This section follows the Spring Boot docs. I haven't run it here.

### Common mistakes

- `@Cacheable` on a method called from **the same class** → it does nothing. The call must come from outside, through Spring's proxy
- No `time-to-live` → entries live forever
- `SerializationException` → by default Spring saves Java objects as bytes, so `Product` must be `Serializable`. Or set a JSON serializer in a `RedisCacheConfiguration` bean
- `@Cacheable(sync = true)` is missing on a popular key → many threads load it at once ([Pattern 08](./Pattern_08_Cache_Stampede.md))

________________________________________________________________________________

## When Redis Is Down

**The problem:** it will happen: an update, a network problem, a full disk. Decide **before** that what each feature does without Redis.

| Feature | Without Redis | Watch out |
|---|---|---|
| **Cache** | Ask the database | The database now gets **all** the traffic. Limit how many queries run at once |
| **Rate limit** on normal pages | Let people through | |
| **Rate limit** on login and codes | Refuse, or use a small limit in memory | Letting everyone through helps attackers |
| **Sessions** | Nobody is signed in | That's why sessions get replicas and persistence |
| **Lock** | Don't start the job | |
| **Queue** | Save the job in the database, add it later | The outbox idea |

**A cache must never make a page slower than no cache.** Put a short time limit on it:

```js
// orNull.js
/** For caches: an error, or no answer in 50 ms, counts as "not in the cache". */
export async function orNull(promise, ms = 50) {
  let timer;
  const tooLate = new Promise((resolve) => {
    timer = setTimeout(resolve, ms, null);
  });
  try {
    return await Promise.race([promise, tooLate]);
  } catch {
    return null;
  } finally {
    clearTimeout(timer);
  }
}
```

Use it like this: `const hit = await orNull(redis.get(key))`.

**Try it out.** Stop Redis on your laptop and click through your app. You'll find the one place that forgot.

________________________________________________________________________________

## Big Keys and Hot Keys

**Big key:** one value that's far too large, such as a list with a million items or a 20 MB JSON. It blocks everyone when it's read or deleted, and in a cluster it can't be split.

**Hot key:** one key that gets most of the traffic, such as the home page or today's match. All of it lands on one server, and more servers don't help.

| | Find it | Fix it |
|---|---|---|
| **Big** | `redis-cli --bigkeys`, `--memkeys`, `MEMORY USAGE key` | Split it (`cart:7:page:1`), keep only what you need, delete with `UNLINK` |
| **Hot** | `redis-cli --hotkeys` (needs an LFU policy), `HOTKEYS` in 8.6 | Keep it in the app's memory for 1 to 5 seconds, or store copies (`home:1` to `home:10`) and read a random one |

**Client-side caching** does the first fix properly: the app keeps the value, and Redis tells it when the key changes (`CLIENT TRACKING`, available in the Node.js client as `clientSideCache`).

________________________________________________________________________________

## Security

**The problem:** Redis trusts whoever can reach it. An open Redis on the internet is found by bots within hours, and then your data is gone or your server works for someone else.

1. **Never on the internet.** Private network only, and a firewall rule.
2. **A password, better a user for each app,** with only the rights it needs:

```redis
> ACL SETUSER shop on >a-long-password ~shop:* +@read +@write -@dangerous
OK
> ACL DRYRUN shop GET shop:1
OK
> ACL DRYRUN shop GET other:1
"User shop has no permissions to access the 'other:1' key"
> ACL DRYRUN shop FLUSHALL
"User shop has no permissions to run the 'flushall' command"
> ACL DELUSER shop
(integer) 1
```

   `~shop:*` are the keys it may touch, `+@read` the commands. Add `&room:*` if it needs pub/sub channels.

3. **TLS** (`rediss://`) whenever the connection leaves the machine.
4. **Never build a key or a script from what the user typed** without checking it. Pass values as arguments.
5. **Think about what you cache.** Personal data in Redis is still personal data: give it an expiry, and delete it with the account.

________________________________________________________________________________

## Monitoring

`INFO` shows everything. These are the numbers that matter:

| Number | Tells you | Worry when |
|---|---|---|
| `used_memory` against `maxmemory` | How full it is | Over 80% |
| `evicted_keys` | Keys thrown out to make room | It rises on a Redis that isn't a cache |
| `keyspace_hits` / `keyspace_misses` | **Hit rate** = hits / (hits + misses) | It drops suddenly |
| `connected_clients` | Open connections | It only ever goes up: somebody doesn't close them |
| `rejected_connections` | Over the limit | Above 0 |
| `latest_fork_usec` | How long Redis froze to start a save | Over some 100,000 (0.1 s) |
| `master_link_status` | Is the replica connected? | `down` |
| Slow log | Commands over 10 ms | Any |

**In your app,** measure the time of Redis calls as well. Redis only sees its own part, not the network and not your queue.

### Common mistakes

- "90% hit rate, great" → a cache for data nobody needs also has a good hit rate. Ask whether the **database** got quieter
- Only looking at averages → look at the slowest 1% (p99). One slow command hides in an average

________________________________________________________________________________

## Production Checklist

- [ ] `maxmemory` is set, with room to spare
- [ ] The policy fits: `allkeys-lru` for a cache, `noeviction` for queues, locks and sessions
- [ ] Cache and important data are on different Redis servers
- [ ] Every cache key has an expiry, with a random part
- [ ] Persistence matches what you can afford to lose
- [ ] There's a replica and automatic failover, or a managed service that does it
- [ ] Not reachable from the internet, a user with limited rights, TLS
- [ ] No `KEYS`, no `MONITOR`, no unlimited `HGETALL` or `SMEMBERS` in the code
- [ ] Every Redis call has a time limit, and every feature knows what to do without Redis
- [ ] Alarms on memory, evictions, connections and the slow log
- [ ] You've stopped Redis once on purpose, and the app survived

________________________________________________________________________________

# Part 5: Revision Sheet

Fast lookup for the day before an interview.

## Which Command Do I Need?

| If you want... | Use |
|---|---|
| A value that disappears by itself | `SET key value EX 60` |
| The first one to win | `SET key value NX EX 30` |
| A counter without lost updates | `INCR` |
| To read a value only once | `GETDEL` |
| To extend a session while reading it | `GETEX key EX 1800` |
| To change one field of an object | `HSET`, `HINCRBY` |
| The latest 100 | `LPUSH` + `LTRIM` |
| To take a job without losing it | `LMOVE`, or a stream with `XREADGROUP` |
| To confirm a job / rescue a dead worker's job | `XACK` / `XAUTOCLAIM` |
| Something unique / in common | `SADD` / `SINTER` |
| Top 10 / my rank | `ZRANGE key 0 9 REV` / `ZREVRANK` |
| Everything older than X | `ZRANGE key -inf X BYSCORE` |
| Roughly how many different | `PFADD`, `PFCOUNT` |
| What's nearby | `GEOSEARCH` |
| To find keys safely | `SCAN` |
| To delete something huge | `UNLINK` |
| Read, decide and write in one step | A Lua script with `EVAL` |
| Only to release **my** lock | A Lua script, or `DELEX key IFEQ value` (8.4) |

________________________________________________________________________________

## Numbers to Remember

| What | Number |
|---|---|
| Default port | 6379, Sentinel 26379 |
| Speed on one laptop, single commands | about 100,000 a second |
| The same with groups of 50 | over a million a second |
| Largest string | 512 MB |
| HyperLogLog | at most 12 KB, about 0.8% wrong |
| Exact whole numbers in a score | up to 2^53 |
| Cluster slots | **16,384** |
| Databases | 16, only number 0 in a cluster |
| Connections | 10,000 by default |
| Slow log | commands over 10 ms, the last 128 |
| A script counts as too long after | 5 seconds |
| Expiry check | 10 times a second, 20 random keys |
| AOF `everysec` can lose | about 1 second |
| Sentinels you need | at least 3 |
| Small hash stays packed up to | 512 fields, 64 bytes each |

________________________________________________________________________________

## Commonly Confused Pairs

| Pair | The difference |
|---|---|
| **Expiry vs eviction** | You decided when it ends / Redis needed the room |
| **LRU vs LFU** | Not used for longest / used least often |
| **`DEL` vs `UNLINK`** | Frees memory now, blocks / frees it in the background |
| **`KEYS` vs `SCAN`** | All at once, blocks / a few at a time |
| **Pipeline vs `MULTI`** | Saves trips / nothing in between |
| **`MULTI` vs Lua** | No decisions in between / read, decide, write |
| **Pub/Sub vs stream** | Only who listens now / stays until read |
| **List vs stream** | Gone when taken / remembered until confirmed |
| **RDB vs AOF** | Photo every few minutes / diary of every write |
| **Sentinel vs Cluster** | One set of data, automatic failover / data spread over many servers |
| **`MOVED` vs `ASK`** | For good / only this once |
| **Cache-aside vs write-through** | The app fills it when reading / filled at every write |
| **Fail open vs fail closed** | Let it through without Redis / refuse |

________________________________________________________________________________

## Interview Questions

Answer aloud first, then open the answer. Each pattern file has its own questions too.

**1. Why is Redis fast, if it has only one thread?**

<details>
<summary>Show answer</summary>

Everything is in memory, and the data structures are simple and made for their commands. One thread means no locks and no switching between threads. The network is the bottleneck, not the processor, and since 6.0 extra threads can help with the network part. The price: one slow command blocks everyone.

Review: [One Command at a Time](#one-command-at-a-time)

</details>

**2. `INCR` and "GET, add 1, SET": what's the difference?**

<details>
<summary>Show answer</summary>

`INCR` is one step inside Redis. The other is three steps, and two servers can both read 5 and both write 6, so one update is lost. For more complex rules, a Lua script makes several steps atomic.

Review: [Strings](#strings)

</details>

**3. What happens when memory is full?**

<details>
<summary>Show answer</summary>

It depends on `maxmemory-policy`. With the default `noeviction`, writes fail with an OOM error and reads still work. With `allkeys-lru`, Redis removes the keys that weren't used for longest. With a `volatile-` policy only keys with an expiry can go, and if there are none, writes fail again.

Review: [Memory and Eviction](#memory-and-eviction)

</details>

**4. Can Redis lose data that it confirmed?**

<details>
<summary>Show answer</summary>

Yes, in two ways. After a crash it loads the last snapshot (minutes old) or the append-only file (about a second old). And replication is asynchronous: if the primary dies before it sent a write to the replica, the new primary doesn't have it. `WAIT` lowers the risk but doesn't remove it.

Review: [Replication and Failover](#replication-and-failover)

</details>

**5. Does `MULTI` work like a database transaction?**

<details>
<summary>Show answer</summary>

Only partly. The commands run together with nothing in between. But if one fails, the others still happen: there's no rollback. And you can't use a result inside, because answers come after `EXEC`. `WATCH` adds "only if nothing changed", and Lua adds decisions.

Review: [Transactions: MULTI, EXEC and WATCH](#transactions-multi-exec-and-watch)

</details>

**6. List, pub/sub or stream for a job queue?**

<details>
<summary>Show answer</summary>

A stream. Entries stay until they're trimmed, a group shares them between workers, and unfinished ones can be taken over with `XAUTOCLAIM`. A list works for simple cases with `LMOVE`. Pub/sub is wrong: if no worker is listening, the job is gone.

Review: [Streams](#streams)

</details>

**7. Two keys work together in a Lua script. It worked on one server and fails in the cluster. Why?**

<details>
<summary>Show answer</summary>

The keys are in different slots, so you get `CROSSSLOT`. Give them the same hash tag: `{user:7}:cart` and `{user:7}:orders` land in one slot. But don't use one tag for everything, or all data lands on one server.

Review: [Redis Cluster](#redis-cluster)

</details>

**8. How would you count unique visitors a day for 50 million users?**

<details>
<summary>Show answer</summary>

If "about" is enough: a HyperLogLog for each day, at most 12 KB, wrong by about 0.8%, and days can be merged into weeks. If you must know **who**, and IDs are whole numbers: a bitmap, about 6 MB a day. A set would be gigabytes.

Review: [Counting and Unique Visitors](#counting-and-unique-visitors)

</details>

**9. Redis goes down at noon. What happens to your app?**

<details>
<summary>Show answer</summary>

Good answer: each feature was decided before. The cache falls back to the database, with a limit on parallel queries so it survives the extra load. Limits on normal pages let people through, on login they refuse. Jobs are kept in the database and added later. Every Redis call has a short time limit, so pages don't hang.

Review: [When Redis Is Down](#when-redis-is-down)

</details>

**10. How do you run something in 30 minutes, safely?**

<details>
<summary>Show answer</summary>

A sorted set with the due time as the score. Every second, a Lua script moves due items to a job stream in one step. The job checks the database again before it acts. Expiry events aren't safe for this: they can come late or get lost.

Review: [Delayed Jobs](#delayed-jobs)

</details>

**11. One key gets 40% of all traffic. You add servers and nothing improves. Why, and what now?**

<details>
<summary>Show answer</summary>

A key lives on one server, so the others can't help. Keep the value in the app's own memory for a few seconds, use client-side caching, or store several copies under different names and read a random one.

Review: [Big Keys and Hot Keys](#big-keys-and-hot-keys)

</details>

**12. The user taps "Pay" twice. How do you make one order?**

<details>
<summary>Show answer</summary>

The app sends the same idempotency key with both requests. `SET idem:<key> working NX EX 60` lets only the first one in. Its answer is saved under the key, and the second request gets it. A unique constraint in the database is the final guarantee, because Redis can lose a key.

Review: [Idempotency Keys](#idempotency-keys)

</details>

________________________________________________________________________________

**Sources** (read in December 2026): [Redis documentation](https://redis.io/docs/latest/) · [Commands](https://redis.io/docs/latest/commands/) · [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) · [Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) · [Node.js client](https://github.com/redis/node-redis) · [Spring Boot: Redis](https://docs.spring.io/spring-boot/reference/data/nosql.html)
