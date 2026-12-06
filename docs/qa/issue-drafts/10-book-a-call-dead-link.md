---
title: "'Book a call' links to an unclaimed Cal.com username (404)"
labels: bug, content, high-priority
---

## Problem
The `/about` "Saying hi" section ends with **Book a call →**, linking to
`https://cal.com/willmaness` (from `calUrl` in `content/site.mdx:29`). That
username is unclaimed. Cal.com returns a 404 page that says "The username
/willmaness is still available. Register now."

## Why it matters
This is the conversion action for a hiring manager who has decided to talk.
A dead booking link at that moment costs more than having no booking link.

## Repro
Visit `/about` and click **Book a call →**.

## Acceptance criteria
- [ ] Either claim `cal.com/willmaness` and publish at least one event type, or update `calUrl` to the real booking URL
- [ ] If there is no booking page, hide the CTA when `calUrl` is empty instead of rendering a dead link
- [ ] Add a check (a test or the QA crawl) that external CTA URLs return 2xx
