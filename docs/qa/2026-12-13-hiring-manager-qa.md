# QA pass — reading willmaness.com as a VP-of-Product hiring manager

_2026-12-13. First pass since 2026-07-25 (`docs/qa/2026-07-25-hiring-manager-qa.md`).
All nine findings from the July passes have since been merged (#234–#241), so
this is a fresh read. Crawled the **live production site**
(`https://www.willmaness.com`) with a headless browser at desktop (1440px) and
mobile (390px), following every internal link (18 routes), capturing console
errors, failed requests, `<h1>`/meta tags, and horizontal overflow. External
links were checked with `curl`. Findings were cross-checked against source on
`main` (`dd40435`, last commit 2026-08-01)._

## Headline: the site's "live" claims have quietly gone stale

The pitch of this site is "I build things that work." The projects most likely
to impress a technical hiring manager are the live-data ones — and right now
most of them are visibly showing data that stopped flowing in June:

- **EmberBrief** says "Last checked Jun 6, 9:20 AM UTC" under copy promising a
  daily cadence.
- **Vendor intelligence feed** says "updated daily," but its newest item is
  Jun 29, 2026 and its last successful run was Jun 21.
- **Boston civic data** shows 3 departments (copy says nine), `0.0d` median
  close time everywhere, and "No data available" in the breakdown panel.
- **Pipeline Dashboard** — the page that exists to prove pipeline health —
  shows a green dot on all three pipelines, including the vendor feed with
  "1467 pages failed" and a last success six months ago.

Any one of these reads as "side project, abandoned." Together, and with the
health dashboard showing green over obvious failures, they undercut the
monitoring and data-quality story the site is trying to tell. A hiring manager
in data tooling will notice the green-dot-over-failure first.

The rest of the site holds up well: typography and layout are strong on
desktop, every page has exactly one `<h1>`, no 500s, the custom 404 and
status indicators from July all landed.

## Findings

| # | Finding | Priority |
| - | ------- | -------- |
| 01 | EmberBrief and Vendor feed are serving ~6-month-old data under "daily" claims | High |
| 02 | Pipeline Dashboard reports healthy (green) for failing/empty pipelines; copy is stale | High |
| 03 | Boston 311 dashboard renders zeroed/empty data | High |
| 04 | Placeholder essay is published and featured on the homepage | High |
| 05 | "Book a time" link on About goes to a 404 (cal.com/willmaness) | High |
| 06 | Every page scrolls horizontally on mobile (footer links overflow) | Medium |
| 07 | GitHub profile link may point to the wrong account; social links hardcoded twice | Medium |
| 08 | SEO metadata gaps: no canonical, duplicate/inaccurate descriptions | Low |
| 09 | Recharts zero-size console warning on Boston dashboard | Low |
| 10 | Discussion: the site has been quiet since August | Low / discussion |

Full write-ups, with repro steps and suggested fixes, are in
`docs/qa/issue-drafts/2026-12-13/`.

## What I didn't check

- **Lighthouse.** Not run this pass (no Lighthouse install in the QA sandbox).
  The 95+ requirement remains unverified since July.
- **Root causes for 01–03.** I confirmed the symptoms against the live site
  and `/api/pipeline-status`, but didn't have production DB or API-key access
  to diagnose why ingestion stopped. Issue #210 (expired Ember weather key)
  from July is a likely contributor for Ember.
- **GitHub profile (07).** `github.com/wkmaness` returned 403 from the sandbox,
  so I couldn't confirm whether it's Will's account.
- The `lichess.org` 429 seen on `/work/chess` is upstream rate limiting; the
  tracker still rendered tournaments correctly.

## Bottom line

Fix 01–05 before sending this link to anyone. 04 and 05 are ten-minute fixes;
01–03 are one investigation (why did the pipelines stop in June, and why does
the status endpoint call that "success").
