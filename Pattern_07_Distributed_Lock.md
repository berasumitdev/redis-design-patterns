# Pattern 07 - Distributed Lock

**Problem it solves:** five servers run the same nightly job, and customers get five invoices. A lock lets **one** process do the work while the others stay away.

---

## Architecture

```mermaid
sequenceDiagram
    participant A as Server A
    participant R as Redis
    participant B as Server B

    A->>R: SET lock:invoices "a-123" NX PX 30000
    R-->>A: OK, it's yours for 30 seconds
    B->>R: SET lock:invoices "b-456" NX PX 30000
    R-->>B: nil, someone has it
    Note over A: works, and extends the lock every 10 seconds
    A->>R: delete it, but only if it's still "a-123"
```

One command takes the lock, and every part of it matters:

| Part | Without it |
|---|---|
| `NX` (only if it's free) | Everyone gets the lock |
| `PX 30000` (ends by itself) | The server crashes, and the lock stays forever |
| `"a-123"` (a random value for the owner) | You could delete someone else's lock |

```redis
> SET lock:invoices "a-123" NX PX 30000
OK
> SET lock:invoices "b-456" NX PX 30000
(nil)
> EVAL "if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) end return 0" 1 lock:invoices "b-456"
(integer) 0
> EVAL "if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) end return 0" 1 lock:invoices "a-123"
(integer) 1
```

**Redis 8.4 and later** do the last part with one command: `DELEX lock:invoices IFEQ "a-123"`.

---

## The code

```js
// lock.js
import { randomUUID } from 'node:crypto';

// Both check first whether the lock is still mine.
const RELEASE = `
if redis.call('GET', KEYS[1]) ~= ARGV[1] then return 0 end
return redis.call('DEL', KEYS[1])`;
const EXTEND = `
if redis.call('GET', KEYS[1]) ~= ARGV[1] then return 0 end
return redis.call('PEXPIRE', KEYS[1], ARGV[2])`;

/** Runs `work` if nobody else does. `signal` tells the work to stop when the lock was lost. */
export async function withLock(redis, name, work, { ms = 30_000 } = {}) {
  const key = `lock:${name}`;
  const me = randomUUID();
  const got = await redis.set(key, me, {
    condition: 'NX',
    expiration: { type: 'PX', value: ms },
  });
  if (!got) return { ran: false };

  const lost = new AbortController();
  const keepAlive = setInterval(async () => {
    const still = await redis
      .eval(EXTEND, { keys: [key], arguments: [me, String(ms)] })
      .catch(() => 0);
    if (!still) lost.abort(new Error(`Lost the lock ${name}`));
  }, ms / 3);

  try {
    return { ran: true, result: await work(lost.signal) };
  } finally {
    clearInterval(keepAlive);
    // If this fails, the lock ends by itself.
    await redis.eval(RELEASE, { keys: [key], arguments: [me] }).catch(() => {});
  }
}
```

```js
const { ran } = await withLock(redis, 'invoices', async (signal) => {
  for (const customer of customers) {
    signal.throwIfAborted(); // someone else may have the lock now
    await sendInvoice(customer);
  }
});
if (!ran) console.log('Another server is doing it.');
```

---

## Core design decisions

**How long?** Longer than a normal hiccup, shorter than you can wait after a crash. 30 seconds with an extension every 10 is a good start.

**Waiting or giving up?** A nightly job gives up: someone else is doing it. If you must wait, try again after a random pause, for example 100 to 300 ms, and stop after some seconds.

**One lock for one thing.** `lock:order:42`, not `lock:orders`. Otherwise everyone waits for everyone.

**For a job that runs once a day,** don't release the lock at the end. If server B's clock is a minute late, it would find the lock free and start again. Use a key with the date: `lock:invoices:2026-12-18`, for 20 hours.

---

## The classic trap: the lock ends, and you don't notice (this is the real interview question)

```mermaid
sequenceDiagram
    participant A as Server A
    participant R as Redis
    participant B as Server B
    participant D as Database

    A->>R: take the lock, 30 seconds
    Note over A: freezes for 40 seconds (memory cleanup, slow disk, network)
    Note over R: the lock ends
    B->>R: take the lock
    B->>D: write
    Note over A: wakes up, and still believes it has the lock
    A->>D: write: both have written!
```

No expiry time fixes this, and the extension doesn't either: a frozen server can't extend anything. **A lock with an expiry is a promise that can end while you're working.**

The second hole: Redis confirms the lock, crashes before the replica has it, and the new primary gives the same lock to someone else.

**The answer: the database checks too.** Give every lock a number that grows (a **fencing token**) and let the database refuse old numbers:

```redis
> INCR lock:invoices:number
(integer) 1
> INCR lock:invoices:number
(integer) 2
```

```sql
-- Server A has number 1, server B has number 2. B wrote first, so A changes 0 rows.
UPDATE reports SET body = 'from A', lock_number = 1 WHERE id = 9 AND lock_number < 1;
```

**So ask first: what happens if two do it at once?**

| If two run at the same time | Then |
|---|---|
| Double work, a bit of wasted time | A Redis lock is perfect |
| Wrong data or lost money | The lock is only there to save work. The **database** must make sure: a unique constraint, a version number, a fencing token |

---

## Do you need a Redis lock at all?

| Situation | Simpler and safer |
|---|---|
| Only one order for each payment | A **unique constraint** |
| Change one row safely | `SELECT ... FOR UPDATE`, or a version number |
| One job at a time, and you have PostgreSQL | `pg_try_advisory_lock(42)`: it ends when the connection ends |
| Each job for one worker | A **queue**, with no lock at all |
| A leader for a cluster, and it must be right | etcd or ZooKeeper, built for exactly that |
| Many servers, no shared database, double work is only annoying | **Redis lock** |

**Redlock** takes the lock on 5 independent Redis servers and needs 3 of them. It covers the crash of one server, but not the frozen process above. If you need more than one Redis can promise, the database check is simpler.

---

## Interview Helper

**Q: Why `SET key value NX PX` and not `SETNX` plus `EXPIRE`?**
Two commands leave a gap. If the server dies in it, the lock has no expiry and stays forever.

**Q: Why a random value, and why a script for the release?**
My lock may have ended, and someone else has it now. A plain `DEL` would delete theirs. So: compare, then delete, in one step.

**Q: Can two servers ever hold the same Redis lock?**
Yes. When the holder freezes longer than the expiry, or when a failover loses the lock. So for anything that must be correct, the database has to check as well.

**Q: What is a fencing token?**
A number that grows with each lock. The storage remembers the highest number it has seen and refuses smaller ones. A server that wakes up late has an old number and can't do damage.

**Q: What do you think of Redlock?**
It helps against the loss of one Redis server, at the cost of running five. It doesn't help against a frozen process or jumping clocks. To save double work, one Redis is enough. To be correct, I use a check in the database.

**Q: How would you run a job once a day on five servers?**
A key with the date, taken with `NX` and an expiry of 20 hours, never released. And the job itself notes in the database which customers are done, so a second run does no harm.
