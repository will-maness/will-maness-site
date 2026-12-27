# Issue drafts, 2026-12-27

This is the full open list, merged from every earlier QA pass and re-prioritised. **Nothing has been filed.** Delete any draft you don't want before merging, then file the rest. Labels already exist in the repo; `priority` is for reading only.

"Earlier drafts" gives the numbers used in PR #258, or date/number for the December branches.

| # | Issue | Priority | Starts with | Earlier drafts |
| - | - | - | - | - |
| [01](01-vercel-builds-failing.md) | fix(deploy): every Vercel build since Aug 23 has failed | P0 | Will (Vercel logs) | New |
| [02](02-vendor-feed-anthropic-credits.md) | fix(vendor-feed): extraction is failing because the Anthropic API credit balance is empty | P0 | Will (billing), then code | 24; 12-13/01. Cause new |
| [03](03-vendor-feed-search-502.md) | fix(vendor-feed): semantic search returns 502, and the UI reports it as 'No results' | P0 | Will (Upstash), then code | New |
| [04](04-boston-311-new-dataset.md) | fix(boston-311): city moved 311 to a new dataset, so the pipeline is reading a retired one | P0 | Code | 25; 12-13/03. Cause new |
| [05](05-pipeline-dashboard-false-green.md) | fix(pipeline-dashboard): all three pipelines show green while all three are broken | P0 | Code | 10, 15, 24 |
| [07](07-homepage-og-image-empty.md) | fix(og): homepage share image is a 0-byte PNG | P0 | Code | 11 |
| [08](08-placeholder-essay.md) | fix(writing): 'data moat' essay is a published placeholder | P0 | Will or code | 12, 21 |
| [09](09-booking-link-404.md) | fix(about): 'Book a call' links to a 404 | P0 | Will | 12-13/05 |
| [06](06-emberbrief-stale-weather.md) | fix(ember): June 6 weather is presented as current conditions | P1 | Will (#210), then code | 26 |
| [10](10-lighthouse-below-95.md) | perf(a11y): required pages score below Lighthouse 95 | P1 | Code | 14; 12-20/12 |
| [11](11-mobile-layout.md) | fix(mobile): every page scrolls sideways at 390px, and the header wraps | P1 | Code | 13, 23, 27, 29 |
| [12](12-chess-tracker-resilience.md) | fix(chess): one 429 breaks the tracker, and it can open on an unsupported event | P1 | Code | 22, 27 |
| [15](15-github-and-social-links.md) | fix(links): GitHub link points to @wkmaness, but the repo is under will-maness | P1 | Will to confirm | 12-13/07 |
| [13](13-spx-sma200.md) | fix(spx): 200-day average covers under a third of the 1Y chart, and 'Golden Cross' is mislabelled | P2 | Code | 28 |
| [14](14-metadata-and-vendor-feed-url.md) | fix(seo): canonical URLs, page descriptions, and the vendor_feed route | P2 | Code | 18, 20; 12-06/19, 21 |
| [16](16-error-boundary-and-cleanup.md) | chore: add an error boundary and clear small code and copy nits | P2 | Code | 16, 17, 19; 12-13/09 |
| [17](17-positioning-discussion.md) | Discussion: make the site read as current, and lead with outcomes | P2 | Will | 09; 12-13/10 |
