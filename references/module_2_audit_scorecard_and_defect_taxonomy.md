# Module 2: Audit Scorecard & Defect Severity Taxonomy

*Source: Zubair Trabzada ("I Built An Entire AI Marketing Team With Claude Code In 16 Minutes")*

To prevent subjective, hand-waving client reports, the Agentic Marketing Fleet enforces a strict, mathematical scorecard and severity taxonomy. Every client audit must output clear, evidence-based grades that justify high-ticket retainer engagements.

---

## 2.1 The 0–100 Weighted Scorecard Algorithm

The overall audit score is calculated across the 5 core diagnostic dimensions, weighted by business impact:

$$\text{Overall Score} = (C \times 0.25) + (V \times 0.25) + (T \times 0.20) + (K \times 0.15) + (S \times 0.15)$$

Where:
* $C$ = **Conversion & Funnel Optimization** (25% weight) — evaluated by Agent 2 (`market-conversion`) and cross-audited by Agent 6 (`market-seasonal`) for promotional conversion friction (`MISSING_DISCOUNT_TRANSPARENCY_BLOCK`, `UNCOLLAPSED_CHECKOUT_PROMO_BOX`, and `PROMO_PRICE_PARITY_MISMATCH`).
* $V$ = **Content, Messaging & Value Proposition** (25% weight) — evaluated by Agent 1 (`market-content`).
* $T$ = **Technical SEO & Schema Infrastructure** (20% weight) — evaluated by Agent 4 (`market-technical`) and cross-audited by Agent 6 (`market-seasonal`) for promotional crawl/indexability defects (`AI_SHOPPING_BOT_ROBOTS_BLOCK`, `YEAR_IN_SLUG_PROMO_CANNIBALIZATION`, `MISSING_LATE_MOVER_ACCELERATION`).
* $K$ = **Competitive Differentiation & Positioning** (15% weight) — evaluated by Agent 3 (`market-competitive`) and local merchant catalog parity ([kirby-local-seo](../../kirby-local-seo/SKILL.md)).
* $S$ = **Growth Strategy & Retention Loops** (15% weight) — evaluated by Agent 5 (`market-strategy`) and post-holiday retargeting loops ([kirby-paid-acquisition](../../kirby-paid-acquisition/SKILL.md)).

> [!NOTE]
> **Subagent Synthesis Invariant & Point Decrement Protocol**:
> 1. **Cross-Cutting Telemetry**: Agent 6 (`market-seasonal`) functions as a cross-cutting promotional specialist. Rather than inflating the dimensional denominator, Agent 6 defects directly decrement the corresponding primary dimensional score (baseline 100 points per dimension) using deterministic point penalties:
>    - **CRITICAL Defect**: −15 points
>    - **HIGH Defect**: −8 points
>    - **MEDIUM Defect**: −4 points
>    - **LOW Defect**: −1 point
> 2. **Deduplication Invariant**: Agent 2 (`market-conversion`) owns evergreen page-to-page pricing parity; Agent 6 (`market-seasonal`) owns multi-surface promotional parity (GMC feeds, GBP products, deep-link params). When both subagents detect pricing discrepancies, findings deduplicate on `PROMO_PRICE_PARITY_MISMATCH` before scoring to prevent double deductions against $C$.

### Grading Scale:
* **90–100 (Grade A)**: Category Leader. Highly optimized, frictionless conversion flow, robust schema.
* **80–89 (Grade B)**: Strong Competitor. Minor copy or technical gaps; solid fundamentals.
* **70–79 (Grade C+)**: Average Business. Leaking conversions; missing key structured data; average review engine.
* **60–69 (Grade C-)**: High-Risk Profile. Critical pricing conflicts, zero meta descriptions, high form friction. (Typical prime candidate for $3k–$5k/mo agency retainer).
* **< 60 (Grade D/F)**: Emergency State. Unresponsive, broken mobile UX, broken tracking, algorithmic penalties.

---

## 2.2 The 4-Tier Defect Severity Taxonomy

Findings returned by subagents must be sorted and highlighted using strict severity thresholds:

### Tier 1: CRITICAL Severity (Immediate Revenue Leak)
*Directly prevents sales, confuses buyers during purchase intent, or destroys search indexation.*
* **Examples**:
  - **Pricing Discrepancies**: The service landing page lists a treatment package at $1,400 (Save $400), while the specials/promotions page lists the exact same package at $1,500 (Save $300).
  - **Zero Meta Descriptions**: 100% of pages lack custom meta description tags, leaving Google to auto-generate erratic snippets and destroying SERP click-through rates.
  - **Broken Booking/Checkout**: Phone click-to-call link is dead, or contact form returns submission errors.
  - **Sitewide Noindex**: Production domain inadvertently ships `<meta name="robots" content="noindex">`.

