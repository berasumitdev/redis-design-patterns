# Pattern 06 - Leaderboard (Sorted Sets)

**Problem it solves:** "You are number 1,204 of 2 million", right after every game. In SQL, your place means counting everyone above you, for every player, again and again. A sorted set keeps the order all the time, so the answer is ready.

---

## Architecture

```mermaid
flowchart LR
    G[Game ends] -->|first: save the result| D[(Database)]
    G -->|then: ZINCRBY| R[(Sorted set)]
    P[Player opens the ranking] -->|ZRANGE, ZCOUNT| R
    D -.->|rebuild after a loss| R
```

The database keeps every result and is the truth. Redis keeps only the ranking and can be built again from the database.

```redis
> ZADD board 50 "asha" 70 "ravi" 60 "meera" 60 "john"
(integer) 4
> ZINCRBY board 15 "asha"
"65"
> ZRANGE board 0 2 REV WITHSCORES
1) "ravi"
2) "70"
3) "asha"
4) "65"
5) "meera"
6) "60"
> ZREVRANK board "asha"
(integer) 1
> ZCOUNT board (60 +inf
(integer) 2
```

`ZREVRANK` starts counting at 0, so `1` means second place. `(60` means "more than 60, without 60 itself".

---

## The code

```js
// leaderboard.js
/** Adds points. The player joins the board with the first ones. */
export const addPoints = (redis, board, player, points) => redis.zIncrBy(board, points, player);

/** For "best score ever": a worse result changes nothing. */
export const saveBest = (redis, board, player, score) =>
  redis.zAdd(board, { value: player, score }, { comparison: 'GT' });

/** The first `count` players. */
export async function top(redis, board, count = 10) {
  const rows = await redis.zRangeWithScores(board, 0, count - 1, { REV: true });
  return rows.map(({ value, score }, i) => ({ position: i + 1, player: value, score }));
}

/** My place. Players with the same points share a place: 1, 2, 2, 4. */
export async function placeOf(redis, board, player) {
  const score = await redis.zScore(board, player);
  if (score === null) return null;
  const [better, total] = await Promise.all([
    redis.zCount(board, `(${score}`, '+inf'),
    redis.zCard(board),
  ]);
  return { place: better + 1, score, total };
}

/** Me and my neighbours: more fun than a top 10 I'll never reach. */
export async function around(redis, board, player, neighbours = 2) {
  const index = await redis.zRevRank(board, player);
  if (index === null) return [];
  const first = Math.max(0, index - neighbours);
  const rows = await redis.zRangeWithScores(board, first, index + neighbours, { REV: true });
  return rows.map(({ value, score }, i) => ({ position: first + i + 1, player: value, score }));
}
```

---

## Core design decisions

**One board for each period.** `board:2026-W51` for this week, `board:2026-12` for this month. A new week is simply a new key, nothing to reset at midnight. Give old boards an expiry.

```redis
> ZADD board:mon 10 "asha" 20 "ravi"
(integer) 2
> ZADD board:tue 30 "asha"
(integer) 1
> ZUNIONSTORE board:last-days 2 board:mon board:tue
(integer) 2
> ZRANGE board:last-days 0 -1 REV WITHSCORES
1) "asha"
2) "40"
3) "ravi"
4) "20"
```

`ZUNIONSTORE` adds the points of several days. It's slow with millions of players, so run it every few minutes, not with every visit.

**Store IDs, not names.** The member is `player:7`. Names change, and two people can have the same one. Load the names of the ten players you show with one `HMGET` or one query.

**Memory:** in my test, 100,000 players took about 10 MB. So 10 million players need about 1 GB. One server is enough for most games.

**The database first.** If Redis loses the board, rebuild it: fill `board:new` from the database, then `RENAME board:new board`. Players never see a half-filled board. Add new points to both keys while you fill it, or they'll be missing.

---

## The classic question: what about ties?

Asha and Ravi both have 60 points. Who's first? Redis sorts equal scores by their **text**, so "ravi" comes before "asha" in the reversed order. Nobody would call that fair. Two good answers:

**1. They share the place.** 1, 2, 2, 4, as in sport. That's what `placeOf` does: it counts who has **more**.

**2. Whoever got there first wins.** Hide the time inside the score:

```js
// fairScore.js
const SEASON_START = Date.UTC(2026, 11, 1) / 1000; // 1 December 2026
const SPAN = 10_000_000; // seconds, about 115 days

/** More points always win. With equal points, the earlier one wins. */
export const pack = (points, at = Date.now() / 1000) =>
  points * SPAN + (SPAN - 1 - Math.floor(at - SEASON_START));
export const pointsOf = (score) => Math.floor(score / SPAN);
```

**Know the limit:** scores are floating-point numbers and exact only up to 2^53, about 9 quadrillion. With 10,000,000 for the time, that leaves room for 900 million points. With packed scores you can't use `ZINCRBY` any more: read the points, add, pack again, in a Lua script.

---

## When it gets very big

| Problem | Answer |
|---|---|
| 100 million players | Exact places only for the top 100,000. The rest see "top 12%" |
| Too many writes for one server | One board for each country or league, and add the top lists together |
| Exact global place over several boards | Ask each board `ZCOUNT board (score +inf` and add the answers |
| "Only my friends" | `ZMSCORE board friend1 friend2 ...`, then sort in the app |

---

## Interview Helper

**Q: Why not `ORDER BY score DESC` in SQL?**
The top 10 is fine with an index. The problem is "my place": the database counts all rows above mine. With a million players and thousands asking every second, that's too much. A sorted set finds a place with about 20 steps in a million.

**Q: How does a sorted set do that?**
Two structures together: a hash table from member to score, and a skip list in score order that also knows how many items each jump passes. So a place is found by adding up the jumps.

**Q: How do you handle a weekly board?**
A key for each week, with an expiry. No reset job, and last week stays readable.

**Q: Redis restarts empty. What now?**
The database has all results. I fill a new key and rename it. Until then, the page says that the ranking is being prepared.

**Q: How do you show the place of a player with the same points as others?**
Count the players with **more** points and add one. Then equal points share a place. If the game needs a winner, the time goes into the score.

**Q: A player cheated. How do you remove them?**
`ZREM` from every current board, and mark the results in the database, so that a rebuild doesn't bring them back.
