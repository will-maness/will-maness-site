---
title: "Vendor intelligence pipeline has produced no new data since Jun 21 (1,451 failed pages)"
labels: bug, pipeline, high-priority
---

## Problem
`/api/pipeline-status` reports the vendor feed with `lastSuccessAt:
2026-06-21`, `lastAttemptAt: 2026-12-05`, and `error: "1451 pages failed"`.
The newest item on `/work/vendor-feed` is dated Jun 29, 2026. The job still
runs daily, but extraction is failing on everything.

## Why it matters
The page says "Every morning, a GitHub Actions job scrapes…". Five months of
silence on an "automated daily" pipeline is the first thing a data-tooling
reviewer will notice.

## Acceptance criteria
- [ ] Find the failure in the GitHub Actions logs (likely candidates: Anthropic API key or model ID, scraper selectors, Neon credentials) and fix it
- [ ] Re-run extraction on `failed` rows (`vf_raw_pages`)
- [ ] The job fails loudly (non-zero exit or an alert) when the failure rate passes a threshold, instead of succeeding quietly
- [ ] Until it's fixed, the project page shows a "last updated" date for the feed
