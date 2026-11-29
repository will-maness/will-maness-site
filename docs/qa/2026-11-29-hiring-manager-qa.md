# QA pass: 2026-11-29, live site read as a VP-of-Product hiring manager

_Fourteenth pass. Crawled all 17 sitemap routes plus a 404 on production
(`www.willmaness.com`) at 1440px and 390px with headless Chromium, logging
HTTP status, console errors, failed requests, `<h1>` count, horizontal
overflow, broken images and meta tags. Read the live payloads behind
`/api/pipeline-status`, `/api/311-departments`, `/api/ember-data` and
`/api/spx-data`. This week I also looked closely at the S&P 500 dashboard,
which no earlier pass had examined in depth. `main` is still `dd40435`
(2026-08-01)._

## Headline: the site hasn't changed in four months; the QA queue has

`main` hasn't moved since August 1. Since then this routine has opened 12
QA PRs (#245, #248–#257), and none has been merged or closed. Every pass
re-confirms the same blockers. More QA won't change the site. Reviewing the
queue will. This PR contains everything in #257 (which contains everything
before it), so **merge this one and close #245 and #248–#257 unmerged.**
If the queue isn't going to be worked soon, consider pausing this weekly
routine until it is.

## What a hiring manager sees

The shell holds up. All 17 routes return 200, each has one `<h1>`, there are
no console errors or broken images, and the custom 404 works. The writing and
positioning are still the strongest part.

The problems a technical evaluator would notice first are unchanged:

- **The share image is empty (11).** `/opengraph-image` returns 200 with
  **0 bytes**, so a link pasted into Slack or LinkedIn unfurls with no
  image.
- **A published essay is a placeholder (12/21).** "Where the data
  infrastructure moat actually lives" is still the one line "Placeholder —
  full essay coming soon." It's linked from the homepage and included in the
  sitemap and feed.
- **The live data products quietly show stale data (24–26).** The Pipeline
  Dashboard reports Vendor Feed as `success` with `"1434 pages failed"` and
  a last success of June 21, and reports 311 and EmberBrief as `success` with
  `recordCount: 0`. Boston 311's newest week (Nov 9) has 2 requests opened
  and a `medianDays` of 0, and no data has arrived since. EmberBrief's
  "current" conditions were observed on Jun 6.

## New this pass

- **28: SPX dashboard's 200-day SMA covers only the last ~4 months of the
  1Y chart.** The API fetches 420 calendar days, which is 289 sessions and
  yields only 90 SMA-200 points, so the line starts in July. Also, the
  "Golden Cross" chip reports a state (50 above 200), not a cross, and it
  shows in green next to "Trend: Bearish". Small fix, and noticeable to
  anyone who reads charts. Note: the RSI and MACD panels looked blank in a
  full-page screenshot, but they lazy-render when scrolled into view.
  That's not a bug.
- **29: Mobile header is 175px tall.** At 390px the wordmark and "Say hi"
  both wrap. Separately, `MetaStrip` doesn't wrap, so the "self-initiated"
  pill clips on tag-heavy project pages. Bundle with 13 and 23.
- **27 updated:** the chess picker overflow changes with the broadcast list
  (107px today, 251px last week). Same fix.

## Re-verified unchanged since 11-22

- 11: `/opengraph-image` → 200, 0 bytes.
- 12/21: placeholder essay is live and linked from the homepage.
- 13: 45px overflow at 390px on every page (footer).
- 18: `/work/vendor_feed` → 200, ~800 KB, indexable.
- 20: sitemap `<loc>`s use the apex domain, which 307s to `www`, and
  no page emits `<link rel="canonical">`.
- 23: StackList overflow on Boston (72px) and EmberBrief (56px).
- 24, 25, 26: as above.
- `/rss.xml` 404s; the feed is at `/feed.xml`. That's not a bug, just noting
  it for anyone guessing the URL.

## Recommendation

1. Merge this PR and close #245 and #248–#257.
2. File and fix 11 and 12 first. Each is a small change and very visible.
3. Then 24, so the Pipeline Dashboard can show failures. 25 and 26 become
   visible after that.
4. Then a single mobile PR covering 13, 23, 27 and 29.
5. Then 28. It's a short fix in the SPX route.
