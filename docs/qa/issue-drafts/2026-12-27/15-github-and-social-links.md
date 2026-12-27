---
title: "fix(links): GitHub link points to @wkmaness, but the repo is under will-maness"
labels: bug, question
priority: P1
---

## Problem

The footer and About page link to `github.com/wkmaness`. This repo now lives at `will-maness/will-maness-site`. A technical interviewer following that link may not find the code. The `wkmaness` profile could not be checked from the QA session, so Will should confirm which account is right.

The social links are also hardcoded in `Footer.tsx` and `about/page.tsx`, against the project's content rule.

## Fix

1. Confirm the GitHub, LinkedIn and Twitter handles.
2. Move them into `content/site.mdx` with a typed schema, used in both places.
3. Link the source repo from the This Site project page.

## Acceptance criteria

- [ ] The GitHub link leads to the account that owns this repo
- [ ] Social links are defined once
