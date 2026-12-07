# AI quick answer audit

Site: https://accident-claims-scotland.com  
Date: 2026-12-07  
Method: crawl of the production build (`dist/`, prerendered HTML) plus live HTTP checks. No traffic, ranking or search-volume data was available, so none is quoted.

Rule applied: 40-80 word direct answer near the top of every content page; none on utility pages.

## Status

- 126 pages carry an `.answer-box` (41-72 words). 51 are also `rag-answer-capsule`.
- Pages without one: accessibility, privacy policy, contact, terms, cookie policy, complaints, /guides index, 404. All utility pages, correctly without one.
- No changes needed.
