---
title: "fix(deploy): every Vercel build since Aug 23 has failed"
labels: bug
priority: P0
---

## Problem

Vercel's status on PR #247 (Aug 11) was Ready. On every QA PR from #248 (Aug 23) onward, and on the December branches, it is **Error**. The last production deploy was `dd40435` on Aug 1.

Those PRs only touch Markdown under `docs/`, so their content is an unlikely cause. If the cause is project-wide, **merging a fix to `main` won't ship it**. Production stays up only because it serves the August build.

GitHub CI stays green because `ci.yml` runs lint and tests but never `pnpm build`.

## Cause

Unknown. The build logs need Vercel access, which the QA session doesn't have. A sandbox build also failed, but on downloading Google Fonts, which is probably a sandbox network limit and not evidence about Vercel.

## Fix

1. Run `npx vercel inspect dpl_HAHmaXptE3KHovhGA3ut4r1QFcvp --logs` (the Dec 20 failure) and fix what it reports.
2. Add a `pnpm build` step to `.github/workflows/ci.yml`.

## Acceptance criteria

- [ ] A preview deploy reaches Ready
- [ ] A production deploy of `main` succeeds
- [ ] CI fails when the build fails
