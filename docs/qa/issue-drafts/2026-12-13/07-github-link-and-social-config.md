---
title: "Verify GitHub profile link; move social links into content"
labels: content, chore, priority:medium
---

## Problem

The footer and About page link GitHub to `https://github.com/wkmaness`
(`@wkmaness`). This site's public repo — which `MEMORY.md` calls "part of the
credibility pitch" — lives under `williamkmaness-source`. If `wkmaness` isn't
Will's active account, the one link most likely to be clicked by a technical
reviewer goes to the wrong place. (Couldn't verify from the QA sandbox — GitHub
returned 403.)

Separately, the GitHub/LinkedIn/Twitter URLs and handles are hardcoded in two
places (`Footer.tsx` and `about/page.tsx`), against the "no hardcoded copy in
components" rule — which is how they can drift apart.

## Suggested fix

- Confirm the correct GitHub handle (and that LinkedIn/Twitter still resolve).
- Move social links into `content/site.mdx` (add a typed `socials` array to
  the schema in `src/lib/content-schemas.ts`) and read them in both places.
- Consider linking the repo itself from the "This site" project page.

## Files

- `src/components/layout/Footer.tsx`
- `src/app/about/page.tsx` (lines ~89–91)
- `content/site.mdx`, `src/lib/content-schemas.ts`
