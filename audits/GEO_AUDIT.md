# Generative Engine Optimization Audit

**Audit date:** 2026-12-03  
**Domains:** `www.kashyapadvisors.com`, `italy.kashyapadvisors.com`

## Executive summary

The primary source-level blocker is client-only rendering: the shipped entry HTML has an empty React root and no SSR configuration. The repository also has no robots file or sitemap, no per-route canonical/metadata, and no structured data. Production crawler policy and reachability could not be verified because DNS resolution failed in this environment. A web search result surfaced the corporate site and its marketing copy, which is limited evidence of search-index inclusion, not a test of any named crawler or raw HTML.

Create accessible, cited, dated public pages and make them available in initial HTML. Keep crawler directives explicit and separate search retrieval crawlers from training crawlers. Do not treat `llms.txt` as required for AI search visibility; it is optional and cannot substitute for crawlable pages, internal links, citations or accurate sources.

## Crawler access matrix

| Crawler | Intended use distinction | Live robots/status/response checked? | Repository evidence / next step |
|---|---|---|---|
| Googlebot | Search indexing and retrieval | **Unverified** | No robots.txt in repository; fetch robots and route HTML from production, inspect Search Console. |
| Bingbot | Bing search indexing and retrieval | **Unverified** | Same; inspect Bing Webmaster Tools and live response. |
| OAI-SearchBot | OpenAI search retrieval crawler | **Unverified** | No deployed policy access. Test robots policy and request logs if available. |
| GPTBot | OpenAI model training crawler; distinct from OAI-SearchBot retrieval | **Unverified** | Decide training policy explicitly; do not assume a rule for one token governs the other. |
| PerplexityBot | Perplexity search/retrieval crawler | **Unverified** | No deployed policy or request log. Check current official crawler documentation before policy changes. |
| Claude-SearchBot | Anthropic search/retrieval crawler | **Unverified** | No deployed policy or request log. |
| ClaudeBot | Anthropic model-training crawler; distinct from Claude-SearchBot | **Unverified** | Decide training policy explicitly and validate exact user-agent semantics. |

No claim is made that any crawler is currently blocked or allowed. DNS requests for both target hosts returned resolution failure, and the repository has no robots file. Access decisions should be based on current official crawler documentation and the organization’s publishing/training policy. User-agent directives are not access control; sensitive/private URLs must be protected by authentication.

## Findings

| ID | Priority / severity | Evidence and recommended outcome |
|---|---|---|
| GEO-001 | P1 / High | `src/main.tsx:7-12`, `index.html:9-11`: client-rendered content is absent from initial shell. Make important public pages SSR/prerendered and verify raw responses. |
| GEO-002 | P1 / High | No robots.txt or sitemap in repository; both hosts' endpoints inaccessible. Publish tested, intentional directives and canonical-only sitemaps after host inventory. |
| GEO-003 | P1 / High | `index.html:3-8`: generic title and missing descriptions/canonicals/social tags; no JSON-LD found. Add accurate per-page entity and page identity; validate against visible text. |
| GEO-004 | P1 / High | `src/components/FeaturesSection.jsx:39-42, 69-72` and `src/components/B2BPartnershipSection.jsx:174,196-208`: unsupported outcome/rank/tuition/eligibility claims. Add dated primary evidence and scope, or qualify/remove. |
| GEO-005 | P2 / Medium | No source citations, visible author/reviewer, or update dates found. Provide source attribution and accountable editorial review. |
| GEO-006 | P2 / Medium | Homepage copy is broad and service-led; dedicated question pages are not routed (`src/App.tsx:10-13`). Add original, region-specific, citation-ready student guides rather than templated paraphrase. |
| GEO-007 | P2 / Medium | Both-domain relationship and domain-level organization identity are unverified. Maintain consistent legal/brand name, NAP/contact channels and organization references; differentiate the domains by audience and intent. |
| GEO-008 | P2 / Medium | `src/components/AnnouncementBanner.jsx:34-36`: dated intake claim is stale by audit date. Use a dated editorial calendar and official references; keep last verified visible. |

## Entity, attribution and citation readiness

The company name is consistent in source as “Kashyap Advisors,” and a Kathmandu location/contact set appears in page components/search-indexed text. The live corporate page was surfaced in search with Nepal-focused Italy consulting claims. Legal entity identity, business registration, persistent organization IDs, address consistency across both domains, and external corroboration were not independently confirmed. Use one canonical organization name and verified contact details across domains and profiles. Add JSON-LD only for truthful visible facts; do not assert ratings, review counts, awards, success metrics or credentials without evidence.

