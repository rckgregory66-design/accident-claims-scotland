# SEO audit report (Prompt 1)

Site: https://accident-claims-scotland.com  
Date: 2026-12-07  
Method: crawl of the production build (`dist/`, prerendered HTML) plus live HTTP checks. No traffic, ranking or search-volume data was available, so none is quoted.

## Summary

accident-claims-scotland.com (Next.js 16 static export on Cloudflare Pages) has 135 built pages, 124 in sitemap.xml. The repo's own `npm run check` (placeholders, lint, typecheck, build, pillar pages, internal links, redirects, enquiry worker tests) passed before and after. Every content page already has an answer box of 41-72 words (`.answer-box`, 51 of them also marked as RAG answer capsules) and 63 pages have a 'Key points summary'. The issues were metadata length and a few weakly linked road-accident pages.

## Findings

- 17 titles over 65 characters (up to 75), so search results would cut them off.
- 23 meta descriptions over 175 characters (up to 208); many ended with a repeated 'Information only, not legal advice.' that pushed the topic words past the cut-off.
- 6 road-accident pages had 1-2 inbound internal links: bus, child road, cycling, early insurer offers, fatal road, motorcycle.
- 9 location pages (Ayr, Borders, Dumfries, Dundee, Falkirk, Inverness, Paisley, Perth, Stirling) are deliberately `noindex, follow` in code and left out of the sitemap. Left as is: a deliberate content decision.
- 404 page: 'Page Not Found' title, noindex. Correct.
- No duplicate titles or descriptions among indexable pages, one H1 per page, self-canonicals, 0 broken internal links.

## Changes made

- Titles shortened to 49-62 characters on 17 pages (page metadata, Open Graph and Twitter titles kept in step).
- Meta descriptions shortened to 133-165 characters on 23 pages (including 4 guides in src/data/guides.ts). Topic words kept first; the 'Information only' disclaimer kept wherever it fits.
- src/data/roadTrafficPages.ts: related-link lists on car, pedestrian, passenger, serious-road-injury and road-defect pages now also link bus, child road, cycling, motorcycle, early insurer offers and fatal road pages. Each target now has 2-3 inbound links.
- seo-audit/: the 10 Prompt 1 reports.

## Not changed (and why)

- Descriptions of 166-175 characters left alone: they fit within most result snippets.
- Noindexed location pages not changed (deliberate).
- No body or legal content changed.
- Core Web Vitals not measured (Lighthouse blocked in this environment).

## Reports

PAGE-SEO-INVENTORY, KEYWORD-MAPPING, INTERNAL-LINKING-MAP, AI-QUICK-ANSWER-AUDIT, CONTENT-GAP-ANALYSIS, TECHNICAL-SEO-REPORT, IMPLEMENTATION-CHANGELOG, FINAL-VERIFICATION-REPORT, POST-DEPLOYMENT-CHECKLIST.
