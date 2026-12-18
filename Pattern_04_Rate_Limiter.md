# Pattern 04 - Rate Limiter

**Problem it solves:** one user, one bug or one attacker sends thousands of requests and slows everyone down. A rate limiter says "100 a minute for each user" and means it, on all your servers together.

**Why Redis?** A counter in one server's memory only sees its own requests. With five servers, "100 a minute" becomes 500. Redis gives all servers one shared counter.

---

## Architecture

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Any of your servers
    participant R as Redis

    C->>A: GET /products
    A->>R: count this request for user 7 (one script)
    alt Under the limit
        R-->>A: ok, 12 left
        A-->>C: 200
    else Over the limit
        R-->>A: no, try again in 8 seconds
        A-->>C: 429 Too Many Requests, Retry-After: 8
    end
```

**Four algorithms.** They differ in what happens at the edges:

| | Idea | Memory for each user | Weak point |
|---|---|---|---|
| **Fixed window** | Count in each clock minute | One number | Twice the limit at the border |
| **Sliding log** | Remember the time of every request | One entry for each request | Memory, with large limits |
| **Sliding counter** | Two windows, the older one fades out | Two numbers | A good guess, not exact |
| **Token bucket** | A bucket fills slowly, each request takes a token | Two numbers | Two settings to explain |

---

## 1. Fixed window

```js
// fixedWindow.js
const COUNT = `
local count = redis.call('INCR', KEYS[1])
if count == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
return count`;

export async function fixedWindow(redis, who, { limit = 100, seconds = 60 } = {}) {
  const now = Math.floor(Date.now() / 1000);
  const key = `rl:${who}:${Math.floor(now / seconds)}`; // a new key for each window
  const count = await redis.eval(COUNT, { keys: [key], arguments: [String(seconds)] });
  return { ok: count <= limit, retryAfter: seconds - (now % seconds) };
}
```

**The weak point:** 100 requests at 10:00:59 and 100 more at 10:01:00. Both windows are fine, and you got 200 in one second.

---

## 2. Sliding log

A sorted set with the time of each request. Old ones fall out, the rest is counted. Exact.

```js
// slidingLog.js
import { randomUUID } from 'node:crypto';

const ALLOW = `
local time = redis.call('TIME')
local now = time[1] * 1000 + math.floor(time[2] / 1000)
local window = tonumber(ARGV[1])
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', now - window)
if redis.call('ZCARD', KEYS[1]) >= tonumber(ARGV[2]) then
  local oldest = redis.call('ZRANGE', KEYS[1], 0, 0, 'WITHSCORES')[2]
  return tonumber(oldest) + window - now
end
redis.call('ZADD', KEYS[1], now, ARGV[3])
redis.call('PEXPIRE', KEYS[1], window)
return 0`;

export async function slidingLog(redis, who, { limit = 5, seconds = 60 } = {}) {
  const waitMs = await redis.eval(ALLOW, {
    keys: [`rl:log:${who}`],
    arguments: [String(seconds * 1000), String(limit), randomUUID()],
  });
  return { ok: waitMs === 0, retryAfter: waitMs / 1000 };
}
```

Good for small, strict limits: "5 login tries in 15 minutes". Bad for "10,000 an hour", because it stores 10,000 entries for each user.

---

## 3. Sliding counter

Keep the count of this window and of the one before. A quarter into the new minute, three quarters of the last minute still count:

```text
last minute: 80 requests, this minute: 30 so far, 15 seconds in
80 x 0.75 + 30 = 90   → under 100, let it through
```

```js
// slidingCounter.js
const ALLOW = `
local before = tonumber(redis.call('GET', KEYS[2]) or '0')
local current = tonumber(redis.call('GET', KEYS[1]) or '0')
if before * tonumber(ARGV[2]) + current >= tonumber(ARGV[1]) then return 0 end
redis.call('INCR', KEYS[1])
redis.call('EXPIRE', KEYS[1], ARGV[3])
return 1`;

