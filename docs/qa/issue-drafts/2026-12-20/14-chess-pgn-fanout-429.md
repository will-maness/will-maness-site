---
title: "One rate-limited Lichess PGN request takes down the whole chess tracker"
labels: bug, chess, priority:medium
---

## Problem

`fetchRoundData` (`src/components/projects/chess/BroadcastService.ts:388`)
fetches every played round's PGN at once with `Promise.all`, and it throws
on any non-OK response. Lichess rate-limits bursts, so a single `429` rejects
the whole batch and the tracker renders "Could not load tournament data."

The page copy right below says the tracker "backs off automatically when the
rate limit gets tight." A failing widget sitting above that claim is worse
than either problem would be alone.

Reproduced on production on 2026-11-15 (6 PGN requests, 2 returned 429).
Code is unchanged on `main`. Today's crawl didn't hit a 429, so this wasn't
reproduced live this week. It was dropped from the 12-13 list.

## Suggested fix

- Limit concurrency to 2–3, retry 429s with backoff, honor `Retry-After`.
- Use `Promise.allSettled` and compute standings from the rounds that
  succeeded, with a small "some rounds still loading" note instead of a full
  failure.
- Add a `BroadcastService.test.ts` case where one PGN fetch returns 429.

## Files

- `src/components/projects/chess/BroadcastService.ts`
- `src/components/projects/chess/BroadcastService.test.ts`
