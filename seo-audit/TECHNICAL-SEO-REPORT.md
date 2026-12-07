# Technical SEO report

Site: https://accident-claims-scotland.com  
Date: 2026-12-07  
Method: crawl of the production build (`dist/`, prerendered HTML) plus live HTTP checks. No traffic, ranking or search-volume data was available, so none is quoted.

## Repo checks (`npm run check`, before and after)

- check:placeholders, lint, typecheck: pass
- next build: pass, 139 static pages generated
- check:pillars, check:links, check:redirects: pass
- test:worker (enquiry worker): pass

## Build crawl

- 135 HTML files; 124 URLs in sitemap.xml
- One H1 per page, self-referencing canonicals, 0 broken internal links
- noindex: 404 and 9 location pages (deliberate)

## Hosting

Cloudflare Pages (`wrangler.toml`, output `./out`), enquiry form on a separate Worker (`wrangler.enquiry.toml`). GitHub Actions `quality.yml` runs the checks.

## Not measured

Core Web Vitals.
