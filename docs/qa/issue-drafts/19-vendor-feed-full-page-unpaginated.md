---
title: "`/work/vendor_feed` renders every entity in one unpaginated page"
labels: performance, low-priority
---

## Problem
The full feed (linked from "View full feed →" and the Pipeline Dashboard)
renders about 129k characters of text in a single response and took about 7s
to load on desktop. It uses the site-default OG image, and its slug uses an
underscore (`vendor_feed`) where every other route uses kebab-case
(`vendor-feed`).

## Acceptance criteria
- [ ] Paginate or virtualize (e.g. 50 per page, cursor in the URL alongside the existing filters)
- [ ] Add a dedicated OG image and description
- [ ] Optional: move to `/work/vendor-feed/feed` with a 308 from `/work/vendor_feed`
