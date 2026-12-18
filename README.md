# Redis design patterns

Complete Redis notes and eight design patterns for backend systems. Each pattern pairs a Redis technique with the system design problem it solves.

## Start here

**[Redis: Complete Study Notes](./study-guide.md)** - every data type, how Redis works inside, six smaller patterns (idempotency, job queues, delayed jobs, counting, nearby places, live updates), running it in production, and a revision sheet with interview questions.

## Patterns

| # | Pattern | Problem it solves |
|---|---------|--------------------|
| 01 | [Cache-Aside](./Pattern_01_Cache_Aside.md) | Reduce DB load on hot reads by caching on-demand, with safe invalidation on writes. |
| 02 | [Invalidation & TTL Strategy](./Pattern_02_Invalidation_TTL.md) | Balance data freshness vs cache hit rate; avoid serving stale data indefinitely. |
| 03 | [Write-Through vs Write-Behind](./Pattern_03_Write_Through_Write_Behind.md) | Keep cache and DB consistent on writes without sacrificing read/write latency. |
| 04 | [Rate Limiter](./Pattern_04_Rate_Limiter.md) | Protect an API from abuse using fixed window, sliding window, and token bucket algorithms. |
| 05 | [Distributed Session Store](./Pattern_05_Session_Store.md) | Share session state across multiple server instances without sticky sessions. |
| 06 | [Leaderboard (Sorted Sets)](./Pattern_06_Leaderboard.md) | Maintain and query real-time rankings at scale using ZSETs. |
| 07 | [Distributed Lock](./Pattern_07_Distributed_Lock.md) | Prevent race conditions across multiple processes/instances acting on the same resource. |
| 08 | [Cache Stampede Prevention](./Pattern_08_Cache_Stampede.md) | Stop a thundering herd of requests from hammering the DB when a hot key expires. |

Every file has the same parts: the problem, a diagram, the design decisions, the classic race or trap, a comparison table and interview questions. Patterns 02 to 08 also have complete code.

## Try it yourself

```bash
docker run -d --name redis -p 127.0.0.1:6379:6379 redis:8
docker exec -it redis redis-cli
```

Lines that start with `>` in the notes are commands you can type. Code blocks that start with a file name, like `// lock.js`, are complete files for Node.js 20 or later with the official [`redis`](https://github.com/redis/node-redis) package (version 6).

## How it was tested

Every command block was replayed on Redis 7.4 and its output compared. The JavaScript ran against the same Redis through a small stand-in for the `redis` package with the same method names, including the crashes and races described in the text. The SQL ran on PostgreSQL 17. Features marked 8.x come from the official docs.
