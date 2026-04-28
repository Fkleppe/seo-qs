# seo-qs — Quaid & Sturm SEO Playbook (Claude Code skill)

A complete, battle-tested SEO content system for Claude Code — built on the David Quaid + Edward Sturm playbook, hardened with Google's 2024-2026 quality requirements (Helpful Content, Spam Policies, Product Reviews System, Information Gain), and packaged as a plug-and-play prompt that works for **any niche**.

## Why this exists

Most SEO content advice is either:
- **Outdated** (still talking about keyword density and meta keywords)
- **Theoretical** (Google's own docs, paraphrased generically)
- **Practitioner-only** (Quaid's tested hacks, but only available across hours of podcasts)

This skill condenses 20+ years of David Quaid's SEO experience + 900+ episodes of Edward Sturm's *The Edward Show* + Google's official 2024-2026 guidance into:

1. A **strategic playbook** for content planning, internal linking, and SERP capture
2. A **universal LLM prompt** that produces expert-grade content for any niche
3. A **mechanical checklist** of 34 sections with grep-able pre-publish gates

It works for crypto exchanges, forex brokers, EV/auto, finance/funds, casinos, mattresses, SaaS, B2B, news, recipes, local services — any vertical.

## What's in the box

| File | Purpose |
|---|---|
| `SKILL.md` | Strategic playbook (2100+ lines, 13k words). Read this first. |
| `EXPERT_CONTENT_PROMPT.md` | Universal LLM prompt with 4 worked example fills (crypto, forex, EV, casino). Copy-paste into Grok/Claude/ChatGPT. |
| `CONTENT_REQUIREMENTS.md` | 34-section editorial checklist with mechanical grep checks. Use as a code review rubric. |

## Quick start

### Use the prompt for new content

1. Open `EXPERT_CONTENT_PROMPT.md`
2. Scroll to **VARIABLES TEMPLATE** and fill in for your site
3. See **EXAMPLE FILLS** for crypto, forex, EV, and casino — pick the closest match and adapt
4. Paste the entire file into Grok / Claude / ChatGPT / Gemini
5. The LLM will:
   - Output a `<analysis>` block (search intent, competitor gaps, PAA mapping)
   - Output a `<page>` block (publication-ready HTML)
   - Run a 17-point `<self_audit>` block
   - Output `<followups>` with TODOs for the human

### Run the audit on existing pages

Use `CONTENT_REQUIREMENTS.md` as a checklist for each page on your site. Sections include:
- §1-3: Keywords, on-page SEO, content quality (E-E-A-T)
- §4-5: Structure, word count floors per page type
- §6-7: Internal linking, outbound trust links
- §8-9: Schema markup, technical SEO
- §10-11: CTAs/conversion, AI Overview optimization
- §12: YMYL extras
- §13: Banned phrases (run grep on draft)
- §14: Pre-publish mechanical checks
- §15: Cluster-level requirements
- §16: Post-publish actions
- §17-18: Information Gain + Google's people-first questions
- §19-20: Product Reviews System + Spam Policies
- §21-22: Author entity + original imagery
- §23-24: Featured snippet capture + Knowledge Graph
- §25-26: International SEO + refresh strategy
- §27-28: AI disclosure + Quality Rater Guidelines markers
- §29-34: Specialized schema, Local SEO, Image SEO advanced, Video SEO, News SEO, Accessibility (WCAG 2.2)

### Apply the strategic playbook

Read `SKILL.md` for:
- **Magic Pill** — slug republishing for stuck pages (Sturm: unranked → #1 in 2 weeks)
- **Compact Keywords** — bottom-of-funnel landing pages
- **PAA Atomization** — one People Also Ask question = one dedicated page
- **70% On-Page Rule** — keyword placement in 5 critical locations
- **YouTube Shorts strategy** — 6/6 ranked page 1 in 8 hours per Sturm's tests

## What makes this different from generic SEO advice

### Hard quality gates (every page)

- Word count floors: PAA 450 / CK 600 / vs 800 / pillar 1500
- ≥ 3 outbound trust links to authoritative non-affiliate sources
- ≥ 6 unique internal links across ≥ 3 site sections
- ≥ 2 first-person observations from named author with specific dates
- ≥ 2 specific dates referenced
- ≥ 1 "Skip this if..." callout (real experts admit limitations)
- ≥ 70% of site's product/entity universe mentioned
- Zero phrases from a curated banlist of AI-tells (`delve`, `robust`, `leverage`, `in conclusion`, etc.)

### Refuses to write without firsthand data

The prompt refuses to write if `EXISTING_FIRSTHAND_DATA` is empty — outputs `[NEEDS FIRSTHAND DATA]` and stops. This prevents skeleton content that fails Google's March 2026 spam classifier.

### Refuses to invent URLs

Only uses sources from `APPROVED_OUTBOUND_SOURCES`. If the LLM needs a source not in the list, it writes `[NEEDS SOURCE]` for the human to fill in. Prevents hallucinated citations.

### Cluster diversity matrix

When generating ≥ 5 similar pages, the playbook enforces ≥ 4 distinct structural templates rotated across the cluster. Prevents the "templated entity-fill" fingerprint that the March 2024 spam update penalizes.

## Coverage

- ✅ Quaid & Sturm playbook (Magic Pill, Compact Keywords, PAA atomization, 70% rule, Corner Stoning)
- ✅ Google Helpful Content (verbatim self-assessment questions)
- ✅ Quality Rater Guidelines (Lowest → Highest PQ markers)
- ✅ Spam Policies (16 categories incl. Mar 2024: site reputation abuse, scaled content abuse, expired domain abuse)
- ✅ E-E-A-T (Experience, Expertise, Authoritativeness, Trust) with author entity schema
- ✅ YMYL (per level: mild / moderate / high)
- ✅ Information Gain (US patent 20240202240)
- ✅ Product Reviews System (Apr 2023, Oct 2023, Mar 2024 updates)
- ✅ AI Content Disclosure
- ✅ Knowledge Graph / Brand Entity signals
- ✅ Schema-types: 11 types with full JSON-LD examples (NewsArticle, Recipe, HowTo, Course, JobPosting, Event, VideoObject, SoftwareApplication, FinancialProduct, LocalBusiness, BreadcrumbList)
- ✅ Local SEO (Google Business Profile, citations Tier 1/2 incl. Norway-specific, Local Pack ranking factors)
- ✅ Image SEO (ImageObject schema, sitemaps, EXIF, filename conventions)
- ✅ Video SEO (VideoObject schema, transcripts, YouTube-as-SEO)
- ✅ News SEO (Google News inclusion, Top Stories carousel)
- ✅ Accessibility (WCAG 2.2 minimums)
- ✅ International SEO beyond hreflang (currency, dates, regulators, payment methods)
- ✅ Refresh strategy per content type
- ✅ AI Overview / LLM citation optimization (Query Fan-Out)
- ✅ YouTube Shorts strategy (Sturm: 6/6 page 1 in 8 hours)
- ✅ Backlink strategy for DA 0-20
- ✅ Universal LLM prompt with 4 industry example fills
- ✅ 34 mechanical pre-publish checks (grep-able)
- ✅ Multi-language banned-phrase lists (English + Norwegian + German starters)
- ✅ 6 structural templates (Story / Data / Decision-tree / Myth-busting / Process / Counter-argument)
- ✅ Outbound trust link bank for 7 industries

## Sources

- David Quaid (Primary Position, "The King of SEO", 20+-year veteran)
- Edward Sturm (The Edward Show, 900+ episodes, Microsoft/P&G consultant)
- Google's [Helpful Content guidance](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- Google's [Quality Rater Guidelines (2024 edition)](https://services.google.com/fh/files/misc/hsw-sqrg.pdf)
- Google's [Spam Policies (Mar 2024 expanded)](https://developers.google.com/search/docs/essentials/spam-policies)
- Google's [Product Reviews System guidance](https://developers.google.com/search/blog/2023/04/reviews-update-april-2023)
- [Information Gain patent (US20240202240)](https://patents.google.com/patent/US20240202240)
- WCAG 2.2 accessibility guidelines
- Compiled and tested April 2026

## License

MIT — use freely, adapt to your sites, share with your team.

## Contributing

Pull requests welcome for:
- Industry-specific outbound link banks (add new niches)
- Translations of banned-phrase lists for new markets
- New structural templates with worked examples
- Updates as Google ships new ranking signals or spam policies

## Author

Built by Fredrik Kleppe ([@Fkleppe](https://github.com/Fkleppe)) for use across a portfolio of multi-locale affiliate and review sites in crypto, forex, EV, and finance niches.
