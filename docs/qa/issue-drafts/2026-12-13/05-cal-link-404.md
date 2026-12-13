---
title: "About page \"book a time\" link 404s (cal.com/willmaness)"
labels: bug, content, priority:high
---

## Problem

The Say hi section of `/about` offers to "book a time directly," linking to
`https://cal.com/willmaness`. That URL returns Cal.com's 404 page ("This page
could not be found") as of 2026-12-13.

This is the conversion path for exactly the person the site is built for — a
hiring manager ready to talk — and it dead-ends.

## Repro

```bash
curl -sL -o /dev/null -w '%{http_code}\n' https://cal.com/willmaness   # 404
```

## Suggested fix

Update `calUrl` in `content/site.mdx` to the correct booking link, or remove
the booking option (and adjust `sayHiBody` copy) if Will no longer uses Cal.com.
Consider adding a link-check step (e.g. lychee) to CI or this weekly QA so
outbound links are checked automatically.

## Files

- `content/site.mdx` (`calUrl`, `sayHiBody`)
- `src/app/about/page.tsx` (line ~133)
