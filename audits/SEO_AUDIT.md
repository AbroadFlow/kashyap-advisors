# Technical SEO Audit

**Audit date:** 2026-12-03  
**Targets:** `https://www.kashyapadvisors.com` and `https://italy.kashyapadvisors.com`  
**Repository:** current checkout, branch `main`; audit only, no application or deployment changes.

## Executive summary

The checked-in site is a Vite 7 + React 19 client-rendered SPA using React Router 7. The repository defines a homepage and `/country/:country`, but it contains no SSR/prerendering, route metadata, robots file, sitemap, structured data, or deployment/hosting configuration. The initial HTML is a generic shell with an empty `#root`; consequently, crawler access depends on JavaScript execution unless production has an untracked rendering layer. The public domain content appeared in web search, but that does not prove raw HTML accessibility or complete crawlability.

The most important work is to establish the actual production host behavior, ensure public routes deliver meaningful crawlable HTML and route-specific metadata, publish a validated sitemap/robots policy, and substantiate prominent success-rate and admissions claims. No production change was made.

## Stack, routes and architecture

- `package.json`: Vite `^7.2.4`, React/React DOM `^19.2.0`, React Router DOM `^7.13.0`, TypeScript `~5.9.3`; Tailwind 4 dependencies. Scripts are `dev`, `build`, `lint`, `preview`.
- `vite.config.ts`: Vite React plugin and `@` alias. No SSR/prerender or deployment adapter is configured.
- `src/main.tsx:7-12`: `createRoot` and `BrowserRouter` mount client app.
- `src/App.tsx:10-13`: public paths `/` and `/country/:country`; no explicit not-found route. No authentication/admin/private route appears in the inspected router. Other API/form endpoints are not public page routes.
- Content is embedded in React components and `src/data/countriesData.js`; no CMS, database client, ORM, or content API was found. Contact form/API architecture needs runtime/config inspection; no database architecture can be established from the repository.
- Deployment, DNS, CDN, Cloudflare/Vercel, server rewrites, and hosting config are absent from this checkout.

## Findings

| ID | Priority / severity | Evidence and impact | Remediation and acceptance |
|---|---|---|---|
| TECH-001 | P1 / High | [TECH-001](TECHNICAL_FINDINGS.json): client-only rendering; empty initial HTML shell. Risk: crawlers/answer engines without JS see no substantive content. | SSR/prerender public routes. Raw response includes each page's H1, body and metadata without JS. |
| TECH-002 | P1 / High | [TECH-002](TECHNICAL_FINDINGS.json): no repository robots.txt or sitemap found. Live endpoints unverified. | Publish valid robots and XML sitemap on each intended host; sitemap lists only canonical, indexable 200 URLs. |
| TECH-003 | P1 / High | [TECH-003](TECHNICAL_FINDINGS.json): generic title only; no description, canonical, social metadata, robots policy or JSON-LD in source. | Unique route metadata; consistent canonical/social tags; validate truthful structured data. |
| TECH-004 | P1 / High | [TECH-004](TECHNICAL_FINDINGS.json): BrowserRouter route setup; deployment fallback unknown; no catch-all. | Direct route loads work; unknown paths produce intentional 404 and are excluded from index. |
| TECH-005 | P1 / High | [TECH-005](TECHNICAL_FINDINGS.json): DNS failed for both hosts; aliases and redirects could not be tested. | Confirm host strategy and one-hop HTTPS redirects; no duplicate 200 aliases or redirect loops. |
| TECH-006 | P2 / Medium | [TECH-006](TECHNICAL_FINDINGS.json): country detail uses dynamic client route with no discovered route-specific metadata. | Unique, substantive route pages and valid-slug handling; invalid country gives not-found. |
| TECH-007 | P2 / Medium | [TECH-007](TECHNICAL_FINDINGS.json): assets and image usage exist; production payload, dimensions, loading and LCP unmeasured. | Responsive images, dimensions and intentional loading verified by mobile performance audit. |
| TECH-008 | P2 / Medium | [TECH-008](TECHNICAL_FINDINGS.json): footer has `href="#"`; navigation is primarily homepage fragments. | Remove placeholders; make important pages discoverable with descriptive links. |
| TECH-009 | P2 / Medium | [TECH-009](TECHNICAL_FINDINGS.json): brand H1 in header and hero H1 imply multiple H1s on homepage. | One descriptive H1 per route and logical heading outline. |
| TECH-011 | P2 / Medium | [TECH-011](TECHNICAL_FINDINGS.json): banner says September 2026 intake is open although audit date is December 2026. | Update or expire with current official dates and verification date. |
| TECH-012 | P3 / Low | [TECH-012](TECHNICAL_FINDINGS.json): no filter/pagination logic found; query URL behavior remains unverified. | Document/canonicalize any future parameter variants. |
| TECH-013 | P2 / Medium | [TECH-013](TECHNICAL_FINDINGS.json): no hreflang found; relationship between domains not established. | Add reciprocal hreflang only for genuine equivalent localized URLs; otherwise self-canonical distinct content. |
| TECH-014 | P2 / Medium | [TECH-014](TECHNICAL_FINDINGS.json): no deploy config or performance test tooling/metrics available. | Establish production lab/field metrics and inspect hosting headers once access exists. |

