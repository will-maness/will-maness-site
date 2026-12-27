---
title: "fix(vendor-feed): extraction is failing because the Anthropic API credit balance is empty"
labels: bug
priority: P0
---

## Problem

The Vendor Feed says "updated daily", but its newest item is dated Jun 29 and its last success was Jun 21. `/api/pipeline-status` reports `1598 pages failed`.

## Cause

The Dec 26 run of `pipeline-vendor-feed.yml` scraped 7 changed pages, and all 7 failed extraction with:

> 400 invalid_request_error: Your credit balance is too low to access the Anthropic API.

The sampled Oct 1, Oct 15, Nov 1, Nov 15 and Dec 15 runs show the same error. Older logs were not retrievable, so the start date is inferred from the June 21 last success.

`runExtractor` catches each failure and the job exits 0, so GitHub has never sent an alert.

## Fix

1. Top up the account behind the `ANTHROPIC_API_KEY` Actions secret, or swap the key.
2. **Before the next Sunday retry, decide how much backlog to process.** `retry` resets every failed row, so it will send about 1,600 pages to the API in one go. Cap the batch or limit it to recent pages.
3. Exit non-zero when every extraction in a run fails, and stop early on a billing error.
4. While there: strip NUL bytes before insert (the Airbyte blog fails with `invalid byte sequence for encoding "UTF8": 0x00`), and fix the two dead feeds (Airbyte RSS 404, Unstructured Substack 403).

## Acceptance criteria

- [ ] The feed shows items from the current week
- [ ] A run where all extractions fail turns the Actions job red
- [ ] The backlog is processed with a known cost ceiling
