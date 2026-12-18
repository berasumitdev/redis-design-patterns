# Pattern 03 - Write-Through vs Write-Behind

**Problem it solves:** cache-aside only thinks about reads. Here it's about writes: **write-through** keeps the cache fresh with every write, **write-behind** saves the database from a flood of small writes.

---

## Architecture

### Write-through: the database and the cache, both now

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App
    participant D as Database
    participant R as Redis

    C->>A: PUT /products/42
    A->>D: UPDATE ... RETURNING *
    D-->>A: new row
    A->>R: save the new row
    A-->>C: 200

    C->>A: GET /products/42
    A->>R: read
    R-->>A: always there, always new
    A-->>C: 200
```

### Write-behind: Redis now, the database later

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App
    participant R as Redis
    participant W as Worker
    participant D as Database

    C->>A: page view of post 42
    A->>R: HINCRBY views:waiting 42 1
    A-->>C: 200 at once

    loop every 10 seconds
        W->>R: take everything that's waiting
        W->>D: one UPDATE with all the sums
        W->>R: done, delete the batch
    end
```

A post with 5,000 views in 10 seconds costs **one** database write instead of 5,000.

---

## Write-through in code

```js
// writeThrough.js
import { saveCopy } from './saveCopy.js'; // from Pattern 02: an older row never replaces a newer one

/** `db.setPrice` returns the changed row, with its new version number. */
export async function setPrice(redis, db, id, price) {
  const row = await db.setPrice(id, price); // 1. the truth
  await saveCopy(redis, `product:${id}`, row).catch((err) => {
    console.warn('cache not updated:', err.message); // 2. the copy. The TTL repairs a failure
  });
  return row;
}
```

**Why not a simple `SET`?** Two people change the same product at once. The database does A, then B. But B's request reaches Redis first, then A's. Now the cache says A and the database says B. Comparing versions prevents that.

---

## Write-behind in code

```js
// views.js
import { randomUUID } from 'node:crypto';

const WAITING = 'views:waiting';
const BATCH = 'views:batch';

/** For every page view. Touches only Redis. */
export const countView = (redis, postId) => redis.hIncrBy(WAITING, String(postId), 1);

/** Every 10 seconds, in ONE place. `saveViews(batchId, counts)` writes to the database. */
export async function flushViews(redis, saveViews) {
  if (!(await redis.exists(BATCH))) {
    if (!(await redis.exists(WAITING))) return 0;
    await redis.rename(WAITING, BATCH); // from now on, new views go to a fresh hash
  }
  await redis.hSetNX(BATCH, 'id', randomUUID()); // a batch left over from a crash keeps its ID

  const { id, ...counts } = await redis.hGetAll(BATCH);
  await saveViews(id, counts);
  await redis.del(BATCH);
  return Object.keys(counts).length;
}
```

And the database side. `$1` is the batch ID, `$2` the post IDs, `$3` the counts:

```sql
CREATE TABLE view_batches (id uuid PRIMARY KEY, saved_at timestamptz NOT NULL DEFAULT now());

WITH new_batch AS (
  INSERT INTO view_batches (id) VALUES ($1) ON CONFLICT DO NOTHING RETURNING id
)
UPDATE posts SET views = posts.views + v.n
FROM unnest($2::bigint[], $3::bigint[]) AS v(post_id, n)
WHERE posts.id = v.post_id AND EXISTS (SELECT 1 FROM new_batch);
```

---

## Core design decisions

**Rename, then read.** If you read the hash and then delete it, every view between the two steps is lost. `RENAME` takes everything in one step.

**The batch ID makes a crash harmless.** The worker saves to the database and dies before `DEL`. The next run finds the same batch and sends it again. The database has seen that ID, so it changes nothing. Without the ID, the views would count twice.

**The order is fixed.** Save first, delete second. The other way round, a crash loses the batch.

**Reading the number.** The database is up to 10 seconds behind. If that matters, add what's still in Redis: `views in the database + HGET views:waiting 42 + HGET views:batch 42`.

**Know what you can lose.** With the append-only file, a crash costs about one second of views. Without persistence, up to 10 seconds. For page views, fine. For payments, never.

---

## The classic mistake (this is the real interview question)

"Let's use write-behind for orders, it's so fast."

1. The customer gets "order received". Only Redis has it.
2. Redis crashes, or a replica takes over that never got the order.
3. The order is gone, and the customer has a confirmation.

**The rule:** write-behind is for data where losing the last seconds is acceptable, and where many small writes become one. Counters, "last seen", sensor values, likes. Anything a person would call you about goes to the database first.

---

## Cache-aside vs write-through vs write-behind

| | Cache-aside | Write-through | Write-behind |
|---|---|---|---|
| A write goes to | Database, then delete the copy | Database **and** cache | Cache only, database later |
| Speed of a write | Normal | A little slower | **Fastest** |
| First read after a write | Slow, loads again | **Fast and new** | Fast and new |
| Can lose data | No | No | **Yes**, the last seconds |
| Cache holds | What was read | Everything that's written, read or not | What's waiting |
| Best for | Most things | Read right after writing: profile, settings, cart | Counters, sensors, "last seen" |

They mix well: cache-aside for the product page, write-through for the user's own settings, write-behind for the view counter on the same page.

---

## Interview Helper

**Q: When would you choose write-through over cache-aside?**
When people read their own change at once, and reads come much more often than writes. The price is an extra step for each write, and a cache full of things nobody reads. A TTL limits that.

**Q: Write-through: the database works and Redis fails. What now?**
The database is the truth, so the request succeeds. The old copy stays until its TTL ends, or until a retry replaces it. I wouldn't fail the user's request because of a cache.

**Q: Can two writers leave an old value in a write-through cache?**
Yes, when they reach Redis in another order than the database. Compare a version number in a small script before saving.

**Q: How do you make write-behind safe against a crash of the worker?**
Take the batch with one atomic step, give it an ID, save it to the database together with that ID, and delete it last. A repeated batch is recognised and ignored.

**Q: Why not write each view to the database through a queue?**
A queue protects the peak, but the database still does 5,000 updates of the same row. Write-behind adds them up first. That's the real gain.

**Q: What is write-around?**
Writing only to the database and letting the cache find out later. Cache-aside with a delete is a form of it. Good for data that's written often and read rarely.
