---
title: "Chess Tracker fails entirely when any single Lichess PGN request is rate-limited"
labels: bug, high-priority
---

## Problem
`/work/chess` shows "Could not load tournament data." on every load (3 of 3
attempts on 2026-12-06). `fetchRoundData` in
`src/components/projects/chess/BroadcastService.ts:388` fires one request per
played round with `Promise.all`. Lichess returns 429 for 1–2 of the roughly 8
parallel `study/{id}.pgn` requests, so the whole promise rejects and the
widget falls back to the error state.

## Why it matters
The writeup promises that it "backs off automatically when the rate limit
gets tight." The live behavior contradicts that, on the project most likely
to get clicked.

## Acceptance criteria
- [ ] PGN fetches use limited concurrency (e.g. 2) with retry and backoff on 429, honoring `Retry-After`
- [ ] Use `Promise.allSettled`. Render standings and pairings from the rounds that loaded, plus a quiet "some rounds still loading" note
- [ ] Consider a server-side cached route (`revalidate` ~60s) so visitors don't each hit Lichess directly
- [ ] Unit test: one rejected round still yields standings from the others
