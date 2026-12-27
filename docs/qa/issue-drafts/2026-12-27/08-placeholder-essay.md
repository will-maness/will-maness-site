---
title: "fix(writing): 'data moat' essay is a published placeholder"
labels: bug
priority: P0
---

## Problem

"Where the data infrastructure moat actually lives" is on the homepage, in the feed and in the sitemap as a "9 min read". Its body is one line: "Placeholder — full essay coming soon."

It is the title most relevant to the target reader, and About names the same topic under "Thinking about".

## Fix

Unpublish it now by moving the file out of `content/writing/`, and restore it when written. Then add a working `draft` flag to `writingSchema` that keeps drafts out of lists, routes, feed and sitemap. `draft: false` in `ai-makes-you-busier.mdx` currently does nothing.

## Acceptance criteria

- [ ] No list, feed or sitemap entry points to a placeholder
- [ ] A post with `draft: true` is excluded everywhere, with a test