## Technical checklist and evidence limits

- **Status, redirects, HTTPS, hostname:** unverified. Curl DNS resolution failed with error 6 for both domains. The web search index surfaced the corporate homepage, which is not an HTTP status/redirect test.
- **Raw HTML vs rendered DOM:** repository evidence shows an empty React mount in `index.html:9-11`; production response unavailable.
- **Robots, XML sitemap, indexability:** no files present in repository. Deployed directives and indexability unverified.
- **Titles/descriptions/canonical/OG/Twitter:** source head has only generic title and broken-looking PNG favicon declaration (`index.html:5-7`). No route head manager found.
- **Headings and internal links:** homepage has likely multiple H1s; navigation is mostly fragment links; footer includes placeholder `#` anchors. A full rendered crawl was unavailable.
- **Images:** AVIF/WebP and JPEG assets exist. Some images have descriptive alt; VisaPhotoFlow uses empty alt, appropriate only for decorative content. Production image resizing, compression, dimensions and lazy-loading not verified.
- **Pagination/filtered URLs:** no such public routing found; query behavior unverified.
- **Hreflang:** none found in repository. English document language is declared. Locale equivalence is not established.
- **Accessibility/mobile:** responsive class names and mobile menu exist, but no browser or accessibility run was possible. Keyboard/focus, contrast, form labels and mobile viewport behavior remain unverified.
- **CWV/Lighthouse:** unverified; no `node_modules`, Lighthouse, or browser binary. No synthetic or field metrics were fabricated.
- **Structured data:** none found in source; deployed markup unverified.
- **Broken links:** placeholder footer anchors observed; comprehensive link status crawl unavailable.

## Automated checks attempted

Direct `curl -L` requests were attempted for both homepages, `/robots.txt`, and `/sitemap.xml`. Each domain lookup failed (`Could not resolve host`, HTTP status `000`), so HTTP status, redirects, response headers, robots, sitemap and deployed HTML remain unverified. Lighthouse/Playwright were unavailable because dependencies and browser binaries are not installed. No package installation was run.

## Domain strategy

The repository appears to ship one shared SPA and does not prove that the Italy subdomain has separate code or content. Search-indexed corporate copy is Italy-first. Before optimizing both hosts, inventory every deployed URL and compare page text, template, target audience and query intent. Recommended division: corporate host for organization, team, services, contact and broader destinations; Italy host for detailed Italy admissions, scholarships, university, visa and student guidance. Use separate self-canonicals for genuinely distinct pages. Consolidate materially duplicate equivalents to one preferred URL with permanent redirects or canonical only when appropriate. Link between domains in context and avoid blanket cross-domain canonicalization. See [IMPLEMENTATION_ROADMAP.md](IMPLEMENTATION_ROADMAP.md).

## Required access for completion

Read-only DNS/hosting/CDN access, production HTTP access from a resolvable network, and Search Console/Bing Webmaster/CrUX data are needed to close live-host, crawl-policy, index coverage and CWV checks. All such gaps are recorded as unverified in [TECHNICAL_FINDINGS.json](TECHNICAL_FINDINGS.json).
