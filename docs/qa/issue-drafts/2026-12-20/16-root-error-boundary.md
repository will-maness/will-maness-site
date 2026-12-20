---
title: "Add a root error.tsx boundary"
labels: bug, priority:low
---

## Problem

`src/app/` has a custom `not-found.tsx` (added in July) but no `error.tsx`
or `global-error.tsx`. If a server component throws at render time (several
pages read from Neon or third-party APIs that are already failing, see
12-13 drafts 01–03), the visitor gets Next's bare default error screen,
outside the site's nav and footer. That's the same failure class as the July
`/work/vendor_feed` 500.

First flagged in the August pass (old draft 17). Still missing on `main`.

## Suggested fix

Add `src/app/error.tsx` (client component, inside the layout, with designed
copy from `content/` and a retry button) and a minimal
`src/app/global-error.tsx`. Read `node_modules/next/dist/docs/` for the
current Next 16 conventions first (per `AGENTS.md`).

## Files

- `src/app/error.tsx` (new), `src/app/global-error.tsx` (new)
- `content/site.mdx` (error copy)
