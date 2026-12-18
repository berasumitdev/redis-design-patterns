# Pattern 02 - Invalidation & TTL Strategy

**Problem it solves:** a cached copy gets old the moment the database changes. This pattern decides how old a copy may get, and how to remove it when that isn't good enough.

Builds on [Pattern 01](./Pattern_01_Cache_Aside.md). The code is Node.js, the ideas work in any stack.

---

## Architecture

There are four ways to get rid of an old copy. Real systems use two of them together: one that's **fast**, and the TTL as the **safety net**.

| Way | How | Old data for at most |
|---|---|---|
| **TTL only** | The copy ends by itself | The whole TTL |
| **Delete on write** | Change the database, then `DEL product:42` | Milliseconds, unless the race below hits |
| **Version in the key** | Put a version in the key name and change the version | Milliseconds, for thousands of keys at once |
| **Events** | The database's change log (CDC) or an outbox tells a worker what to delete | Seconds, and no code path can forget it |

### Version in the key

How do you delete "all pages of the product list"? You don't know which pages exist, and `KEYS products:*` blocks everyone. So don't delete. **Stop asking for the old ones:**

```mermaid
sequenceDiagram
    participant U as Reader
    participant A as App
    participant R as Redis
    participant D as Database

    U->>A: page 3
    A->>R: GET products:version
    R-->>A: a1
    A->>R: GET products:a1:page:3
    R-->>A: rows (hit)

    Note over A,D: someone changes a price
    A->>D: UPDATE products ...
    A->>R: SET products:version b2

    U->>A: page 3
    A->>R: GET products:version
    R-->>A: b2
    A->>R: GET products:b2:page:3
    R-->>A: nil, so load it fresh
```

The old pages (`a1`) are never read again and end with their TTL.

```js
// productList.js
import { randomUUID } from 'node:crypto';
import { ttl } from './ttl.js';

/** One page of products. `load(page)` asks the database. */
export async function getPage(redis, page, load) {
  const version = (await redis.get('products:version')) ?? 'first';
  const key = `products:${version}:page:${page}`;

  const saved = await redis.get(key);
  if (saved) return JSON.parse(saved);

  const rows = await load(page);
  await redis.set(key, JSON.stringify(rows), { expiration: { type: 'EX', value: ttl(300) } });
  return rows;
}

/** After any change to a product, when the database has committed. */
export const productsChanged = (redis) => redis.set('products:version', randomUUID());
```

Why a random version and not a counter? If Redis throws the version key out, a counter starts again at 1 and could meet old pages with the same number. A random value never comes back.

---

## Core design decisions

**Every key gets a TTL. Always.** Even when you delete on write. One day a delete fails, or someone changes a row by hand. The TTL is the promise that a mistake ends by itself.

**Add a random part to the TTL.** After a deploy, thousands of keys are saved in the same minute. With the same TTL they all end in the same minute too, and the database gets every query at once.

```js
// ttl.js
/** 300 becomes something from 270 to 330. */
export const ttl = (seconds, spread = 0.1) =>
  Math.round(seconds * (1 - spread + Math.random() * 2 * spread));
```

**Choose the TTL by asking "what does an old value cost?"**

| Data | TTL | Why |
|---|---|---|
| Country list, categories | 1 day | Changes a few times a year |
| Product page | 5 to 15 minutes, plus delete on write | Old text is harmless |
| Price on the payment page | Don't cache it | Old data costs money |
| Stock, "3 left" | A few seconds | Show it from the cache, check the database when paying |
| "Not found" | 30 seconds | Someone may create it in a moment |
| Permissions | Seconds, or delete on write | A removed right must really be gone |

**Database first, then the cache.** The other order has a big hole:

| Order | What can go wrong |
|---|---|
| Delete the cache, then change the database | Someone reads in between, finds nothing, loads the **old** row and caches it. This happens easily |
| Change the database, then delete the cache | Only the small race below |

**And if the delete fails?** The database has changed and the old copy is still there. Try again a few times, and let the TTL do the rest. When even that is too long, save "delete product:42" in an outbox table, in the same transaction as the change.

**Old age adds up.** A browser keeps a page for 60 seconds, the CDN for 60, Redis for 300. Together that can be 7 minutes. Count every layer.

---

## The classic race condition (this is the real interview question)

Pattern 01 describes it: a slow reader loads the **old** row, a writer changes the row and deletes the copy, and then the reader saves the old row. It stays until the TTL ends.

**The version key closes this race by itself.** The slow reader took version `a1` at the start, so it saves its old rows under `a1`. Nobody reads `a1` any more.

**For a single row, compare versions before saving.** Give the row a number that grows with every change:

```sql
UPDATE products SET price = 900, version = version + 1 WHERE id = 42 RETURNING *;
```

Then readers and writers save their copy the same way, and an older row can never replace a newer one:

```js
// saveCopy.js
const SAVE_IF_NEWER = `
local saved = tonumber(redis.call('HGET', KEYS[1], 'version') or '-1')
if tonumber(ARGV[1]) <= saved then return 0 end
redis.call('HSET', KEYS[1], 'version', ARGV[1], 'row', ARGV[2])
redis.call('EXPIRE', KEYS[1], ARGV[3])
return 1`;

/** Saves the row, unless the cache already has the same or a newer version. */
export const saveCopy = (redis, key, row, seconds = 300) =>
  redis.eval(SAVE_IF_NEWER, {
    keys: [key],
    arguments: [String(row.version), JSON.stringify(row), String(seconds)],
  });

export async function readCopy(redis, key) {
  const row = await redis.hGet(key, 'row');
  return row ? JSON.parse(row) : null;
}
```

The writer **saves** the new row here instead of deleting it. A delete would also delete the version, and the late reader would win again.

---

## Which way should I choose?

| Situation | Choose |
|---|---|
| Old data for some minutes is fine | TTL only. The simplest thing that works |
| One row, one key | Delete on write + TTL |
| One row, read by thousands a second | Compare versions (`saveCopy`) + TTL |
| Lists, searches, filters: many keys for one change | Version in the key + TTL |
| Many services change the same table | Events from the database + TTL |
| Old data is never allowed | Don't cache it |

---

## Interview Helper

**Q: How do you keep the cache and the database in sync?**
Not perfectly: they're two systems without a shared transaction. I decide how old a copy may be, delete or replace it after the database commits, and keep a TTL as the safety net. If a value may never be old, I don't cache it.

**Q: Why not simply use a very short TTL?**
It limits how old data gets, but every end of a TTL is a trip to the database. With 5 seconds you may lose most of the benefit. A longer TTL plus a delete on write is fresher **and** cheaper.

**Q: A product changes. How do you remove 200 cached list pages?**
I don't look for them. The pages carry a version in their key. I change the version, and all old pages become unreachable and end by themselves.

**Q: Why is `KEYS products:*` followed by `DEL` a bad idea?**
`KEYS` reads every key in Redis while everybody waits. `SCAN` wouldn't block, but new pages can appear while it runs.

**Q: You delete the copy after every write, and users still see old data sometimes. Why?**
The race between a slow reader and a writer, a failed delete, or another cache in front (browser, CDN). Versions fix the first, retries and the TTL the second, and the third needs its own rule.

**Q: What's wrong with deleting the cache first?**
Between the delete and the database change, any reader puts the old row back. The window is as long as the whole database transaction.
