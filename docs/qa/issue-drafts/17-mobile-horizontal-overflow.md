---
title: "Every page scrolls horizontally on mobile because of the footer link row"
labels: bug, design, medium-priority
---

## Problem
At 390px wide, `document.scrollWidth` is 45px wider than the viewport on
every route. The culprit is the footer link row in
`src/components/layout/Footer.tsx:15` (`flex items-center gap-[24px]`, no
wrap), which pushes "Twitter" off-screen. On project pages, the right-aligned
cadence labels in the stack list (`font-mono text-[11px] … text-right`,
e.g. "DAILY") overflow too: 72px on `/work/boston-civic-data` and 56px on
`/work/ember`.

## Acceptance criteria
- [ ] Footer stacks or wraps under `sm` (`flex-wrap` / `flex-col sm:flex-row`)
- [ ] Stack-list rows wrap or truncate the label column on narrow screens
- [ ] Add a Playwright check: `scrollWidth <= innerWidth` at 390px for home, work, about, and one project page