### Tier 2: HIGH Severity (Significant Competitive Disadvantage)
*Suppresses organic visibility or introduces severe friction in the prospect evaluation process.*
* **Examples**:
  - **Synthetic Persona Byline**: Bylines, bios or headshots for people who do not exist or did not write the page (AI headshots, invented credentials). Replace with a named, real, verifiable author or the brand (house guardrail, not a measured Google penalty).
  - **Gated Pricing Barrier**: Hiding all service pricing behind an intrusive 5-field contact form with mandatory comment boxes.
  - **Rotating Hero Carousel**: Multi-slide image slider in the hero viewport, increasing page cognitive load and bounce rates.
  - **Closed Hours Suppression**: Business listed as "Closed" in the evening, causing Google to dynamically filter it out of local map results.
  - **Dead-Weight Indexation Ratio (`>=50%` 90d 0-Click / 0-Impr) & Zero-Impression Programmatic Pages:** When **`>=50%` of indexable URLs record 0 clicks and 0 impressions over 90 days**, Google's IR crawl-cost ratio throttles sitewide crawl and indexation (`kb_get("seo.technical.indexation_and_architecture")`) — purge via **`410 Gone` or delete (NEVER `noindex`)**, or `301` only if inbound backlinks exist. For location/programmatic folders, execute **60d post-index** 3-branch triage per [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7 §7.10. For valuable pages stuck in **`Crawled - currently not indexed`**, attempt a **copy-only practitioner rewrite first (freeze URL, internal links, and schema; wait 14–28d for recovery)** before resorting to a `301` slug reset.
  - **Weak Branded Search vs. Backlink Ratio**: High referring-domain count paired with near-zero 90-day GSC branded search volume (directional, single-source — Tier 3 hypothesis; Navneet Panda reference-query check; [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 1 §1.11.1 — diagnosed separately from bare-brand homonym/SERP-slot losses).
  - **Prohibited Third-Party `AggregateRating` / `Review` JSON-LD**: Injecting `AggregateRating` or `Review` schema on `/trust`, `/facts`, or pages summarizing aggregated third-party platform reviews instead of plain-text HTML with outbound links (`../../kirby-technical-aeo/SKILL.md` Phase 4).

### Tier 3: MEDIUM Severity (Missed Growth Opportunities)
*Depresses conversion velocity or limits geographic reach.*
* **Examples**:
  - **Static Copy-Pasted Reviews**: Using plain text quotes instead of an embedded, verifiable Google Business Profile review widget.
  - **Generic Corporate Copy**: Leading with supplier brands or corporate slogans (*"We pride ourselves on customer satisfaction"*) rather than unique local selling propositions.
  - **Navbar Link Bloat**: 50+ navigation links dividing and diluting internal PageRank equity.
  - **Bare `[Brand Name]` Page-1 SERP Slot Leakage / Homonym Collision**: Unclaimed, stale, or homonym-colliding listings occupying Page-1 organic slots for the exact bare `[Brand Name]` query (distinct from GSC branded demand).
  - **Missing Above-the-Fold Viewport-Match Actuators**: Primary booking/quote CTA, interactive calculator, clickable `tel:`, price floor, or verified review proof pushed below the initial viewport (`../../kirby-text-first-cro/SKILL.md` §1.9).
  - **Missing `/trust` or `/facts` AI Discovery Surface**: Absence of a plain-text `/trust` Self-Corroboration Hub or SSOT `/facts` (`"My Business Facts"`) page accessible to `OAI-SearchBot` and `PerplexityBot` (`../../kirby-aiseo-skill/SKILL.md` Module 2 §2.38, §2.51).
  - **Zero Schema.org Markup**: Complete absence of `LocalBusiness`, `MedicalBusiness`, or `Service` JSON-LD. It limits entity disambiguation; report it as identifier hygiene, not a ranking lever (directional, single-source).
  - **No First-Party Effort Signals**: No original photos, live demos, screenshots or first-party data on money pages (effort proxies are unverified; directional, single-source).

### Tier 4: LOW Severity (Cosmetic & Polish)
*Minor polish items that elevate brand perception.*
* **Examples**:
  - Outdated seasonal CTAs (e.g. promoting "July Specials" in October).
  - Unbranded business email (e.g. using `@yahoo.com` or `@gmail.com` instead of `@company.com`).
  - Missing OpenGraph social preview images.
  - Builder boilerplate and nested wrapper `div`s around the main content (cleanliness, no ranking effect claimed; route to `../../kirby-ai-builder-hygiene/SKILL.md`).
  - TOFU pages with zero clicks and zero conversions: prune or merge candidates only once sessions are read beside conversions (`../../kirby-seo-telemetry/SKILL.md` Module 5 §5.8).

---

## 2.3 Seasonal & Promotional Defect Taxonomy (Ep. 1206 Audit Rules)

*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra).*

