---
title: "Horizontal scroll on every page at mobile width (footer overflow)"
labels: bug, design, priority:medium
---

## Problem

At a 390px viewport (iPhone 14/15 class), every page's document is wider than
the screen — `scrollWidth` 435px vs `clientWidth` 390px on most pages, up to
462px on `/work/boston-civic-data`. The page wiggles sideways when scrolling,
which reads as unpolished on the device a hiring manager is most likely to
first open the link on.

Main culprit, on every route: the footer's right-hand link group
(`div.flex.items-center.gap-[24px]` in `Footer.tsx` — email, GitHub, LinkedIn,
Twitter) doesn't wrap. Secondary offenders:

- `/about` — contact rows (`a.flex.items-baseline.gap-[12px]`)
- `/work/boston-civic-data`, `/work/ember` — right-aligned mono labels in the
  Stack table (`span.font-mono.text-[11px].text-right`)
- `/work/spx-dashboard`, `/work/project-stellar` — tag pills

The nav also wraps "Say hi" onto two lines at 390px.

## Suggested fix

- Footer: stack vertically below `sm` (`flex-col sm:flex-row`) and allow the
  link group to `flex-wrap`.
- Stack table / tag rows: `flex-wrap` and `min-w-0` on flex children.
- Nav: `whitespace-nowrap` on links and a smaller gap below `sm`.
- Add a Playwright check asserting `scrollWidth <= clientWidth` at 390px for
  key routes so this can't regress.

## Files

- `src/components/layout/Footer.tsx`
- `src/components/layout/Nav.tsx`
- `src/components/layout/Stack.tsx`
- `src/app/about/page.tsx`
