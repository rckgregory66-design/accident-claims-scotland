# Implementation changelog

Site: https://accident-claims-scotland.com  
Date: 2026-12-07  
Method: crawl of the production build (`dist/`, prerendered HTML) plus live HTTP checks. No traffic, ranking or search-volume data was available, so none is quoted.

- Titles shortened to 49-62 characters on 17 pages (page metadata, Open Graph and Twitter titles kept in step).
- Meta descriptions shortened to 133-165 characters on 23 pages (including 4 guides in src/data/guides.ts). Topic words kept first; the 'Information only' disclaimer kept wherever it fits.
- src/data/roadTrafficPages.ts: related-link lists on car, pedestrian, passenger, serious-road-injury and road-defect pages now also link bus, child road, cycling, motorcycle, early insurer offers and fatal road pages. Each target now has 2-3 inbound links.
- seo-audit/: the 10 Prompt 1 reports.
