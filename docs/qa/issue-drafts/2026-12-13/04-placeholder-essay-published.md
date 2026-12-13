---
title: "Placeholder essay \"Where the data infrastructure moat actually lives\" is live and featured"
labels: content, priority:high
---

## Problem

`content/writing/where-the-data-moat-lives.mdx` is published with
`readTime: "9 min read"` and a full dek, but the body is a single line:

> Placeholder — full essay coming soon.

It appears on the homepage under **Recent writing**, on `/writing`, and in the
RSS feed. It's the most on-thesis title on the site for the target audience
(AI infra / data tooling), so it's exactly the one a hiring manager clicks —
and lands on a 66-word stub promising nine minutes.

## Suggested fix

One of:
1. Hide it until it's written: add a `draft: true` frontmatter field, exclude
   drafts from the writing index, homepage, sitemap, and `feed.xml`, and
   `notFound()` the route in production. (Recommended — reusable going forward.)
2. Finish and publish the essay.

Either way, `readTime` should be computed from the body rather than
hand-entered, so it can't drift from reality.

## Files

- `content/writing/where-the-data-moat-lives.mdx`
- `src/lib/content-schemas.ts` (add `draft`)
- `src/app/writing/page.tsx`, `src/app/writing/[slug]/page.tsx`, `src/app/page.tsx`, `src/app/feed.xml/route.ts`
