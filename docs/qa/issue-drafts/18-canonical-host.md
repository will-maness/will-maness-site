---
title: "Add canonical URLs and use the www host consistently"
labels: seo, medium-priority
---

## Problem
No page emits `<link rel="canonical">`. `metadataBase` in
`src/app/layout.tsx:29` is `https://willmaness.com`, so the sitemap, OG image
URLs, and RSS all point at the apex. The apex then **307** (temporary)
redirects to `www`.

## Acceptance criteria
- [ ] Choose one host (recommended: make the redirect a permanent 308 and use `https://www.willmaness.com` as `metadataBase`, or flip the Vercel primary domain to the apex)
- [ ] Set `alternates.canonical` per page via `generateMetadata`
- [ ] Sitemap and feed URLs match the canonical host
