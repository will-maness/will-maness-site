---
title: "fix(chess): one 429 breaks the tracker, and it can open on an unsupported event"
labels: bug
priority: P1
---

## Problem

1. `fetchRoundData` in `BroadcastService.ts` requests every round's PGN at once with `Promise.all`. One rate-limited request replaces the whole tracker with "Could not load tournament data". The page copy claims it backs off automatically.
2. Auto-discovery ignores format, so the first view can be "uses a format that isn't supported yet".

Neither was re-tested live on 2026-12-27. The 429 failure was seen on Nov 15 and Dec 6, the unsupported default on Nov 22 and Dec 20, and the code hasn't changed.

## Fix

- Limit concurrency to 2–3, retry 429s and honour `Retry-After`.
- Use `Promise.allSettled` and render the rounds that loaded.
- Default to the top broadcast with a supported format.

## Acceptance criteria

- [ ] One 429 still leaves standings visible, with a test
- [ ] The default event is supported whenever one exists
