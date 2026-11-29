---
title: "fix(ui): mobile header wraps to 175px and MetaStrip tags overflow at 390px"
labels: bug, mobile, medium-priority
---

## Problem

Two layout problems at a 390px viewport on production (2026-11-29). Neither
is covered by 13 (footer) or 23 (StackList):

1. **Header.** `src/components/layout/Nav.tsx` puts the wordmark and four
   links in one `justify-between` row with a fixed `gap-[32px]` and no
   breakpoint. On a phone "Will Maness" wraps to two lines (63px) and
   "Say hi" wraps to "Say / hi". Combined with `mb-[80px]`, the header takes
   175px, about 21% of the first screen, on every page. It's the first thing
   a hiring manager sees on a phone, and it looks unfinished.
2. **MetaStrip.** `src/components/ui/MetaStrip.tsx` is a single
   `flex` row with no `flex-wrap`. On project pages with three or more tags
   (for example `/work/spx-dashboard`) the "self-initiated" pill clips off
   the right edge (`right` = 418px at a 390px viewport).

## Suggested fix

- Nav: below `sm`, use `whitespace-nowrap` on the wordmark and links, reduce
  the gap to ~16px, reduce `mb-[80px]` to ~40px, and drop "Say hi" from the
  mobile list (the footer already has the email). Target: header ≤ 100px at
  390px.
- MetaStrip: add `flex-wrap` with a `gap-y` value.
- While in `Nav.tsx`, move the `navLinks` labels into `content/` (the
  "no hardcoded copy in components" rule).

Bundle with 13 and 23 as one "mobile pass" PR. After that, the headless crawl
should report 0px horizontal overflow at 390px on every route except
`/work/chess` (27).

## Repro

At 390×844, open any page and measure `header.getBoundingClientRect().height`
→ 175. On `/work/spx-dashboard`, the MetaStrip pill extends past the viewport.
