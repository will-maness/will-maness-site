---
title: "perf(a11y): required pages score below Lighthouse 95"
labels: bug, enhancement
priority: P1
---

## Problem

`CLAUDE.md` requires 95+ on home, a project page and About. The 2026-12-20 mobile run (single sandbox runs, not repeated on 12-27) scored:

| Page | Performance | Accessibility |
| - | - | - |
| `/` | 94 | 93 |
| `/about` | 88 | 100 |
| `/work/boston-civic-data` | 73 | 96 |

The contrast failure is fixed and repeatable: `--hint` (`#8A8478`) on `--bg` (`#F7F3EC`) is about 3.35:1, and AA needs 4.5:1. It is used for dates and small labels.

## Fix

1. Darken `--hint` in `globals.css`, `src/lib/tokens.ts` and `_spec/design-tokens.md`.
2. Fix heading order in the homepage cards.
3. Lazy-load the Boston charts and prioritise the About headshot.
4. Remove the blanket `force-dynamic` from `src/app/work/[slug]/page.tsx`. It cancels that file's `generateStaticParams` and contradicts the "static-by-default" claim on the This Site page.

## Acceptance criteria

- [ ] The median of 3 runs is 95+ in every category on all three pages
- [ ] `--hint` meets 4.5:1 on `--bg`
