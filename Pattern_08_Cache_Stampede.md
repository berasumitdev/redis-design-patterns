# Pattern 08 - Cache Stampede Prevention

**Problem it solves:** a popular key ends. In that moment, every request finds an empty cache, and **all of them** ask the database the same question.

**In numbers:** the home page gets 2,000 requests a second, and its query takes half a second. When the key ends, 1,000 requests arrive before the first one is done. The database gets the same heavy query 1,000 times. With 20 connections it needs 25 seconds, and by then everything else is waiting too.

It has many names: cache stampede, thundering herd, dogpile.

---

## Architecture

```mermaid
flowchart TD
    A[Request] --> B{In the cache?}
    B -->|yes, and fresh| F[Answer]
    B -->|yes, but old| G[Answer with the old value]
    G -.->|one request refreshes it in the background| L[(Database)]
    B -->|no| C{Am I the first?}
    C -->|yes| L
    L --> S[Save for everyone]
    S --> F
    C -->|no| W[Wait a moment, read again]
    W --> F
```

**The main idea:** give a value two ages. After 60 seconds it's **old**, but after 10 minutes it's **gone**. Between the two, everyone still gets an answer at once, and only one request does the work.

---

## The code

```js
// cached.js
const loading = new Map(); // what THIS server is loading right now
const pause = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

/** `load` asks the database. Fresh for `fresh` seconds, usable for `keep` seconds. */
export async function cached(redis, key, load, { fresh = 60, keep = 600 } = {}) {
  const saved = await read(redis, key);
  if (saved && Date.now() < saved.freshUntil) return saved.value;

  // One load for each key on this server, however many requests are waiting.
  if (!loading.has(key)) {
    const work = refresh(redis, key, load, { fresh, keep, wait: !saved });
    loading.set(key, work.finally(() => loading.delete(key)));
    if (saved) loading.get(key).catch((err) => console.warn(`refresh of ${key}:`, err.message));
  }
  return saved ? saved.value : loading.get(key); // old but usable: don't wait
}

const read = async (redis, key) => JSON.parse((await redis.get(key)) ?? 'null');

async function refresh(redis, key, load, { fresh, keep, wait }) {
  // One load over all servers.
  const lock = `${key}:loading`;
  const first = await redis.set(lock, '1', {
    condition: 'NX',
    expiration: { type: 'EX', value: 10 },
  });
  if (!first) {
    if (!wait) return undefined; // the others already have an old value to show
    for (let i = 0; i < 60; i++) {
      await pause(50);
      const saved = await read(redis, key);
      if (saved) return saved.value;
    }
    // Three seconds and still nothing: the other server may be dead. Load it ourselves.
  }

  try {
    const value = await load();
    const entry = JSON.stringify({ value, freshUntil: Date.now() + fresh * 1000 });
    await redis.set(key, entry, { expiration: { type: 'EX', value: keep } });
    return value;
  } finally {
    await redis.del(lock);
  }
}
```

Use it like this: `await cached(redis, 'home', () => db.loadHomePage())`.

**What it did in my test:** 1,000 requests at once on an empty cache, from three "servers". The database was asked **once**.

---

## Core design decisions

**Two locks, for two reasons.** The `Map` joins all requests of one server, for free. The Redis key joins the servers. If you only have the second one, 1,000 requests stand in line at Redis.

**Old is better than slow.** Most pages can be a minute old. The user gets an answer in a millisecond, and nobody sees the refresh.

**If the refresh fails, the old value stays.** The database is down for five minutes, and the home page still works. That's a present you get from the two ages.

**The lock ends by itself.** 10 seconds, longer than the query. The plain `DEL` is fine here, in contrast to [Pattern 07](./Pattern_07_Distributed_Lock.md): the worst that can happen is one more query.

**Different TTLs for many keys.** A stampede can also come from 10,000 **normal** keys that end together, for example after a deploy. Add a random part to each TTL ([Pattern 02](./Pattern_02_Invalidation_TTL.md)).

**Warm up before you open the doors.** After emptying the cache, or before a big sale, load the most important keys yourself first.

---

## Another way: refresh early, by chance

Without a lock and without old values. Shortly before the end, each request throws a dice: the closer the end, the more likely it refreshes. With many requests, one of them will do it in time, and the key never ends.

```js
// early.js
/** `loadMs` is how long the last load took: slow things start earlier. */
export const refreshEarly = ({ endsAt, loadMs }, eagerness = 1) =>
  Date.now() - loadMs * eagerness * Math.log(Math.random()) >= endsAt;
```

`Math.log` of a number between 0 and 1 is negative, so the minus makes it positive: a random head start, usually around `loadMs`. This is known as **XFetch**.

---

## Which one should I choose?

| Way | Good | Bad |
|---|---|---|
| **Join requests in one server** (`Map`) | Free, five lines | Each server still loads once |
| **Lock, the others wait** | Always fresh, one load | People wait. A dead holder costs seconds |
| **Old value + refresh in the background** | Nobody waits, survives a database outage | People see a value that's a bit old |
| **Refresh early, by chance** | No lock at all | Only works with steady traffic |
| **A job refreshes it every minute** | The key never ends | Also refreshes what nobody reads |
| **Random TTLs** | One line | Only helps with many keys, not with one hot key |

**My default:** the first three together, which is the code above. For the two or three most important keys, a job.

---

## Three problems with similar names (a favourite interview question)

| Name | What happens | Answer |
|---|---|---|
| **Stampede** (also: breakdown) | **One hot** key ends, everyone loads it | One load at a time, old value for the others |
| **Avalanche** | **Many** keys end together, or Redis is down | Random TTLs, replicas, a limit on database queries |
| **Penetration** | Requests for things that **don't exist**, so the cache never helps | Cache "not found" for 30 seconds, check the ID's format, a Bloom filter |

---

## Interview Helper

**Q: A hot key ends and the database falls over. What do you do, now and later?**
Now: load the value once by hand and put it in the cache with a longer TTL. Later: let one request load while the others get the old value, and watch for queries that run many times in parallel.

**Q: Why isn't a lock alone enough?**
It protects the database, but 999 people wait. And if the holder dies, they wait until the lock ends. With an old value to show, nobody waits.

**Q: What if a value may never be old?**
Then people must wait for one load: the lock, with a short time limit. And ask whether it should be cached at all.

**Q: The refresh is slower than the lock's 10 seconds. What happens?**
A second server starts to load as well. That's two queries instead of a thousand. Fine, but the number should be longer than the normal query time.

**Q: How do you test this?**
Empty the key, send 1,000 requests at the same moment, and count the database queries. The answer must be one.

**Q: Redis itself restarts empty. Does this help?**
Partly: each key is loaded once instead of a thousand times. But it's still every key at once, so the database needs its own limit on parallel queries, and the most important keys should be loaded first.
