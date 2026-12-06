# QA pass — reading willmaness.com as a technical product hiring manager

_2026-12-06. Fresh pass against the live production site
(`https://www.willmaness.com`), not a local build. Crawled all 17 sitemap
URLs plus `/ember`, `/work/vendor_feed`, a 404 path, and `/feed.xml` at
desktop (1440px) and mobile (390px) with headless Chromium, capturing
console errors, failed requests, `<h1>`/meta/canonical tags, horizontal
overflow, and external link health. Findings cross-checked against source on
`main` (`dd40435`)._

## Status of the previous pass

All seven fix PRs from the 07-25 pass (#234–#239, #241) are merged. Every one
of findings 01–08 is verified fixed on production: `/work/vendor_feed`
returns 200, `/ember` carries `noindex, follow`, `/about` has one `<h1>`, the
custom 404 renders inside the site chrome, and work cards show status
badges. Finding 09 (Sable positioning) remains an open editorial call.

## The read, as a hiring manager

The bones are good. The typography and palette feel considered, pages load
fast, there are no console errors on first-party code, and the project
writeups do what they're supposed to: they frame a product question, then
show the system. For a VP-of-Product candidate, that framing is the right
instinct.

The problem is what happens after the framing. **Almost every live demo is
visibly broken or stale**, and the site has had no commits since August 1.
A data-tooling hiring manager will click the live widgets first, because
that's the part that's hard to fake. Today they'd find:

- **Chess Tracker** shows "Could not load tournament data." on every load
  (3 of 3 attempts). One rate-limited Lichess request takes the whole widget
  down.
- **Vendor intelligence feed** says it runs "every morning." The newest item
  is from Jun 29. The pipeline's last success was Jun 21, and 1,451 pages
  have failed since then.
- **EmberBrief** shows "current conditions" from **Jun 6**, even though its
  cron ran this morning.
- **Pipeline Dashboard**, the page whose whole job is reporting pipeline
  health, shows all three pipelines as `success`, including the vendor feed
  that hasn't succeeded in 5½ months. For this audience, that's the most
  damaging thing on the site: a monitoring tool that can't detect a failure.
- **Boston 311** loads, but every department shows a median close time of
  `0.0d`, the request-type breakdown says "No data available," and the copy
  promises nine departments while the page shows three.

Separately, two trust breakers sit on the conversion path:

- **"Book a call →"** on `/about` links to `cal.com/willmaness`, which is an
  unclaimed username (Cal.com 404: "The username /willmaness is still
  available").
- **The flagship essay**, "Where the data infrastructure moat actually
  lives," is listed on `/writing` and in the RSS feed as a "9 min read." The
  body says "Placeholder — full essay coming soon." This is the thesis piece
  for the exact audience the site targets.

## Smaller findings

- Every page overflows horizontally by 45px at 390px wide. The cause is the
  footer link row (`flex gap-[24px]`, no wrap). Project pages with a stack
  list overflow more (72px on Boston) because of the right-aligned cadence
  labels.
- No page has a `<link rel="canonical">`. The sitemap, OG images, and RSS
  all use the apex `willmaness.com`, which 307-redirects to `www`.
- `/work/vendor_feed` renders every extracted entity in one unpaginated page
  (about 129k characters of text, roughly 7s to load). It also has no
  project OG image.
- The footer GitHub link points to `@wkmaness`, but the public repo (which
  is "part of the credibility pitch") lives under `williamkmaness-source`.
  The social links are also hardcoded in `Footer.tsx` and
  `about/page.tsx`, which breaks the no-hardcoded-copy rule.
- The 404 page's `<title>` is just "Will Maness". `/work`'s meta
  description ("Projects and writing by Will Maness.") is thin.
- Freshness: the newest essay is from May 2026, 7 of 10 projects are badged
  "In progress," and the Seasonal Palette summary still says "This is the
  first working slice."

## Not checked / caveats

- Lighthouse was not re-run this pass. Lichess 429s may vary with load, but
  the all-or-nothing failure mode is a code issue either way. GitHub profile
  existence couldn't be verified from the sandbox, so I'm flagging it for
  confirmation rather than asserting it's broken.

## Bottom line

The 07-25 backlog is cleared. The new risk is decay, not bugs in new code:
the live pipelines that make this site credible have quietly stopped working,
and nothing on the site (including the health dashboard built to catch this)
says so. Fix the two conversion-path breakers (cal link, placeholder essay)
this week. Then restore or honestly label the stale pipelines.
Issue drafts 10–22 are in `docs/qa/issue-drafts/`.
