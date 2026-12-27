---
title: "fix(mobile): every page scrolls sideways at 390px, and the header wraps"
labels: bug
priority: P1
---

## Problem

Measured at 390px on 2026-12-27:

| Where | Issue |
| - | - |
| Footer, every page measured | Overflows by 45px; "Twitter" is cut off |
| Stack list on Boston and EmberBrief | Overflows by 72px and 56px |
| Header, every page | 175px tall; "Will Maness" and "Say hi" wrap |
| Chess tournament picker | Up to 251px in earlier passes; varies with the longest event name |

The 11-29 pass also saw `MetaStrip` tags clip on pages with several tags.

## Fix

- `Footer.tsx`, `MetaStrip.tsx`: allow wrapping.
- `StackList.tsx`: collapse the four columns on small screens.
- `Nav.tsx`: prevent wrapping, tighten the gap and bottom margin.
- `ChessTrackerInner.tsx`: give the select `w-full max-w-full min-w-0`.

## Acceptance criteria

- [ ] No route scrolls horizontally at 390px
- [ ] The header is 100px or less including margin
- [ ] Desktop layout is unchanged
