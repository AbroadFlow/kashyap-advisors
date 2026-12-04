# SEO / AEO / GEO Implementation Roadmap

This backlog is suitable for separate reviewable pull requests. Audit only; no product or deployment change is included. Confirm production architecture and business claim evidence before implementation.

## Domain and URL architecture recommendation

Assign distinct responsibilities before creating more URLs:

- **Corporate domain (`www`)**: organization, locations/contact, team and credentials, service overview, partnership information, and broad destination index.
- **Italy subdomain**: Italy-specific university admissions, scholarship, visa, cost, eligibility and application guides for Nepali applicants.
- Use stable descriptive paths, for example `/study-destinations/italy/` for corporate overview and `/guides/italy/student-visa-nepal/`, `/scholarships/dsu/`, `/universities/` on the specialist host. Pick one trailing-slash convention.
- Give genuinely distinct pages self-referencing canonicals. Do not canonicalize all Italy pages to the corporate homepage. If equivalent pages substantially duplicate content, select one owner and use a permanent redirect where consolidation is intended; use reciprocal hreflang only for real language/region equivalents.
- Add contextual cross-domain links, identify Kashyap Advisors consistently, and keep a shared organization/contact identity only where details are verified. Keep staging, authenticated, admin and private routes out of sitemaps and index; protect private pages with authentication.
- No claim is made that the Italy host currently duplicates corporate pages: its deployed content could not be inspected.

## Prioritized backlog

| PR | Priority | Work | Findings | Acceptance / verification | Estimate |
|---|---|---|---|---|---|
| PR-1: Production discovery and host policy | P0 | Obtain read-only DNS/hosting/Search Console access; map aliases, routes, host ownership, redirects, WAF and bot policy. Record intended canonical host per content class. | TECH-005, TECH-014, GEO-002 | Evidence-backed URL/host inventory; HTTP/HTTPS redirect matrix; crawler policy table; no unverified conclusions. | 0.5-2 days plus access |
| PR-2: Crawlable rendering and route responses | P1 | Add SSR or static prerender for public route templates; ensure direct country URLs and meaningful 404 behavior. | TECH-001, TECH-004, TECH-006, GEO-001 | Raw HTML includes route content and unique head; supported routes return 200; invalid route returns 404; JS-disabled check passes. | 3-8 days |
| PR-3: Metadata, canonicals and social previews | P1 | Implement per-route titles/descriptions/canonicals/robots/OG/Twitter; add truthful organization/page structured data after host strategy is settled. | TECH-003, TECH-006, TECH-013, GEO-003 | Crawl finds unique metadata; canonicals resolve; no unintended noindex; JSON-LD matches visible details and validator passes. | 2-4 days |
| PR-4: Robots, sitemap and crawl diagnostics | P1 | Generate sitemap(s) for canonical indexable pages, publish robots directives, add route inventory and status checks. Keep training bot policy separate from search retrieval policy. | TECH-002, TECH-005, GEO-002 | Both production hosts return valid robots/sitemap; sitemap URLs are 200/canonical/indexable; named user-agent policy documented and tested. | 1-3 days plus access |
| PR-5: Claim evidence and freshness governance | P1 | Inventory claims; gather internal outcome records and official references; replace unsupported absolute claims; refresh expired intake text. | TECH-010, TECH-011, AEO-003/004, GEO-004/008 | Every quantitative/superlative claim has scope, date and evidence or is removed/qualified; official-policy assertions have current primary citation. | 2-5 days plus business review |
| PR-6: Student guide content system | P1 | Create 3-5 high-value question pages from query/lead data using cited answer-first template, real author/reviewer and review dates. | AEO-002/005/006/007, GEO-005/006 | Each page has a direct answer, requirements/steps, caveats, official sources, author, dates and useful internal links; raw HTML is indexable. | 1-2 weeks content + engineering |
| PR-7: Internal links, headings and accessibility | P2 | Fix placeholder anchors, semantic H1 outline, mobile menu/focus/labels and meaningful image alternatives. Add contextual hub links. | TECH-008/009, TECH-007 | No placeholder links or dead internal targets; one H1 per page; keyboard and mobile checks pass; image alternatives reviewed. | 2-4 days |
| PR-8: Performance baseline and image delivery | P2 | Measure production mobile/desktop CWV; optimize critical image, dimensions, responsive variants, caching and JS only from measured bottlenecks. | TECH-007, TECH-014 | Report lab and field metrics by template; LCP/INP/CLS field status recorded; agreed budgets and regression check established. | 2-5 days after baseline |
| PR-9: Domain differentiation and duplication cleanup | P2 | Compare both domains’ pages and query intent; consolidate true duplicates and establish cross-domain contextual linking. | TECH-003/013, GEO-007 | Content/URL map approved; each page has a clear target user/query; canonical/redirect/alternate graph has no conflict. | 2-5 days |
| PR-10: Ongoing validation | P3 | Add scheduled crawl, sitemap, broken-link, metadata, structured-data and stale-date checks; review crawler logs and webmaster reports. | All | CI/report catches critical regressions without blocking unrelated deploys; monthly owner and cadence documented. | 2-4 days |

## Priority definitions

- **P0**: resolve access/host uncertainty before changing indexing behavior.
- **P1**: crawling/indexing, raw content, metadata, trust and high-risk claims.
- **P2**: content depth, structure, accessibility and measurable performance improvements.
- **P3**: recurring monitoring and refinement after core foundations.

## Rollout guardrails

1. Test on staging and compare raw HTML, rendered DOM and direct-route statuses.
2. Preserve forms, existing navigation, authentication and student data behavior; audit source did not identify private routes, but verify before sitemap generation.
3. Use redirect maps for any URL change; check both hosts and aliases after deployment.
4. Do not deploy audit findings without separate explicit approval. No production code was changed in this audit.
