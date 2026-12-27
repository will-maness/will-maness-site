---
title: "fix(seo): canonical URLs, page descriptions, and the vendor_feed route"
labels: bug, enhancement
priority: P2
---

## Problem

- No page emits a canonical URL. The sitemap, feed and `og:image` use `willmaness.com`, which redirects to `www`.
- Home and About share a description. `/work` is described as "Projects and writing" but has no writing.
- The 404 page title is just "Will Maness".
- `/work/vendor-feed` (write-up) and `/work/vendor_feed` (live feed) differ by one character. The second is about 800 KB because it renders 500 items at once.

## Fix

1. Use the `www` host in `metadataBase`, `sitemap.ts`, `robots.ts` and `feed.xml`, and add canonicals. Keep existing RSS `guid` values so readers don't see duplicates.
2. Write distinct descriptions and a 404 title.
3. Move the feed to `/work/vendor-feed/live` with a permanent redirect, and paginate it.

## Acceptance criteria

- [ ] Every indexable page has a `www` canonical
- [ ] The old feed URL redirects, and the page is under 200 KB