export async function slidingCounter(redis, who, { limit = 100, seconds = 60 } = {}) {
  const now = Date.now() / 1000;
  const window = Math.floor(now / seconds);
  const left = 1 - (now % seconds) / seconds; // how much of the last window still counts
  const ok = await redis.eval(ALLOW, {
    keys: [`rl:{${who}}:${window}`, `rl:{${who}}:${window - 1}`],
    arguments: [String(limit), String(left), String(seconds * 2)],
  });
  return { ok: ok === 1, retryAfter: ok === 1 ? 0 : 1 };
}
```

**My default for APIs:** two small numbers, and no double limit at the border. The `{...}` keeps both keys in one slot on a cluster.

---

## 4. Token bucket

A bucket holds 20 tokens and gets 5 new ones each second. A request takes one. So a short burst of 20 is fine, but over time nobody gets more than 5 a second.

```js
// tokenBucket.js
const TAKE = `
local rate, size = tonumber(ARGV[1]), tonumber(ARGV[2])
local time = redis.call('TIME')
local now = time[1] + time[2] / 1000000
local saved = redis.call('HMGET', KEYS[1], 'tokens', 'at')
local passed = now - (tonumber(saved[2]) or now)
local tokens = math.min(size, (tonumber(saved[1]) or size) + passed * rate)
local wait = 0
if tokens >= 1 then tokens = tokens - 1 else wait = (1 - tokens) / rate end
redis.call('HSET', KEYS[1], 'tokens', tostring(tokens), 'at', string.format('%.6f', now))
redis.call('EXPIRE', KEYS[1], math.ceil(size / rate) + 1)
return tostring(wait)`;

export async function tokenBucket(redis, who, { perSecond = 5, burst = 20 } = {}) {
  const answer = await redis.eval(TAKE, {
    keys: [`rl:bucket:${who}`],
    arguments: [String(perSecond), String(burst)],
  });
  const wait = Number(answer);
  return { ok: wait === 0, retryAfter: wait };
}
```

Good when bursts are normal: a page that loads 15 things at once, or calling someone else's API that has its own limit.

---

## Using it

```js
// middleware.js
/** For Express. `check` is one of the four functions above. */
export const limit = (redis, check, options) => async (req, res, next) => {
  let result;
  try {
    result = await check(redis, req.user?.id ?? req.ip, options);
  } catch {
    return next(); // Redis is down: let people through
  }
  if (result.ok) return next();
  res.set('Retry-After', String(Math.ceil(result.retryAfter)));
  return res.status(429).json({ error: 'Too many requests. Please wait a moment.' });
};
```

---

## Core design decisions

**Limit whom?** Signed-in users by their ID. Others by IP address, with a higher limit: a whole office or a mobile network can share one address. For login, limit **both** the address and the account name.

**Which limit?** Look at what real users do, then take about three times that. And give expensive things their own limit: search, export, sending codes.

**Redis down: let people through or refuse?** For normal pages, let them through: a limiter should never be the reason the site is down. For login and one-time codes, refuse, or use a small limit in memory.

**Use Redis's clock.** Your servers' clocks differ by some milliseconds or more. The scripts with short windows ask Redis for the time (`TIME`), so there's one clock for all.

**Tell the client.** `429` with `Retry-After`. A good client waits, a bad one at least gets no data.

**Redis 8.8 has a fixed window built in:** `INCREX rl:7 UBOUND 100 EX 60 ENX` counts up to 100, and sets the expiry only the first time. When the answer says it added 0, the limit is reached.

---

## The classic bug (this is the real interview question)

```js
const count = await redis.incr(key);
if (count === 1) await redis.expire(key, 60);
```

It looks right and works in every test. Then the server restarts **between the two lines**. The key has no expiry, the counter never goes back to zero, and this user is blocked **forever**.

**The fix:** both in one script, as above. The same kind of bug: "read the count, compare, then add". Two requests read 99 at the same moment, and both get through.

---

## Which one should I choose?

| Situation | Choose |
|---|---|
| A first version, or rough protection | Fixed window |
| Login, codes, anything strict and small | Sliding log |
| A normal API limit | Sliding counter |
| Bursts are fine, the average counts | Token bucket |
| You call a partner's API with a limit | Token bucket, and wait instead of refusing |

---

## Interview Helper

**Q: Design a rate limiter for an API on 10 servers.**
One shared counter in Redis, checked in one script so that parallel requests can't slip through. Sliding counter as the algorithm, the user ID as the key, `429` with `Retry-After`. If Redis is down, normal pages let people through.

**Q: What's wrong with a fixed window?**
At the border between two windows, a user can get twice the limit within a second. The sliding counter fixes that for the price of one more number.

**Q: Why a Lua script and not `MULTI`?**
Because there's a decision in the middle: read, compare, then count or refuse. In `MULTI` the answers only come at the end.

**Q: Token bucket or leaky bucket?**
A token bucket lets a short burst through and limits the average. A leaky bucket sends everything out at an even speed, so it's a queue. Use the first for your own API, the second to protect something that can't take bursts.

**Q: How much memory for a million users?**
A fixed window or sliding counter: one or two small keys each, so some hundred MB at the worst, and only for users active in the last minutes. A sliding log with a limit of 100 can need a hundred times more.

**Q: One check for each request: isn't Redis too slow for that?**
It costs one round trip, less than a millisecond in the same data centre. If that's too much, count in memory and sync to Redis every second. Then the limit is a little soft.
