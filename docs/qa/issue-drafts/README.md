# QA issue drafts

Draft GitHub issues from the hiring-manager QA passes. Nothing here is a
filed issue yet. Review and approve them in the PR first, then file the ones
you want tracked (the title and labels are in each file's frontmatter).

## 2026-12-06 pass — drafts 10–22 (new, awaiting review)

From `docs/qa/2026-12-06-hiring-manager-qa.md`, run against live production.

| # | Title | Priority |
| - | ----- | -------- |
| 10 | "Book a call" links to an unclaimed Cal.com username (404) | High |
| 11 | Flagship moat essay is a published placeholder ("9 min read") | High |
| 12 | Chess Tracker fails entirely when one Lichess PGN request is rate-limited | High |
| 13 | Vendor intelligence pipeline has produced no new data since Jun 21 | High |
| 14 | EmberBrief shows "current conditions" from Jun 6 | High |
| 15 | Pipeline Dashboard reports stale and failing pipelines as healthy | High |
| 16 | Boston 311: 0.0d median close times, empty breakdown, 3 of "nine" depts | Medium |
| 17 | Every page scrolls horizontally on mobile (footer row) | Medium |
| 18 | Add canonical URLs and use the www host consistently | Medium |
| 19 | `/work/vendor_feed` renders every entity in one unpaginated page | Low |
| 20 | Social links are hardcoded; GitHub handle ≠ repo owner | Low |
| 21 | Metadata polish: 404 title, `/work` description | Low |
| 22 | Consider: site reads as paused (freshness signals) | Low / discussion |

**Recommended order:** fix 10 and 11 first (both sit on the conversion path
and are quick), then 15 (so the dashboard stops reporting false health), then
13, 14, and 12.

---

## 2026-07-11 pass — drafts 01–09 (historical)

**Status as of 2026-12-06:** 01–08 are fixed on `main` and verified on
production (#234–#241 merged). 09 is still an open editorial call.

**2026-07-18 follow-up:** re-verified all 9 against current `main` — see
`docs/qa/2026-07-18-hiring-manager-qa.md`. All still open and unfixed; 04 and
05 picked up new detail (each file has a dated "Update" note inline).

**2026-07-25 follow-up:** re-verified all 9 again — see
`docs/qa/2026-07-25-hiring-manager-qa.md`. **Real fix PRs now exist for 8 of
the 9** (#234–#241), filed after the 07-18 pass. Only #240 (finding 07) has
been merged; #234, #235, #236, #237, #238, #239, and #241 are open with
green CI and no reviews yet. No new findings this pass — the site itself is
unchanged from 07-18 except for the one merged fix.

| # | Title | Priority | Fix PR | Status |
| - | ----- | -------- | ------ | ------ |
| 01 | `/work/vendor_feed` legacy route crashes with an unhandled 500 | High | #234 | Open |
| 02 | `/ember` is an indexable duplicate of `/work/ember` | High | #236 | Open |
| 03 | About page renders two `<h1>` elements | Medium | #238 | Open |
| 04 | Live-data widgets show raw error string instead of designed fallback | Medium | #235 | Open |
| 05 | Work index doesn't show in-progress status (per execution brief) | Medium | #237 | Open |
| 06 | Add a custom 404 page | Low | #239 | Open |
| 07 | Remove unused create-next-app placeholder assets | Low | #240 | **Merged** |
| 08 | MEMORY.md is stale and Phase 1 quiz is missing | Low | #241 | Open |
| 09 | Consider: "Sable" doesn't reinforce the technical-fluency narrative | Low / discussion | — | No PR (editorial call) |

**Recommended next step:** review and merge #234–#239 and #241 — they're the
actual fixes for this list and have been sitting ready since 07-18.
