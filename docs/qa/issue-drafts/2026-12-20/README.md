# QA issue drafts — 2026-12-20

Drafts from `docs/qa/2026-12-20-hiring-manager-qa.md`. These **add to** the
ten drafts in `../2026-12-13/`, all of which were re-verified today and are
still open. None of these have been filed. Review them in this PR, then file
the ones you want (title and labels are in each file's frontmatter, ready for
`gh issue create` or the GitHub UI).

## Full open list (16)

| # | Title | Priority | Folder |
| - | ----- | -------- | ------ |
| 01 | Live-data projects (Ember, Vendor feed) serving June data | High | 12-13 |
| 02 | Pipeline Dashboard green for failing/empty pipelines | High | 12-13 |
| 03 | Boston 311 dashboard renders zeroed/empty data | High | 12-13 |
| 04 | Placeholder "data moat" essay live and featured | High | 12-13 |
| 05 | About "book a time" link 404s | High | 12-13 |
| **11** | **Homepage OG image renders as a 0-byte PNG** | **High** | 12-20 |
| **12** | **Lighthouse below 95 on all three required pages** | **High** | 12-20 |
| 06 | Horizontal scroll at mobile width | Medium | 12-13 |
| 07 | Verify GitHub link; move socials into content | Medium | 12-13 |
| **13** | **Chess tracker defaults to unsupported tournament; picker overflows** | **Medium** | 12-20 |
| **14** | **One Lichess 429 takes down the chess tracker** | **Medium** | 12-20 |
| **15** | **SPX SMA-200 partial; "Golden Cross" mislabeled** | **Medium** | 12-20 |
| 08 | SEO metadata: canonical, descriptions | Low | 12-13 |
| 09 | Recharts zero-size warning | Low | 12-13 |
| **16** | **Add a root `error.tsx` boundary** | **Low** | 12-20 |
| 10 | Discussion: quiet since summer | Discussion | 12-13 |

**Recommended order:** 11, 04, 05, and the `--hint` token fix from 12 first.
They're all small and they're what a recruiter sees first. Then 01–03 as one
pipeline investigation. 13 and 06 share the mobile-overflow fix.
