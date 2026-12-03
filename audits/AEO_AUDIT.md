# Answer Engine Optimization Audit

**Audit date:** 2026-12-03  
**Scope:** Source content in the current repository and the two named domains. Live Italy subdomain content could not be fetched.

## Executive summary

The public site offers broad service and destination messaging but the checked-in application has no dedicated, crawlable question-and-answer pages, FAQ content, visible citations, article dates, or author/reviewer credentials. The homepage uses client rendering and lacks initial HTML content, so direct answers rely on JavaScript. High-stakes claims about visas, tuition, DSU benefits and eligibility are displayed as short assertions without the conditions, official sources, dates or methodology a student needs to make a decision.

Prioritize crawlable educational landing pages with concise direct answers, eligibility tables, stepwise instructions, dated primary-source citations and qualified authorship/review. FAQ structured data should not be treated as a shortcut to visibility; content must serve students first.

## AEO findings

| ID | Priority / severity | Evidence | Student and answer-engine impact | Recommended fix and acceptance |
|---|---|---|---|---|
| AEO-001 | P1 / High | `src/main.tsx:7-12`, `index.html:9-11`; source produces empty React mount. | A direct question answer may not be in the initial HTML or usable by non-JS systems. | Prerender/SSR public educational routes. Raw HTML includes answer text, source links and page metadata. (See TECH-001.) |
| AEO-002 | P1 / High | `src/App.tsx:10-13`; only home and country-detail routes; no article/FAQ route found. | Search intent such as “How do Nepali students apply to Italian universities?” lacks a focused canonical destination. | Build a question-led information architecture, with a distinct URL per validated intent and internal links from service/country hubs. |
| AEO-003 | P1 / High | `src/components/B2BPartnershipSection.jsx:196-208`: CGPA/marks and gap claims lack conditions/source/date; line 174 makes broad tuition/post-study mobility claims. | Students may misapply general claims to specific institutions, regions or visa cases. | Replace blanket thresholds with program-specific ranges and caveats; link university/region/official government requirements and provide last-verified dates. |
| AEO-004 | P1 / High | `src/components/FeaturesSection.jsx:39-42, 69-72`; success and ranking assertions lack denominator, period or provenance. | Claims are not independently answerable or trustworthy; high-stakes decisions require clear evidence. | Provide auditable outcome methodology, period, sample size and distinction between admissions and visa decisions, or remove unsupported claims. (See TECH-010.) |
| AEO-005 | P2 / Medium | No author, reviewer, published date, updated date, or visible citation pattern found in repository. | Readers and answer systems cannot establish expertise, accountability or freshness. | Add real named authors/reviewers and credentials, original/review dates, editorial policy and references on advice pages; do not invent credentials. |
| AEO-006 | P2 / Medium | Homepage is a long component-composed page; no FAQ or semantic answer blocks found. | Answers are mixed into marketing sections and hard to extract or cite precisely. | Use descriptive question headings followed by a brief direct answer, then context, eligibility table, exceptions, steps, source and date. |
| AEO-007 | P2 / Medium | No clear official references found in inspected claims/content. | Advice about admissions, scholarships and visas lacks verifiable authority. | Cite current university, scholarship authority, Universitaly, Italian diplomatic mission and Nepal-side official sources where applicable; link directly to relevant guidance. |

## Content and question coverage

The currently visible information is mostly promotional and broad service descriptions. It can support a top-level “what the consultancy does” answer, but it does not supply decision-ready, sourced answers for common student questions. Candidate pages to validate with Search Console, keyword research and counselor logs:

1. **How can a Nepali student apply to an Italian university?** Give an ordered process, document checklist, application portal links, timing and exception paths.
2. **What are the current student visa requirements for Italy from Nepal?** Separate official requirements from agency support; source the responsible embassy/visa center and explain that individual decisions rest with authorities.
3. **How do regional/DSU scholarships work for international students?** Explain regional differences, income documentation, deadlines, renewal conditions, benefits and source per region; avoid a universal stipend amount.
4. **What does studying in Italy cost?** Break down tuition, regional taxes, housing, living costs, insurance and visa proof-of-funds; give dated ranges and location-specific caveats.
5. **Which Italian universities/programs accept my academic profile?** Explain that thresholds vary by program and year; link to official admissions pages instead of promising generalized eligibility.
6. **Do I need IELTS or another language test?** Distinguish course language, university requirements and visa documents; cite each target institution.
7. **What are application and scholarship deadlines for the 2027 intake?** Publish year-specific timelines with source and update timestamp; archive or redirect expired versions carefully.

These are content opportunities, not verified keyword demand. Validate prioritization from first-party query and lead data before production.

## Article template for answerability

