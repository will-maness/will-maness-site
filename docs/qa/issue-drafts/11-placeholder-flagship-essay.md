---
title: "Flagship essay 'Where the data infrastructure moat actually lives' is a published placeholder"
labels: content, bug, high-priority
---

## Problem
`content/writing/where-the-data-moat-lives.mdx` has the body "Placeholder —
full essay coming soon." It is still listed on `/writing` as "April 2026 · 9
min read," and it also appears in `/feed.xml` and `sitemap.xml`. The About
page's "Thinking about" line points readers at the same theme.

## Why it matters
This is the thesis piece aimed at the exact audience the site targets
(AI-infra and data-tooling leaders). A reader who clicks through gets a
stub, and the "9 min read" label makes it look unintentional.

## Acceptance criteria
- [ ] Either publish the full essay, or add `draft: true` frontmatter support
- [ ] Draft entries are excluded from `/writing`, the home "Recent writing" list, `/feed.xml`, `sitemap.xml`, and static generation
- [ ] `readTime` is computed from the body (or validated) so a stub can't claim 9 minutes
