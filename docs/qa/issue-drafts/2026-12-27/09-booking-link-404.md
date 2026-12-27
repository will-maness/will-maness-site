---
title: "fix(about): 'Book a call' links to a 404"
labels: bug
priority: P0
---

## Problem

"Book a call" on `/about` goes to `https://cal.com/willmaness`, which returns 404 (re-checked 2026-12-27). An interested hiring manager hits a dead end. An earlier pass saw Cal.com offering the username as available, so someone else could claim it.

## Fix

Claim the username or correct `calUrl` in `content/site.mdx`. If Will no longer uses Cal.com, remove the button and the "book a time directly" sentence in `sayHiBody`.

## Acceptance criteria

- [ ] The link opens a working booking page, or is gone
