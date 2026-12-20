# QA pass — willmaness.com through a VP-of-Product hiring manager's eyes

_2026-12-20. Follow-up to the 2026-12-13 pass
(`docs/qa/2026-12-13-hiring-manager-qa.md`). This branch sits on top of that
one (it hasn't been merged yet), so this PR replaces it. I crawled the
**live production site** with headless Chromium at 1440px and 390px (18
routes), recording console output, failed requests, `<h1>`/meta tags, and
horizontal overflow. I also ran **Lighthouse 12.2.1** against the three pages
the 95+ requirement covers, the first Lighthouse run since July. I fetched
each `og:image` directly and checked the findings against `main` (`dd40435`,
still the 2026-08-01 commit)._

## Headline: when someone shares the link, the preview is blank, and Lighthouse fails

Last week's ten findings all still reproduce (status below). This pass found
two **high** issues that are new to the 12-13 list:

1. **The homepage share image is a 0-byte PNG.** `/opengraph-image` returns
   `200 image/png` with an empty body, and `/`, `/about`, `/work`, and
   `/writing` all use it. When a recruiter pastes willmaness.com into Slack,
   LinkedIn, or email, the card has no image. The cause is one Satori rule:
   in `src/app/opengraph-image.tsx:38`, a `<div>` holding text plus a
   `<span>` has no `display: flex`. The project and essay OG images are fine
   (40–58 KB each). An August pass caught this (old draft 11), but it fell
   out of later consolidations.
2. **Lighthouse is below 95 on all three required pages.** These are the
   mobile preset scores, measured from the sandbox:

   | Page | Perf | A11y | Best practices | SEO |
   | ---- | ---- | ---- | -------------- | --- |
   | `/` | **94** | **93** | 100 | 100 |
   | `/about` | **88** | 100 | 100 | 100 |
   | `/work/boston-civic-data` | **73** | 96 | 100 | 100 |

   The accessibility failure is a token problem. `--hint` (`#8A8478`) on
   `--bg` (`#F7F3EC`) has a contrast ratio of 3.35:1, below WCAG AA's 4.5:1,
   and that token is used for every date and meta label. Performance is
   held back by LCP (3.5–3.6s on About and Boston) and, on Boston, by 750ms
   of total blocking time from the chart bundle.

Three older findings from the Nov passes also still reproduce. The 12-13
pass left them out, so I'm restoring them: the chess tracker defaults to a
tournament it can't render, one rate-limited PGN request breaks the whole
tracker, and the SPX 200-day average covers only 90 of 289 sessions. I also
re-flagged the missing root `error.tsx`.

## Status of the 2026-12-13 findings (all still open)

| # | Finding | 12-20 check |
| - | ------- | ----------- |
| 01 | Ember / Vendor feed serving June data | Still reproduces. Ember: "Last checked Jun 6." Vendor feed newest item is Jun 29, failed pages went from 1,467 to **1,587** |
| 02 | Pipeline Dashboard green on failing pipelines | Still reproduces. Same data, still says "Boston 311 and Chess," still says "static shape" |
| 03 | Boston 311 zeroed data | Still reproduces. "All 3 departments operating normally," `0.0d` ×3, breakdown empty, 311 run today with `recordCount: 0` |
| 04 | Placeholder moat essay live and featured | Still reproduces |
| 05 | cal.com/willmaness 404 | Still reproduces (`curl` → 404) |
| 06 | Mobile horizontal scroll | Still reproduces: 435px on most routes, 446 on Ember, 462 on Boston, **555 on Chess** (new worst case, see 13) |
| 07 | GitHub link / hardcoded socials | Couldn't verify again, `github.com/wkmaness` still returns 403 from the sandbox. Note: the repo itself has since **moved to `will-maness/will-maness-site`**, which makes it more likely the footer handle is wrong |
| 08 | No canonical / apex `og:image` | Still reproduces. Every `og:image` uses the apex host |
| 09 | Recharts width(-1) warning | Still reproduces, now **6×** per load on Boston |
| 10 | Quiet since summer | `main` still at 2026-08-01, newest essay still from May |

## New drafts this pass (`docs/qa/issue-drafts/2026-12-20/`)

| # | Finding | Priority |
| - | ------- | -------- |
| 11 | Homepage OG image renders as a 0-byte PNG (blank link previews) | High |
| 12 | Lighthouse below 95 on all three required pages (`--hint` contrast, LCP, Boston TBT) | High |
| 13 | Chess tracker opens on an unsupported tournament; picker overflows mobile to 555px | Medium |
| 14 | One rate-limited Lichess PGN request takes down the whole chess tracker | Medium |
| 15 | SPX: 200-day SMA covers only 90 of 289 sessions; "Golden Cross" label contradicts "Bearish" | Medium |
| 16 | No root `error.tsx`, so a runtime error drops the visitor out of the site chrome | Low |

## What I didn't check

- **Lighthouse variance.** These are single runs through the sandbox proxy.
  The scores are directionally right, but Perf could move a few points
  either way, so check them on Vercel Speed Insights or PageSpeed Insights
  before chasing decimals. The a11y contrast failure is deterministic.
- **Root causes for 01–03.** I don't have production DB or API-key access.
- **Finding 14 live.** Lichess didn't rate-limit any request during today's
  crawl, so 14 is confirmed from source (`BroadcastService.ts:388`) and from
  the 11-15 production repro, not from today's run.

## GitHub access note

The repo was **renamed/transferred to `will-maness/will-maness-site`**. The
QA session is still scoped to the old `williamkmaness-source` name. Git
pushes still work through the redirect, but GitHub API calls (opening PRs,
listing issues and PRs) are refused. Until the scheduled routine's
repository source is updated to the new name, these weekly passes can push
branches but can't open PRs or check whether earlier QA PRs merged.

## Bottom line

Before sending the link to anyone, fix 11 (a one-line change), 04 and 05
(about ten minutes each), and the `--hint` token from 12 (one line in
`globals.css`). After that, 01–03 is a single investigation into the stalled
pipelines.