Improve citation readiness by stating dates and jurisdictions for policies, separating official facts from agency interpretation, linking primary sources adjacent to claims, and preserving original tables/checklists that add useful synthesis. Every number needs a definition and timeframe. Keep versioned historical pages from implying expired intakes are current.

## Deployment and measurement

No Cloudflare/Vercel/other deployment configuration was in the repository. DNS, headers, edge rules, bot protections, cache, firewall events and request logs are unverified. No hosting changes were made. With authorized read-only access, inspect robots and sitemap responses, TLS and redirect behavior, raw HTML for each route, CDN/WAF challenges for named bots, and server logs for crawler fetches. Use Search Console/Bing Webmaster and referral/analytics evidence to measure discovery; do not infer visibility from a single search snippet.

## Optional `llms.txt`

Could publish a short, maintained index if it helps humans and systems find key guides, but it is optional. It is not a substitute for an XML sitemap, robots directives, HTML pages, normal links or source citations, and its presence does not guarantee AI search visibility.

## Finding register

“Both” refers to shared repository evidence; whether both production hosts use this source was not established. All crawler policy statements remain unverified until production robots and edge behavior can be inspected.

| ID / priority / severity | Domain and URL | Source and observed evidence | Business impact | Recommended fix | Acceptance criteria | Effort | Verification |
|---|---|---|---|---|---|---|---|
| GEO-001 / P1 / High | Both; all public routes | `src/main.tsx:7-12`, `index.html:9-11`; empty initial app root and client mount. | Retrieval systems may not see substantive page text. | SSR/prerender public content. | Route-specific initial HTML includes body, headings, metadata and citations. | M-L, 3-8 days | Raw response versus rendered DOM and JS-disabled fetch. |
| GEO-002 / P1 / High | Both; `/robots.txt`, sitemap | No files in repository; production DNS resolution failed. | Discovery and crawler rules cannot be confirmed; crawlable pages may be missed. | Publish validated robots/sitemap and explicit separate search/training bot policy. | Both hosts return valid files and only canonical public URLs appear in sitemap. | S, 1-3 days plus access | Fetch endpoints, parse XML/directives and inspect logs. |
| GEO-003 / P1 / High | Both; all pages | `index.html:3-8`; only generic title, no route metadata or JSON-LD found. | Weak entity/page identity, snippets and citation attribution. | Add unique accurate metadata and visible-fact structured data. | Metadata unique per canonical route; JSON-LD validates and matches visible content. | M, 2-4 days | Crawl head; schema validator; compare to visible page. |
| GEO-004 / P1 / High | Both; homepage | `FeaturesSection.jsx:39-42,69-72`, `B2BPartnershipSection.jsx:174,196-208`; unsupported outcomes, ranking, tuition and eligibility statements. | Credibility and student trust risk; weak model citation readiness. | Cite and scope facts or qualify/remove claims. | Each number/absolute has public evidence, date, scope and methodology. | M, 2-5 days plus business review | Compare claim register with official sources/internal records. |
| GEO-005 / P2 / Medium | Both; future content | No source citations, named reviewer or update date found. | Systems/readers cannot trace claims or determine freshness. | Add citations, accountable authorship and review dates. | Every advice page has primary references, author/reviewer and current review date. | M, 2-4 days | Editorial and source audit. |
| GEO-006 / P2 / Medium | Both; public content | `src/App.tsx:10-13`; no question-led guide routes; homepage is marketing-led. | Limited original, answerable topical coverage to cite. | Publish useful localized guides grounded in primary sources and first-party experience. | Each priority question has a distinct, substantive, sourced indexable page. | L, 1-2 weeks | Query-to-URL map and source/quality review. |
| GEO-007 / P2 / Medium | Both domains; organization/entity pages | Repository does not establish domain role, legal identity or identity consistency across deployment. | Conflicting brand/contact facts and duplicate intent may weaken entity confidence. | Establish verified canonical organization details and distinct domain roles. | Verified name/contact are consistent; content overlap has documented canonical/redirect/link decisions. | M, 2-5 days | Compare live pages, business records and URL/content map. |
| GEO-008 / P2 / Medium | Both; homepage intake announcement | `src/components/AnnouncementBanner.jsx:34-36`; September 2026 intake marked open on audit date 2026-12-03. | Stale date decreases trust and misleads applicants. | Update/expire against official calendars and show verification date. | No expired intake claim remains; dates point to official source. | S, <0.5 day | Review live copy against official calendar after release. |
