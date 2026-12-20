---
title: "Lighthouse below 95 on home, About, and Boston project page"
labels: performance, accessibility, priority:high
---

## Problem

`CLAUDE.md` makes Lighthouse 95+ on home, a project page, and About a hard
requirement. Lighthouse 12.2.1 (mobile preset) against production on
2026-12-20:

| Page | Perf | A11y | BP | SEO | LCP | TBT |
| ---- | ---- | ---- | -- | --- | --- | --- |
| `/` | 94 | **93** | 100 | 100 | 2.4s | 230ms |
| `/about` | **88** | 100 | 100 | 100 | 3.6s | 160ms |
| `/work/boston-civic-data` | **73** | 96 | 100 | 100 | 3.5s | 750ms |

These are single sandbox runs, so the Perf numbers carry some noise. The
contrast failures are deterministic.

## Breakdown

**Accessibility**
- **`--hint` token fails WCAG AA.** `#8A8478` on `#F7F3EC` is **3.35:1**
  (AA needs 4.5:1 for small text). It's used for dates, meta labels, and
  small mono captions across the site, which is most of the failing nodes
  on home and Boston. Boston also flags `text-clay` at 12px.
- **Heading order on home.** Work/writing cards render `<h3>` without an
  `<h2>` above them in that section (`WorkCard.tsx`, `WritingTeaser.tsx`).

**Performance**
- LCP 3.5–3.6s on About and Boston. Check whether the headshot / hero is
  `priority`-loaded and correctly sized.
- Boston: 750ms TBT, 1.3s JS boot-up, 2.6s main-thread work. Recharts and the
  dashboard hydrate eagerly. Lazy-load the charts below the fold
  (`next/dynamic` + an `IntersectionObserver` gate).
- ~150–210 KB of unused JS on every page.

## Suggested fix

1. Darken `--hint` in `src/app/globals.css` to ≥4.5:1 on `--bg` (something
   around `#706A5E`), and update `_spec/design-tokens.md` to match.
2. Fix the home heading levels.
3. Prioritize and size the LCP image on About, and defer chart hydration on
   Boston.
4. Add Lighthouse CI (`@lhci/cli` with `assert` at 0.95) on preview deploys
   so this requirement is enforced, not just assumed.

## Files

- `src/app/globals.css`, `_spec/design-tokens.md`
- `src/components/ui/WorkCard.tsx`, `src/components/ui/WritingTeaser.tsx`, `src/app/page.tsx`
- `src/app/about/page.tsx`
- `src/components/projects/boston-civic-data/*`
