---
title: "Chess tracker opens on an unsupported tournament; picker overflows mobile"
labels: bug, chess, priority:medium
---

## Problem

On `/work/chess` (production, 2026-12-20), the tracker auto-selects
**"FIDE World Rapid & Blitz Championships 2026 Blitz | Stage 2 | Women"**
and the main panel reads:

> FIDE World Rapid & Blitz Championships 2026 Blitz | Stage 2 | Women uses a
> format that isn't supported yet.

So the first thing a visitor sees in the headline embed is a "not supported"
message. Auto-discovery picks the top broadcast without checking whether the
tracker can render its format (knockout / sudden-death stages come back as
`format === 'unknown'`).

At 390px, the `<select id="tournament-select">` is sized to its longest
option and pushes the page to **555px** wide, the worst horizontal overflow
on the site.

First reported in the 2026-11-22 pass (old draft 27). Not carried into the
12-13 list. Still reproduces.

## Suggested fix

- During auto-discovery, prefer the first broadcast whose format is
  supported. Fall back to an unsupported one only if nothing else is live,
  and if that happens, show standings-free pairings or a link out to Lichess
  instead of a dead-end sentence.
- Give the select `w-full max-w-full min-w-0` and truncate long option
  labels.

## Files

- `src/components/projects/chess/useTournament.ts` (selection), `BroadcastService.ts`
- `src/components/projects/chess/ChessTrackerInner.tsx` (select, ~line 38)
- `src/components/projects/chess/TournamentStandings.tsx:120`