- Page title phrased for the user’s actual question; one clear H1.
- A 40–80 word direct answer at the top, followed by scope and “as of” date.
- Requirements table with item, who needs it, issuing authority and caveats.
- Ordered instructions with official destination links and realistic timing ranges.
- A “what varies” section that separates university, region and visa authority rules.
- Source list linking to primary references; identify what the consultancy independently observed.
- Named author and qualified reviewer with relevant, verifiable role; original publication and latest substantive review dates.
- FAQs only for unresolved, genuinely common subquestions; answers agree with page body.
- Visible contact path, but no unsupported guarantee that consultation or agency service changes official outcomes.

## Trust and claim review

The repository contains claims including “100% Success Rate,” zero visa rejections, “Nepal’s #1,” “The Best,” “top consultancy,” “5 Star Rating,” “tuition-free,” a DSU amount, and fixed academic thresholds. The code does not show substantiation, sample size, scope, dates or primary citations. These are not labeled false; they are **unsupported in the audited evidence**. Publish supporting methodology and dated evidence or qualify/remove the claims. In particular, distinguish consultancy client outcomes from official visa grant rates and avoid guaranteeing outcomes controlled by universities or government authorities.

The intake banner identifies September 2026 as currently open, which is stale relative to the audit date. Refresh it against official calendars and show the applicable intake year.

## Validation plan

For each future page, verify its direct answer is present in raw HTML, citations resolve and substantiate the adjacent claim, answer and table agree, dates are visible, mobile reading is usable, and no old deadline/claim remains. Recheck against the official source at each published review interval. Live Google/Bing answer presentation and the Italy host’s page set remain unverified due DNS/access blockers.

## Finding register

The register below supplies source, affected URL/domain, evidence, impact, acceptance, effort and verification for each AEO finding. “Both” means the source is shared by the checked-in app; it does not assert that both deployed hosts currently serve that app.

| ID / priority / severity | Domain and URL | Source and observed evidence | Business impact | Recommended fix | Acceptance criteria | Effort | Verification |
|---|---|---|---|---|---|---|---|
| AEO-001 / P1 / High | Both; `/` and `/country/:country` | `src/main.tsx:7-12`, `index.html:9-11`; empty root mounted with client React. | Direct answers depend on JS rendering and may be unavailable to answer systems. | SSR or prerender public routes. | Raw HTML contains answer text, sources and metadata without JS. | M-L, 3-8 days | Compare raw HTML and DOM; JS-disabled browser and route crawl. |
| AEO-002 / P1 / High | Both; public route set | `src/App.tsx:10-13`; only homepage and country pattern found; no guide/FAQ route. | No focused page for common student questions; weaker relevance and lead acquisition. | Add distinct pages for validated intents and link them from hubs. | Each selected intent has a canonical URL, answer-first content and inbound internal links. | L, 1-2 weeks | Crawl route inventory and map queries/leads to destinations. |
| AEO-003 / P1 / High | Both; homepage B2B content | `src/components/B2BPartnershipSection.jsx:174,196-208`; broad tuition/mobility claims and fixed eligibility figures have no conditions, references or date. | Students may make costly decisions from generalized or stale requirements. | Scope by institution/program/region and cite official rules, caveats and verification date. | Each requirement has jurisdiction, applicability, primary source and “as of” date. | M, 2-5 days plus review | Claim-by-claim comparison to official university/region sources. |
| AEO-004 / P1 / High | Both; homepage | `src/components/FeaturesSection.jsx:39-42,69-72`; 100%/zero-rejection/rank/rating claims lack sample, period or source. | Trust and conversion risk; poor factual citation confidence. | Publish auditable scope/methodology or qualify/remove unsupported claims. | Each quantitative claim has dated scope and supporting evidence, or is removed. | M, 2-5 days plus business review | Verify against outcome records and public evidence. |
| AEO-005 / P2 / Medium | Both; future guide pages | No author/reviewer/date/citation pattern found in inspected repository content. | Readers cannot assess expertise, accountability or freshness. | Use real qualified authors/reviewers, credentials, dates and editorial policy. | Every advice page names accountable author/reviewer and original/review dates. | M, 2-4 days | Content audit and credential/reference verification. |
| AEO-006 / P2 / Medium | Both; homepage and future guides | Page composed as long sections; no FAQ/answer blocks found in source. | Important answers are hard to extract and cite precisely. | Structure with question headings, concise answers, tables, exceptions and sources. | Common question page has direct answer, then context/steps/table/source. | M, 2-4 days per template | Editorial checklist and raw HTML review. |
| AEO-007 / P2 / Medium | Both; admissions/scholarship/visa claims | No official citations found near inspected claims. | Guidance is difficult to validate and can lose trust if policies change. | Link directly to current primary sources and distinguish agency explanation from official rule. | All material policy claims cite a relevant current authority; links resolve. | M, 2-5 days | Source audit and link/status check, repeated at review cadence. |
