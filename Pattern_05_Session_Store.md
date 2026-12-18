# Pattern 05 - Distributed Session Store

**Problem it solves:** the user signs in on server 1. The next request goes to server 2, which doesn't know them. With sessions in Redis, every server knows every user, and any server can stop at any time.

---

## Architecture

```mermaid
sequenceDiagram
    participant B as Browser
    participant S1 as Server 1
    participant S2 as Server 2
    participant R as Redis

    B->>S1: sign in
    S1->>R: save session, ends in 30 minutes
    S1-->>B: cookie with a random ID

    B->>S2: next page, with the cookie
    S2->>R: read session, 30 more minutes
    R-->>S2: user 7
    S2-->>B: page for user 7
```

**The other ways, and why they're worse:**

| Way | Problem |
|---|---|
| Sessions in the server's memory | Every restart and every deploy signs everybody out |
| Sticky sessions (the load balancer always picks the same server) | That server stops, and its users are signed out. The load is uneven |
| A table in the database | Works! But it's a read **and** a write for every request. Fine for a small app |
| **Redis** | One more system to run |

---

## The code

```js
// sessions.js
import { createHash, randomBytes } from 'node:crypto';

const IDLE = 30 * 60; // ends after 30 minutes without a request
const LONGEST = 12 * 60 * 60; // and after 12 hours in any case

// Redis only sees a fingerprint of the ID. Whoever reads Redis still can't sign in.
const keyOf = (id) => `session:${createHash('sha256').update(id).digest('hex')}`;
const listOf = (userId) => `user:${userId}:sessions`;

/** Call it at EVERY sign-in, so there's always a new ID. Returns the value for the cookie. */
export async function startSession(redis, userId, device) {
  const id = randomBytes(32).toString('base64url');
  const key = keyOf(id);
  await redis
    .multi()
    .hSet(key, { userId: String(userId), device, startedAt: String(Date.now()) })
    .expire(key, IDLE)
    .sAdd(listOf(userId), key)
    .expire(listOf(userId), LONGEST)
    .exec();
  return id;
}

/** The session, or null. Every request gives it another 30 minutes. */
export async function readSession(redis, id) {
  const key = keyOf(id);
  const session = await redis.hGetAll(key);
  if (!session.userId) return null;
  if (Date.now() - Number(session.startedAt) > LONGEST * 1000) {
    await redis.del(key);
    return null;
  }
  await redis.expire(key, IDLE);
  return session;
}

export async function endSession(redis, id) {
  const key = keyOf(id);
  const userId = await redis.hGet(key, 'userId');
  await redis.del(key);
  if (userId) await redis.sRem(listOf(userId), key);
}

/** "Sign out everywhere", and after every password change. */
export async function endAllSessions(redis, userId) {
  const keys = await redis.sMembers(listOf(userId));
  await redis.del([...keys, listOf(userId)]);
}

/** For the "Your devices" page. Also cleans up sessions that ended by themselves. */
export async function listSessions(redis, userId) {
  const open = [];
  for (const key of await redis.sMembers(listOf(userId))) {
    const session = await redis.hGetAll(key);
    if (session.userId) open.push({ device: session.device, startedAt: new Date(Number(session.startedAt)) });
    else await redis.sRem(listOf(userId), key);
  }
  return open;
}
```

**The cookie:**

```js
res.cookie('sid', id, {
  httpOnly: true, // JavaScript on the page can't read it
  secure: true, // only over HTTPS
  sameSite: 'lax', // other sites can't send it along with a form
});
```

---

## Core design decisions

**Two ends, not one.** 30 minutes without a request protects a forgotten computer. 12 hours in any case protects against a stolen cookie that's kept alive forever.

**The ID is random and long.** 32 random bytes can't be guessed. Never use a user ID, a number that counts up, or the time.

**A new ID at every sign-in.** Otherwise an attacker can give you a link with **their** session ID, wait until you sign in, and use it too. This is called session fixation.

**A list of sessions for each user.** Without it, you can't find them, and "sign out everywhere" is impossible.

**Keep it small.** User ID, device, start time. Not the profile, not the cart. It's read with every request.

**This Redis isn't a cache.** If it throws out keys, people are signed out. So: `maxmemory-policy noeviction`, persistence on, and a replica. Keep it apart from your page cache.

---

## The classic question: session or JWT?

A JWT is a signed note that says "this is user 7, until 10:30". The server checks the signature and needs no storage.

| | Session in Redis | JWT |
|---|---|---|
| Sign out now | **Yes**, delete it | No, it's valid until it ends |
| Block a user at once | **Yes** | Only with a list of blocked tokens, and then you need storage again |
| A lookup for each request | Yes, under a millisecond | No |
| Rights changed | Seen with the next request | Seen in the next token |
| Several services, several companies | Harder | **Easy**, everyone can check the signature |
| Size | A small cookie | Often 1 KB with every request |

**What many apps do:** a JWT that lives 5 to 15 minutes, plus a refresh token that's stored in Redis. Fast checks, and a sign-out that works within minutes.

**For a normal website:** a session. It's simpler, and sign-out really signs out.

---

## Interview Helper

**Q: Why not keep sessions in memory with sticky sessions?**
When that server stops, its users are signed out, and deploys stop servers all the time. With Redis, servers are all the same and can come and go.

**Q: Redis is down. What happens?**
Nobody can be recognised, so pages that need a sign-in fail. That's why sessions get a replica with automatic failover. A very short copy in the server's memory (some seconds) helps with small gaps.

**Q: How do you sign a user out on all devices?**
Each user has a set with the keys of their sessions. Delete them all, and the set too. The same after a password change.

**Q: Someone copies your Redis data. Can they use the sessions?**
No. The key is a SHA-256 of the cookie's value, and the value itself isn't stored.

**Q: `EXPIRE` with every request: isn't that a lot of writes?**
It's one tiny command. If it ever matters, extend only when less than half the time is left.

**Q: Will this work on Redis Cluster?**
Single commands yes. But the `MULTI` in `startSession` and the `DEL` with many keys in `endAllSessions` use keys in different slots. There you run them one by one, or put the user ID in a hash tag in both keys (and in the cookie).
