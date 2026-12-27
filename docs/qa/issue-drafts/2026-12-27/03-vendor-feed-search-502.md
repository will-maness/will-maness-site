---
title: "fix(vendor-feed): semantic search returns 502, and the UI reports it as 'No results'"
labels: bug
priority: P0
---

## Problem

Semantic search is the most technical feature on the Vendor Feed, and it is down. On 2026-12-27, `/api/vendor-feed/search` returned `502 {"error":"Search failed"}` for both "lineage" (tried twice) and "vector database".

The UI hides the outage. `handleSearch` in `FeedClient.tsx:205` never checks `res.ok`, so the error body becomes an empty match set and the page says **"No results for 'lineage'"** above a feed of 1,843 items. (The UI behaviour is read from source; the 502 was observed live.)

## Cause

Probably the Upstash Vector index. The daily embedder fails on all 33 queued pages with `Unexpected end of JSON input`, in every retrievable run sampled back to Oct 1. Both paths use the same service, so check whether the index was archived, deleted or moved. The Upstash console will confirm.

## Fix

1. Restore or recreate the index, update the URL and tokens in Vercel **and** GitHub Actions, then re-embed. A new index needs `embedded` flags reset for all pages, not just the 33 queued.
2. In `handleSearch`, treat a non-OK response as an error and show "Search is unavailable right now" with the unfiltered feed still visible.
3. Fail the workflow when every embed fails. It is currently swallowed as non-blocking.

## Acceptance criteria

- [ ] Searching "lineage" returns matches
- [ ] A 502 shows an error message, never "No results"
- [ ] A test covers the non-OK response

## Repro

`curl -i "https://www.willmaness.com/api/vendor-feed/search?q=lineage"`
