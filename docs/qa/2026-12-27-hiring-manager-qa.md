# QA pass, 2026-12-27: willmaness.com as a technical product hiring manager

## Verdict

I'd take the call on the strength of the design and the project framing, but I'd arrive with doubts. The site's pitch is "I build and run data products", and every live data pipeline on it is broken while its own health page says all is well.

This pass read the pipeline logs as well as the pages, and found causes that earlier passes could only describe as symptoms.

## Why the live data is broken

| Product | What a visitor sees | Cause |
| - | - | - |
| Vendor Feed | Nothing newer than Jun 29 | The Anthropic API account is out of credit |
| Vendor Feed search | Likely "No results" for any query | The API returns 502; the Upstash index is the probable cause |
| Boston 311 | "All 3 departments operating normally" | The city moved to a new dataset. The old one has 2 cases since Nov 9, the new one 29,156 |
| EmberBrief | June 6 weather shown as current | Probably the expired key in #210 |
| Pipeline Dashboard | Three green pipelines | Health checks ignore age and failures |

**Vercel builds have also failed since Aug 23**, so a merged fix may not reach production. Check that first (draft 01).

## What works

- All 17 sitemap pages return 200, and the pages that loaded fully have one `<h1>` and no broken images.
- The design is distinctive and considered. It doesn't look like a template.
- The Boston write-up opens with a real operating problem and defends its method choices. That is the product thinking I'd be hiring for.
- The S&P 500 dashboard loads current data.

## What would cost Will the interview

1. **Broken contact path.** "Book a call" is a 404.
2. **An unwritten essay on the homepage**, on the topic most relevant to the role.
3. **A blank preview** when someone shares the homepage link.
4. **A health dashboard that can't detect failure.** It invites the exact interview question Will wouldn't want.
5. **No evidence of impact.** The site shows what was built, but not what changed because of it.

## Order of work

1. Get Vercel building (01).
2. Account fixes that only Will can make: Anthropic credit (02), Upstash (03), Synoptic (#210), Cal.com (09).
3. Two small content and code fixes: the share image (07) and the placeholder essay (08).
4. The 311 dataset change (04), then honest pipeline health (05).
5. The rest, by priority.

The 17 drafts are in [`issue-drafts/2026-12-27/`](issue-drafts/2026-12-27/README.md).

## How this was checked

- Crawled production at 1440px and 390px, called each public API, read the latest GitHub Actions logs plus samples back to Oct 1, and queried the city's data portal.
- All 471 tests pass on `main` (`dd40435`, unchanged since Aug 1).
- **Crawl limits:** my crawl ran too many pages at once and triggered Vercel's bot protection. The resulting 403s and failed scripts came from the test and are not reported as site bugs. A few page and width combinations did not load, and the chess, Vendor Feed and palette pages did not render at desktop width.
- **Not re-tested today:** Lighthouse, the chess tracker's live behaviour, and the search box in a browser. The drafts say where they rely on earlier passes or source code.
- **No access to:** Vercel logs, Upstash or the Synoptic account.
