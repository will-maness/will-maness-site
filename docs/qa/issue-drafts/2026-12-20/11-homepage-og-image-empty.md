---
title: "Homepage OG image renders as a 0-byte PNG (blank link previews)"
labels: bug, seo, priority:high
---

## Problem

`/opengraph-image` returns `HTTP 200`, `content-type: image/png`, and an
**empty body**. `/`, `/about`, `/work`, and `/writing` all use this image as
`og:image`, so pasting willmaness.com into Slack, LinkedIn, iMessage, or an
email gives a preview card with no image. That's how most hiring managers
first see the site.

Project and essay OG images (`/work/*/opengraph-image`,
`/writing/*/opengraph-image`) render fine, at 40–58 KB each.

## Repro

```bash
curl -sL -o /dev/null -w '%{http_code} %{size_download}B\n' https://www.willmaness.com/opengraph-image
# 200 0B
curl -sL -o /dev/null -w '%{http_code} %{size_download}B\n' https://www.willmaness.com/work/ember/opengraph-image
# 200 ~49000B
```

## Root cause

Satori (the renderer behind `next/og`) requires `display: flex` on any
element with more than one child. The file header even says so. In
`src/app/opengraph-image.tsx:38`, the headline `<div>` holds a text node
plus a `<span>` and has no `display` set, so Satori throws during streaming
after the 200 status has already gone out.

## Suggested fix

- Add `display: "flex", flexWrap: "wrap"` to that `<div>`, or merge the two
  text runs into one child.
- Add a test (or a check in the weekly QA) that fetches each OG route and
  asserts the body is non-empty, so a 0-byte image can't pass as a 200 again.
- While here: the colors in this file are raw hex, which is allowed in
  `next/og` (CSS variables don't resolve there). Pull them from a shared
  constant derived from the tokens, so they can't drift.

## Files

- `src/app/opengraph-image.tsx`
