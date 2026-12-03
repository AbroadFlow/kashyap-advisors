# SEO / AEO / GEO Baseline Metrics

**Measurement date:** 2026-12-03  
**Status:** Source baseline recorded; production network/browser metrics unavailable. Do not interpret “unverified” as pass or fail.

## Repository baseline

| Metric | Baseline | Evidence |
|---|---|---|
| Framework/build | Vite 7.2.x, React 19.2.x, React Router 7.13.x, TypeScript 5.9.x | `package.json`; lockfile present |
| Rendering mode | Client-rendered SPA; SSR/prerender not found | `src/main.tsx:7-12`, `index.html:9-11`, Vite config |
| Declared page routes | 2 patterns: `/`, `/country/:country` | `src/App.tsx:10-13` |
| Auth/admin/private routes | None found in inspected public router; complete production inventory unverified | `src/App.tsx` |
| Initial head title | Generic “Kashyap Advisors” | `index.html:7` |
| Initial meta description/canonical/OG/JSON-LD | Not found | `index.html`, source search |
| Repository robots/sitemap | Not found | `public/` inventory and `rg --files` |
| Hreflang | Not found | repository search |
| Structured data | Not found | repository search for JSON-LD/schema |
| Homepage H1 count | At least 2 in source: brand heading and hero heading | `src/components/Header.jsx:31`; `HeroSection.jsx:75` |
| Content CMS/database | No CMS/database client or ORM found; content is in components/data module | `src/data/countriesData.js`, dependencies and source inventory |
| Deployment config | Not found in repository | `rg --files` for common config names |
| Working tree | Clean at audit start (branch `main`) | `git status --short --branch` |

## Live endpoint attempts

| Request | Result | Measurement status |
|---|---|---|
| `https://www.kashyapadvisors.com/` | DNS resolution failed (`curl` error 6; status `000`) | Unverified |
| `https://italy.kashyapadvisors.com/` | DNS resolution failed (`curl` error 6; status `000`) | Unverified |
| Both hosts `/robots.txt` | DNS resolution failed | Unverified |
| Both hosts `/sitemap.xml` | DNS resolution failed | Unverified |
| Web index lookup for corporate domain | Search tool surfaced a homepage result/copy | Evidence only of a search-indexed representation; not a live status, raw HTML or crawler test |
| Web open for Italy subdomain | Not accessible via web tool | Unverified |

The DNS failure may be specific to the audit environment. It is not evidence that the public domains are down.

## Not measured

No production HTTP status, redirect hops, TLS, response headers, robots policy, sitemap validity, deployed canonical, status/index directive, raw-vs-rendered DOM, broken link count, mobile usability, accessibility score, structured-data result, Lighthouse score, Core Web Vitals or crawler-log data could be measured. `node_modules` is absent and no Lighthouse or Chromium/Chrome binary is installed. No tests or dependencies were installed as part of this audit.

## Measurement plan after access

Capture each public route and host alias from a network that resolves the domains. Record status, redirect count, final URL, content type, canonical, robots meta/header, title, description, H1, sitemap inclusion and raw HTML text. Run a desktop/mobile Lighthouse pass on homepage and each page template; use CrUX/PageSpeed Insights or Search Console for field CWV. Validate sitemap XML and robots syntax, run a crawler against internal and external links, check JSON-LD with schema tools, test direct route loading/404s with Playwright, and compare JavaScript-disabled HTML to the rendered DOM. Report actual scores with date/device/network and retain raw reports.