When auditing e-commerce, local businesses, or SaaS brands running promotional campaigns or preparing for Q4 events, subagents must classify seasonal defects using dedicated diagnostic codes:

| Defect Code | Severity | Root Cause & Failure Mechanism | Corrective Protocol |
|---|---|---|---|
| `MISSING_DISCOUNT_TRANSPARENCY_BLOCK` | **CRITICAL** | Promotional page uses vague copy (*"Up to 50% Off Select Items"*) lacking explicit strikethrough MSRP and net savings. Drives up to 68% coupon-hunting bounces. | Deploy text-dominant Discount Transparency Block per `../../kirby-text-first-cro/SKILL.md` §1.7. |
| `UNCOLLAPSED_CHECKOUT_PROMO_BOX` | **CRITICAL** | Exposed, un-collapsed coupon code field on final checkout screen triggers 18–25% cart abandonment excursion to coupon aggregators. | Collapse coupon field behind understated text link per `../../kirby-text-first-cro/SKILL.md` §16.1. |
| `PROMO_PRICE_PARITY_MISMATCH` | **CRITICAL** | Promotional rates conflict between landing pages, Google Merchant Center feeds, GBP product cards, and checkout cart totals. | Enforce 1:1 numerical price parity per `../../kirby-text-first-cro/SKILL.md` §16 and `../../kirby-local-seo/SKILL.md` Module 6 §6.14. |
| `AI_SHOPPING_BOT_ROBOTS_BLOCK` | **HIGH** | `robots.txt` blocks commercial AI crawlers (`Google-Extended`, `OAI-SearchBot`, `PerplexityBot`, `GPTBot`) from indexing promotional catalog directories, `/trust`, or `/facts`. | Update robots.txt bot governance permissions per `../../kirby-aiseo-skill/SKILL.md` §1.22. |
| `YEAR_IN_SLUG_PROMO_CANNIBALIZATION` | **HIGH** | New seasonal landing pages deploy year-modified slugs (e.g., `/deals/black-friday-2026/` instead of evergreen `/deals/black-friday/`), cannibalizing evergreen hub authority. | Re-architect into year-less evergreen directories with January archival snapshots per `../../kirby-seo-deployment/SKILL.md` Module 7 §7.18. |
| `MISSING_LATE_MOVER_ACCELERATION` | **MEDIUM** | Time-sensitive promotional pages launched without global header navigation links or homepage Viewport 1 anchors, suffering 20h+ crawl delays. | Deploy 4-step Late-Mover Crawl Acceleration protocol per `../../kirby-seo-timing-benchmarks/SKILL.md` Reference 05 §5.5. |

---

## 2.4 Evidence-Tiered Audit Rubric & Anti-Shotgun Changelog Standard

