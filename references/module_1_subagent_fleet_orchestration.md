# Module 1: Subagent Fleet Orchestration & Prompt Contracts

*Source: Zubair Trabzada ("I Built An Entire AI Marketing Team With Claude Code In 16 Minutes")*

To prevent context window bloat and reasoning degradation, marketing audits must **never** be executed within a single monolithic agent prompt. Monolithic evaluation leads to shallow superficial observations, hallucinated technical metrics, and skipped pages.

This module establishes the deterministic multi-agent harness protocol: executing discovery, isolating subagent contexts, and enforcing structured JSON return contracts.

---

## 1.1 Discovery & Business Model Classification

Before dispatching the subagent fleet, the parent orchestrator executes discovery steps:
1. **Fetch Target URL**: Ingest raw HTML and headers of the homepage.
2. **Business Classification**: Classify the domain into one of five operational categories:
   - `LOCAL_SERVICE`: Med Spas, Roofers, Plumbers, Dentists, Lawyers. (Focus: GBP, NAP, local trust, localized pricing).
   - `SAAS`: Software-as-a-Service, developer tools. (Focus: Feature matrices, time-to-value, self-serve funnels).
   - `ECOMMERCE`: Physical goods, retail brands. (Focus: Catalog taxonomy, cart abandonment, social proof).
   - `CREATOR_COURSE`: Digital products, newsletters, coaching. (Focus: Personal authority, VSLs, lead magnets).
   - `B2B_ENTERPRISE`: High-ticket consulting, enterprise solutions. (Focus: RFP compliance, procurement disclosures).
3. **Key Page Identification**: Identify vital secondary, trust, and AI-discovery URLs:
   - Pricing & Transparency URL (`/pricing`, `/how-our-prices-work`, `/rates`, `/packages`)
   - Services/Catalog URL (`/services`, `/treatments`, `/products`)
   - **6-Page Trust Architecture + 3-Page Operational Trust Split** (`/how-our-prices-work`, root `/about` [`About [Exact Brand Name]`], `/faq` [audience qualification & objections], `/team`, `/reviews`, `/what-happens-when-you-call`, `/contact`; `kb_get("seo.local.service_pages_and_trust")`, `kb_get("seo.ai_search.about_and_faq_architecture")`)
   - Specials/Promotions URL (`/specials`, `/offers`, `/discounts`)
   - AI Self-Corroboration & SSOT Facts URLs (`/trust` Self-Corroboration Hub and `/facts` or `/brand-facts` SSOT `"My Business Facts"` page; [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.38, §2.51)

---

## 1.2 The 6 Subagent Task Contracts

The orchestrator dispatches 6 specialized subagents concurrently via `invoke_subagent`. Each subagent receives an isolated prompt contract:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        PARENT ORCHESTRATOR                             │
│                  Dispatches 6 Subagents in Parallel                    │
└────────────────────────────────────────────────────────────────────────┘
      │              │              │              │              │
      ▼              ▼              ▼              ▼              ▼
[market-cont.] [market-conv.] [market-comp.] [market-tech.] [market-seas.]
- Value Prop   - Price Parity - Direct Tier  - Schema LD    - Promo Parity
- Clarity      - Friction     - Indirect     - Meta Tags    - Discount Blk
- Anti-Slop    - CTA Visib.   - Aspirational - Crawl/Speed  - AI Bot Access
      │              │              │              │              │
      └──────────────┴──────────────┼──────────────┴──────────────┘
                                    ▼
                            [market-strategy]
                            - Quick Wins (W1)
                            - Medium-Term (M1-3)
                            - Strategic (M3-6)
```

### Agent 1: `market-content` (Content & Messaging Analyst)
* **Objective**: Evaluate brand messaging, above-the-fold value propositions, proof density, trust architecture, and registry claim accuracy.
* **Checks**:
  - Does the hero heading communicate what the business does in under 3 seconds?
  - Does the copy focus on customer outcomes or self-centered platitudes (*"We pride ourselves on excellence"*)?
  - **6-Page Trust Architecture, 6-Block `/about` & Proof-over-Claim (`kb_get("seo.local.service_pages_and_trust")`, `kb_get("seo.ai_search.about_and_faq_architecture")`):** Verify the **3-Page Operational Trust Split** (root `/about` = external trust with `<title>`/`<h1>` = `About [Exact Brand Name]`, 6 verifiable proof blocks in plain HTML incl. outbound-linked awards to avoid empty `[Brand]+awards` fan-out backfire + 2-sentence founder origin; `/faq` = conversation-mined audience qualification & objections in plain HTML brand-named BLUF, never JS-only accordions or *"Write 50 FAQs"* slop; `/facts` / `/brand-facts` = SSOT with zero conflicting numbers). For local services, also verify `/how-our-prices-work`, `/team` (real staff photos/details), `/reviews` (mirroring Google + 3P profiles with outbound source links), `/what-happens-when-you-call`, and `/contact`. Audit **Claims-vs-Proof**: indexable **plain-text registration/license numbers** (never footer logo/PDF only), **3 real example job costs**, 3 clean completed job-site photos, actual last-month arrival time, and **400–550w scannable copy ceiling** on urgent service pages (cut 1,300–3,000w bloat).
  - **Dec 2026 Registry Claim-Mismatch Audit (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`):** Cross-check website tenure and warranty claims against Companies House / official registries — flag **`sole_trader_to_ltd_gap`** (must state trading since Y / Ltd since Y, link Companies House, document founder career on `/about`, mirror `foundingDate`/`founder`/`sameAs`) and **`warranty_gt_company_age`** (guarantee must be capped to verifiable track record OR backed by a named insurance-backed guarantee provider linked on the service page).
