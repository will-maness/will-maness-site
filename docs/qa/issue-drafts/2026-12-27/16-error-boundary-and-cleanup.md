---
title: "chore: add an error boundary and clear small code and copy nits"
labels: enhancement
priority: P2
---

## Problem

There is no `error.tsx`. When a script chunk fails to load, the whole page is replaced by Next's "This page couldn't load" screen, with no header, navigation or contact link. This appeared in the 2026-12-27 crawl when Vercel's bot protection blocked chunks for the QA browser. Real visitors could see it on a flaky network.

## Steps

- [ ] Add `src/app/error.tsx` inside the site chrome, plus `global-error.tsx`
- [ ] Replace the hardcoded yellow in `DepartmentCard.tsx` with a token
- [ ] Stop the Recharts zero-size warning on the Boston page (reported 12-20)
- [ ] "continously" → "continuously" in `ai-makes-you-busier.mdx`
- [ ] "Linkedin" → "LinkedIn" and "thoughtleadership" → "thought leadership" in `content/site.mdx`
- [ ] Source or soften the "47 minutes" analyst baseline in `ember.mdx`
- [ ] Fix the `_dev` comment in `src/app/dev/components/page.tsx`

## Acceptance criteria

- [ ] A thrown render error keeps the header and footer and offers a retry