*Source: The SEO Meta Study (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160) discussed in The Edward Show Ep. 1191 (audio release, Oct 8, 2026) / Ep. 1207 (video interview, Oct 24, 2026).* See [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 15 §15.1 as the canonical reference.

Traditional marketing agencies deliver 40-page audit decks packed with speculative recommendations, implementing 15 changes simultaneously ("shotgun SEO") and attributing seasonal tailwinds to their retainers. In reality, the 2026 SEO Meta Study screened 9,249 technical SEO documents and confirmed that uncontrolled before/after studies claim an inflated median lift of **+106%**, whereas rigorous controlled A/B split tests measure a median lift of only **+16% among successful controlled interventions** (the median across *all* controlled tests lands in the low single digits, with over 50% of real-world split tests yielding neutral or negative results). 602 of 769 candidate tactics analyzed possessed zero controlled test validation.

To establish executive credibility, subagent audit decks must classify all tactical recommendations into explicit **Evidentiary Tiers**:

### 1. The 3-Tier Evidentiary Classification
* **Tier 1: Controlled Split-Test Validated (High Confidence)**:
  - Tactics backed by verified controlled A/B testing (e.g., replacing date tokens with `Updated Daily` [+11% organic sessions lift], or inlinking orphan category pages).
* **Tier 2: Controlled Negative Avoidance (Harm Prevention)**:
  - Tactics empirically proven in controlled split tests to damage search or conversion metrics: displaying static prices in title tags (-15% e-commerce drop / -7% rental drop), or submitting prophylactic disavow files without an active manual action (0% lift / neutral waste).
* **Tier 3: Operational Hypotheses (Requires Isolated Testing)**:
  - Tactics derived from observational or uncontrolled case studies (accounting for 78.3% of industry tactics, including spec-dense structured PDP descriptions [+85% as-reported directional traffic lift]). Must be explicitly disclosed to clients as operational conventions requiring single-variable split-testing before full rollout.

### 2. The Client SEO Changelog Deliverable (`seo_changelog.json`)
Every agency retainer engagement (Module 4) must establish an immutable client change ledger:
* **Protocol**: Enforce single-variable isolation and paired control groups using the production schema defined in [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 15.
* **The 90-Day Evaluation Gate**: Mandate a 90-day evaluation cooldown before declaring an SEO change successful, protecting the client from seasonal false-positives and protecting the agency from premature client churn. For a newly launched EMD or single-page tool page, or any page that has just started getting impressions, the gate is also a freeze: no edits to layout, text, titles, meta, schema or internal links except changes already filed in `seo_changelog.json` and defect fixes (broken pages, factual or legal errors, security), per the `FREEZE` entry in [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 15 §15.2 (directional, single-source; not a Google rule).

---

## 2.5 Nov 2026 Page-Job, Entity, Visual Semantics & Multi-Site Defect Codes

*Source: Video 01 (`qPQ9mnLeoJY`, Kasra Dash), Video 05 (`G7BD0srpnlE`, Kasra Dash), Video 10 (`-KXTD5XEN34`, Kasra Dash), Video 11 (`Af9rvlVPQCQ`, Koray Tuğberk GÜBÜR), Video 12 (`HfRNZZIlZ6w`, Kasra Dash), and Nico | AI Ranking (`K8WPGU5D9Vs`, Nov 2026). Evaluated during Phase 3 synthesis/cross-audit across Agents 1–4 outputs.*

| Defect Code | Severity | Owner Agent / Dimension | Evidentiary Tier | Root Cause & Failure Mechanism | Corrective Protocol |
|---|---|---|---|---|---|
| `PAGE_JOB_INVERSION` | **HIGH** | Agent 2 (`market-conversion` / `$C$`) & Agent 1 (`market-content` / `$V$`) | Tier 3 (directional, single-source — Video 12 `HfRNZZIlZ6w`) | Service pages stuffed with `3,000`-word essays, buried booking CTAs, or missing `What's Included / Excluded` and postcode checker (per `kirby-text-first-cro` §21.1; **urgent-service carve-out:** emergency/urgent local service pages must lead with true `tel:` + sticky mobile call bar + `/how-our-prices-work` link rather than a form, so never flag missing above-fold forms on urgent intent); or blog posts lacking opening answer BLUF, Key Takeaways box, dates, or author + qualified reviewer (§21.2). | Split service-page vs. blog-post wireframes per [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §21 (§21.1 / §21.2; 400–550w ceiling for urgent local service pages) & [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.32E / §2.35. |
| `BOT_BLOCKED_UNVERIFIED_AUDIT` | **HIGH** | Agent 4 (`market-technical` / `$T$`) | Operational guardrail (non-evidentiary — `K8WPGU5D9Vs`) | Crawler hits WAF/host bot challenge (`SiteGround`, Cloudflare JS challenge) and returns partial/challenge HTML; agent must never fabricate technical scores or audit passes from blocked responses. | Log `[Audit Blocked — Bot Challenge]` and request whitelisted crawl or manual HTML export ([`kirby-grounded-seo-auditor`](../../kirby-grounded-seo-auditor/SKILL.md) `references/01_tool_stack_and_grounding.md` §5). |
| `FIRST_2PCT_TOKEN_DILUTION` | **MEDIUM** | Agent 2 (`market-conversion` / `$C$`) | Tier 3 (directional, single-source — Video 11 `Af9rvlVPQCQ`) | Verbose prose/throat-clearing burns the opening `2%` of visible text tokens above free utilities/calculators or answer blocks (`Af9rvlVPQCQ`). | Place core verdict or tool UI in the opening `2%` of visible text tokens per [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.51 & [`kirby-direct-response-copywriting`](../../kirby-direct-response-copywriting/SKILL.md) Module 9. |
| `MULTI_SITE_REVERSE_IMAGE_CLONING` | **HIGH** | Agent 3 (`market-competitive` / `$K$`) | Tier 3 (directional, single-source — Video 10 `-KXTD5XEN34`) | Owned/managed portfolio templates share stock photos, icon sets, or clone-kit layouts (`"10 sites from 1 kit"`, Video 10 `-KXTD5XEN34`), compounding Agent 3 Logo-Swap risk (record `[Pending Connection]` when portfolio templates are unavailable). | Run reverse-image & DOM audits per [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3; replace with unique in-situ media. |
| `OFF_TOPIC_SEMANTIC_DRIFT` | **HIGH** | Agent 1 (`market-content` / `$V$`) | Tier 3 (directional, single-source — Video 05 `G7BD0srpnlE`, Video 10 `-KXTD5XEN34`) | Unrelated TOFU blog bloat or unanchored affiliate tangents dilute core entity vector. | Pass 3-Question Existence Litmus ([`kirby-grounded-seo-auditor`](../../kirby-grounded-seo-auditor/SKILL.md) `references/04_roadmap_and_information_gain.md`) & [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 20 publish gate; prune via [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.12. |
| `MISSING_BRAND_SSOT_BOUNDARIES` | **HIGH** | Agent 1 (`market-content` / `$V$`) | Tier 3 (directional, single-source — Video 01 `qPQ9mnLeoJY`, Video 11 `Af9rvlVPQCQ`) | Ambiguous entity definitions without Wanted/Unwanted Attribute Boundary Lists or Factual Triples. | Define Source Context & `QDP/QDH/QDS` boundaries via [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md). |
| `REGISTRY_CLAIM_MISMATCH` | **HIGH** | Agent 1 (`market-content` / `$V$`) & Agent 3 (`market-competitive` / `$K$`) | Dec 2026 Core Update (`seo.core_updates.dec2026_entity_and_topical_map`) | Site tenure or warranty claims contradict Companies House / official filings (`sole_trader_to_ltd_gap` or `warranty_gt_company_age`), triggering 4-part binary LLM exclusion. | State trading since Y / Ltd since Y, link Companies House, mirror `foundingDate`/`founder`/`sameAs`, and cap or insurance-back warranties. |
| `MISSING_SIX_PAGE_TRUST_ARCH` | **HIGH** | Agent 1 (`market-content` / `$V$`) & Agent 2 (`market-conversion` / `$C$`) | Dec 2026 Local Trust (`seo.local.service_pages_and_trust`) | Local service site lacks `/how-our-prices-work` (linked beside Call CTA), `/what-happens-when-you-call`, real `/team`, outbound-linked `/reviews`, plain-text reg #, or 3P-identical `/contact` hours. | Deploy full 6-Page Trust Architecture + Claims-vs-Proof blocks per [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 11 §11.6. |
| `DEAD_WEIGHT_INDEXATION_THROTTLE` | **HIGH** | Agent 4 (`market-technical` / `$T$`) | Crawl-Cost Architecture (`seo.technical.indexation_and_architecture`) | `>=50%` of indexable URLs have 0 clicks & 0 impressions over 90d, GSC indexation ratio `<=60%`, or `/test-404-check` returns HTTP `200` soft-404. | Purge unlinked dead-weight via `410 Gone`/delete (never `noindex`), fix soft-404s, try 14–28d copy-only rewrite before 301 on `crawled_not_indexed`, and run 60d post-index triage on location folders. |

* **§2.5 Deduplication Note:** When `PAGE_JOB_INVERSION` triggers across both Agent 1 (`$V$`) and Agent 2 (`$C$`), deduct once against primary dimension `$C$` (or `$V$` for blog-only audits). Deduplicate `OFF_TOPIC_SEMANTIC_DRIFT` against §2.2 severity Tier 2 (zero-impression programmatic) and Tier 4 (zero-click TOFU) findings; deduplicate `MISSING_BRAND_SSOT_BOUNDARIES` against missing `/trust`/`/facts` AI discovery surface findings only when the missing SSOT page is the same root cause (otherwise score both) before applying §2.1 point penalties.