* **Return Schema**:
  ```json
  {
    "domain": "content_messaging",
    "score": 0-100,
    "findings": [{"severity": "CRITICAL|HIGH|MEDIUM|LOW", "issue": "...", "fix": "..."}]
  }
  ```

### Agent 2: `market-conversion` (Conversion Rate Optimization Analyst)
* **Objective**: Detect friction in the user journey, checkout abandonment risks, and cross-page pricing conflicts per [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) (§1.5, §1.6, §1.9, §16, §17) and [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) (Module 8).
* **Checks**:
  - **Cross-Page Pricing Parity**: Execute [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §16 (verify service pages match `/specials` and checkout 1:1).
  - **Form & Pricing Transparency**: Audit against [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §17 (transparent pricing tables vs. gated multi-field forms).
  - **Visual & Journey Friction**: Enforce [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §1.5 (hero carousel ban) and §1.6 (4-step linear process bar).
  - **Above-the-Fold Viewport-Match & Urgent-Service CTA Carve-Out**: Verify that primary conversion and trust actuators match the 13-month NavBoost SERP centerpiece without scrolling ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §1.9). For **urgent/emergency local service pages**, mandate a **true clickable `tel:` CTA + sticky mobile call bar + direct `/how-our-prices-work` link beside the Call CTA** — explicitly **carve out urgent service pages from form-on-service-page requirements** (never force form-first on urgent intent; planned services pair `tel:` + booking/quote).
  - **Clarity Behavioral Friction Evidence (Optional)**: When Microsoft Clarity telemetry is available, inspect segmented organic `Rage clicks`, `75%` scroll/attention fold placement, and funnel `"didn't reach step"` recordings per [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 17 (consent & PII masking enforced).
  - **CTA Clarity**: Verify benefit-driven primary CTAs (*"Book Free Consultation"*) vs. passive labels (*"Submit"*).

### Agent 3: `market-competitive` (Competitive Intelligence Analyst)
* **Objective**: Deconstruct the competitive landscape across 3 explicit tiers:
  - **Tier 1 (Direct Competitors)**: Operating in the same geographic radius or market segment with identical offerings.
  - **Tier 2 (Indirect Competitors)**: Alternative solutions satisfying the same core customer desire (e.g. at-home skincare kits vs. med spa clinic).
  - **Tier 3 (Aspirational Competitors)**: National or category-defining leaders setting the user experience benchmark.
* **Matrix Output**: Comparison of pricing visibility, trailing 90-day review velocity & recency (vs. top-3 Map Pack competitors; [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 3), tech stack, and unique selling propositions (USPs).
* **Core-Update Outlier Forensics (during an active rollout only):** Do not recommend structural changes to the client site mid-rollout. Run the Ahrefs outlier workflow and its tracker-desync/single-variable caveats in [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 16 §16.3–16.4 and report as Tier 3 hypotheses.
* **Footprint Check (Logo-Swap Litmus):** Flag a client or competitor site that is a theme-kit clone of other sites (`../../kirby-seo-deployment/SKILL.md` Module 7 §7.3).
* **Bare `[Brand Name]` Page-1 SERP Slot Ownership & Homonym Disambiguation Audit:** Check how many of the 10 Page-1 organic slots for the bare `[Brand Name]` query (no category/city modifier) the business controls (root domain, GBP, official socials, verified directories). Keep diagnostics separate: lost Page-1 slots signal **homonym collisions** or **stale/unclaimed directory profiles**, whereas real branded demand is measured solely via GSC branded query volume (Agent 4).
* **Dec 2026 AI Entity Scorecard, Stochastic Trust Fan-Out & SERP Filters (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`):**
  - **Monthly Green/Red Scorecard:** Run clean ChatGPT + Gemini prompt *"What is [Brand] vs [Comp A] and [Comp B] known for?"* and output a monthly Green (win/reinforce) vs. Red (eliminate/neutralize) attribute scorecard.
  - **`3–5×` Stochastic Trust Fan-Out:** Execute `3–5×` clean prompts (*"Is [Brand] legit?"*, *"Is [Brand] trustworthy?"*, *"[Brand] reviews complaints"*), inspect cited fan-out sources (Companies House, Trustpilot, scam checkers), and flag dissolved entities, conflicting dates, or address mismatches for reconciliation.
  - **`>=3×` Operational-Failure Review Disqualifier:** Distinguish harmless positioning critiques (e.g., *"expensive"*) from recurring operational failures — **`>=3×` reviews citing the same operational failure** (no-shows, hidden fees, damaged property) act as a universal LLM disqualifier requiring operational fix + transparency-page neutralization.
  - **Institutional Lockout Filter:** Check Page-1 SERP composition before recommending informational content — if Page 1 is held by DR80+ national bodies, `.gov`, NHS, or Reddit, **discard the info post** and pivot to a town + service + differentiator commercial booking page.

### Agent 4: `market-technical` (Technical SEO & Schema Analyst)
* **Objective**: Inspect HTML markup, meta tags, structured data, and search engine discoverability.
* **Checks**:
  - **Meta Description Coverage**: Audit whether all core pages feature unique, click-compelling meta descriptions, or if Google is auto-generating search snippets.
  - **Title Tag Architecture**: Verify that `<title>` tags lead with the primary commercial service entity and city (`[Service] in [City] | [Brand]`).
  - **JSON-LD Schema & Review Schema Ban**: Verify syntax and presence of specific Schema entities (`MedicalBusiness`, `LocalBusiness`, `LegalService`, `OfferCatalog`, `hasMap` CID), and flag any `AggregateRating` or `Review` JSON-LD on `/trust`, `/facts`, or pages summarizing aggregated third-party reviews as a defect (strict ban — plain-text HTML + outbound links only per [`kirby-technical-aeo`](../../kirby-technical-aeo/SKILL.md) Phase 4 and [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.38).
  - **Branded Search vs. Backlink Ratio (Navneet Panda Reference Queries)**: Compare 90-day GSC branded impressions/clicks against referring-domain count (or mark `[Pending Connection]`); flag high referring domains paired with near-zero GSC branded search volume as a core-update vulnerability (directional, single-source — Tier 3 hypothesis; [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 1 §1.11.1), distinct from Agent 3's bare-brand homonym/SERP-slot check.
  - **AI Trust, `/about`, `/faq` & SSOT Discovery Surfaces**: Verify root `/about` (never nested `/company/about/`, `<title>`/`<h1>` = `About [Exact Brand Name]`), `/faq` (plain crawlable HTML; note Google retired `FAQPage` rich results **May 7, 2026** / GSC **June 2026** / API **Aug 2026** so treat `FAQPage` JSON-LD as optional clarity only), `/trust` (Self-Corroboration Hub), and `/facts` / `/brand-facts` (SSOT `"My Business Facts"`) resolve `200 OK` without `noindex` or AI-crawler blocks ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.38, §2.51).
  - **Crawl, TTFB, Indexation Ratio & Architecture Gates (`kb_get("seo.technical.indexation_and_architecture")`):**
    - **TTFB Latency:** Strictly `<600ms` (target `<90ms`).
    - **GSC Indexation Ratio:** Measure `indexed / valid_discovered` (`>=90%` healthy; `<=60%` signals sitewide devaluation or crawl block).
    - **Soft-404 Probe:** Request `/test-404-check` — must return HTTP `404` (flag HTTP `200` soft-404 immediately).
    - **Headless DOM `<head>` Closure Check:** Verify JS-rendered screenshots and confirm `<head>` closes cleanly before CSS/body markup (no malformed head-breaking tags).
    - **`subfolder_isolation`:** Confirm programmatic, location, or calculator templates are housed in a clean subfolder (never polluting root URLs alongside core money pages).
    - **`/contact` 3P-Identical Hours & Real Local Phone:** Verify `/contact` operating hours match GBP and all third-party directories identically (never `24/7` if directories list closed Sundays) and display the real local phone (Phone Lock, no tracking line replacing NAP).

### Agent 5: `market-strategy` (Growth Strategist)
* **Objective**: Synthesize cross-cutting opportunities into a phased 30-60-90 day execution roadmap.
* **Structure**:
  - *Week 1 (Quick Wins)*: Low-effort, high-impact fixes (resolve pricing conflicts, inject meta descriptions, embed live Google reviews).
  - *Months 1–3 (Medium-Term)*: Dedicated service entity pages, pricing transparency tables, Astro static rebuild, `/trust` & SSOT `/facts` deployment.
  - *Mid-rollout (active core-update freeze):* Check **`status.search.google.com`** live — while any Google core/spam update is rolling out (plus a 7-day post-completion settle window), roadmap items stay queued per [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 16 §16.2; run the pre-publication semantic drift gate in [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 20 (via [`kirby-grounded-seo-auditor`](../../kirby-grounded-seo-auditor/SKILL.md) Module 04 §2) before any content batch.
  - *Day-30 Attribution & Prompt Rerun (`kb_get("seo.local.service_pages_and_trust")`)*: Assign page-level call tracking or CRM landing-page attribution on Day 1 and **rerun both positive and negative buyer AI prompts at Day 30** (alongside the Monthly Green/Red Scorecard) to verify claim-neutralization and commercial lead lift.
  - *Months 3–6 (Strategic & AI Visibility Lag Calibration)*: Competitor link gap outreach, PR syndication, automated trailing 90-day review velocity pipelines, **`3–5×` multi-run + multi-turn fan-out probing** tracking **Synthesis Recommendation Share** + conversions across engine lag windows — **Google AI Overviews / Gemini (`2–4 weeks`)** vs. **ChatGPT Search / Thinking (`60–120 days`)** ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.16.1B, §2.28B; [`kirby-seo-timing-benchmarks`](../../kirby-seo-timing-benchmarks/SKILL.md) Reference 04 §4.8) — benchmarking **ChatGPT unprompted incumbent-brand bias** ([`kirby-decision-engine-optimization`](../../kirby-decision-engine-optimization/SKILL.md) Module 1), running reverse-image stock checks alongside Agent 3's Logo-Swap Litmus (Video 10 `-KXTD5XEN34`), and routing Entity Identity Boundaries & `QDP/QDH/QDS` topical maps to [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md).

### Agent 6: `market-seasonal` (Seasonal & Promotion Readiness Auditor)
*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra).*
* **Objective**: Audit promotional landing pages, seasonal campaign readiness, price parity, and AI shopping engine accessibility during peak promotional cycles.
* **Checks**:
  - **Discount Transparency Block**: Verify that promotional landing pages feature an unambiguous, high-contrast Discount Transparency Block with dual strikethrough pricing, explicit net dollar and percentage savings, and auto-apply deep-link query parameters (`?promo=BF2026`) matching [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §1.7.
  - **Checkout Promo Box Clutter**: Verify that coupon input fields on checkout carts are collapsed by default behind an understated text link to prevent coupon excursion bounces ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §16.1).
  - **Multi-Surface Pricing Parity**: Verify that advertised discount rates match Google Merchant Center feeds, GBP Product cards ([`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 6 §6.14), and final checkout cart totals with 1:1 numerical precision.
  - **AI Shopping & Search-Grounding Bot Access**: Audit `robots.txt` and edge WAF rules to verify that AI search and commercial shopping bots (`Google-Extended`, `OAI-SearchBot`, `PerplexityBot`, `GPTBot`) are permitted to crawl promotional catalogs, `/trust`, and `/facts` ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) §1.22).
  - **Late-Mover Crawl Acceleration**: Verify that temporary promotional links are injected into the global navigation header and homepage Viewport 1 above the fold ([`kirby-seo-timing-benchmarks`](../../kirby-seo-timing-benchmarks/SKILL.md) Reference 05 §5.5), and that URLs reside in evergreen directories without calendar years in live slugs ([`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.18).
