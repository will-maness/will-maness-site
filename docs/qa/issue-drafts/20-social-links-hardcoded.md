---
title: "Social links are hardcoded, and the GitHub handle doesn't match the repo owner"
labels: content, low-priority
---

## Problem
GitHub, LinkedIn, and Twitter URLs are hardcoded in
`src/components/layout/Footer.tsx` and `src/app/about/page.tsx:89-91`. That
breaks the CLAUDE.md rule that all human-readable text lives under
`content/`. The GitHub link points to `@wkmaness`, but the public site repo
(which is part of the credibility pitch) is `williamkmaness-source/will-maness-site`.
The About copy also says "Linkedin" instead of "LinkedIn". Twitter links go
to `twitter.com` rather than `x.com`.

## Acceptance criteria
- [ ] Move social links into `content/site.mdx` frontmatter, read by both Footer and About
- [ ] Confirm which GitHub account should be linked (the one that shows this repo) and update it
- [ ] Fix "Linkedin" capitalization
