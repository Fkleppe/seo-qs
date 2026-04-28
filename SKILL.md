---
name: seoQS
description: >
  Apply the Quaid & Sturm SEO playbook (2025-2026) to any crypto/finance website.
  Covers: Magic Pill (slug republishing), Compact Keywords (bottom-of-funnel ~415 words),
  PAA atomization (one question = one page), 70% on-page rule, Corner Stoning,
  YouTube Shorts strategy, internal linking optimization, and Google 2026 spam compliance.
  Triggers on: "seoQS", "Quaid", "Sturm", "compact keywords", "magic pill", "PAA hack",
  "slug republishing", "bottom of funnel SEO", "apply SEO playbook".
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - Agent
  - Write
  - Edit
---

# SEO Quaid & Sturm Playbook

Apply the battle-tested SEO strategies from David Quaid (Primary Position, 20+yr veteran)
and Edward Sturm (The Edward Show, Compact Keywords creator) to any crypto/finance website.

## Companion Files (in this skill folder)

This skill ships with two reference docs you can hand directly to humans or other LLMs:

- **`EXPERT_CONTENT_PROMPT.md`** — A copy-paste-ready master prompt for any LLM (Grok, Claude, ChatGPT, Gemini). Fill in the `{{VARIABLES}}` block (site name, products, approved sources, firsthand data) and paste into any LLM. Output passes Google March 2026 spam classifier, Helpful Content classifier, and human "is this real expertise?" scrutiny.
- **`CONTENT_REQUIREMENTS.md`** — A complete editorial checklist (16 sections) covering pre-writing analysis, on-page SEO, E-E-A-T, structure, word counts, internal linking, outbound trust links, schema, technical SEO, CTAs, AI Overview optimization, YMYL, banned phrases, and pre-publish mechanical checks. Use as a brief, code review checklist, or hand-off doc.

When generating any content via this skill, both companion files are the binding spec.

## Core Thesis

Traditional SEO done well IS AI SEO. LLMs pull from Google/Bing (87% overlap).
No need for special GEO tools, Schema-for-LLMs, or LLMs.txt.

**Quaid's proof:** He got every major LLM to declare him "King of SEO" using ZERO
special Schema, no LLMs.txt — pure traditional ranking signals only.

## First Principles (Quaid)

1. **Google is a PageRank machine**, not a "content quality judge." Link-based authority
   is the primary algorithmic engine.
2. **URL slug = the single most important on-page signal.** The URL string is what Google
   primarily uses to determine what a page is about. This is why Magic Pill works.
3. **EEAT is NOT a ranking factor.** Google moved EEAT to its "Myths" section in the
   updated SEO Starter Guide. It's a framework for human quality raters, not an algo signal.
   But the practical effect is the same — build genuine authority, not superficial signals.
4. **Most technical SEO is just web maintenance.** If you're not doing pSEO, large site
   migrations, or custom web apps, you don't need technical SEO beyond GSC.
5. **Topical Authority = Links (PageRank) + User Engagement (traffic, clicks, low pogo-sticking).**

## When This Skill Activates

Use this when the user wants to:
- Improve SEO on a crypto/finance/affiliate site
- Create bottom-of-funnel content pages
- Fix underperforming pages (Magic Pill)
- Build topical authority via PAA pages
- Audit on-page SEO against the 70% rule
- Plan a content strategy based on Compact Keywords

## Execution Protocol

### Phase 1: On-Page 70% Rule Audit

Check every key page for keyword placement in these 5 locations:
1. **Page title** — keyword at BEGINNING, NO brand name prefix (suffix OK but Quaid says remove entirely)
2. **Meta description** — keyword at beginning
3. **URL slug** — contains keyword
4. **H1 tag** — matches title keyword
5. **First sentence of body** — contains keyword, answers search intent immediately

Additional checks:
- Answer search intent ABOVE THE FOLD (before scroll)
- TL;DR summary at page top (+33% conversion in Sturm's tests)
- H1 should be visually prominent (not hidden or small)

### Phase 2: Compact Keywords (Bottom-of-Funnel Pages)

Create purchase-intent landing pages:
- ~415 words per page (Sturm's tested average)
- Pattern: `[solution] for [niche audience]`, `[product] with [specific feature]`
- Each page MUST have genuinely unique data and analysis (Google March 2026 spam update)
- NOT template fill-in with different entity names
- Include: data table, CTA, affiliate disclosure, links to tools
- Target keywords competitors rank for that are solutions, not questions

**Finding Compact Keywords:**
- Check competitor rankings for bottom-funnel terms
- Look for patterns: "best X for Y", "cheapest X", "X vs Y", "X without Z"
- Search volume tools underestimate these — one page ranks for many variants

### Phase 3: PAA Atomization

People Also Ask hack (Quaid's 5-minute method):
1. Search target keyword in Google
2. Capture all PAA questions
3. Create ONE DEDICATED PAGE per question (NOT accordions, NOT one FAQ page)
4. ~300-400 words answering the question directly in first sentence
5. Link to relevant tools/products
6. Maximizes long-tail retrieval + LLM Query Fan-Out surface area

**Critical:** Accordion FAQ schema is "dead" per Quaid — Google doesn't index hidden content
effectively. Separate pages maximize crawlable surface area.

### Phase 4: Internal Linking (PageRank Flow)

Quaid: "How authority flows through a site is more important than total backlinks."

- All important pages max 3 clicks from homepage
- Hub pages link to Compact Keyword pages prominently
- Every guide/article links to 2-3 relevant tool pages
- Product/exchange pages link to their deal pages
- Guide pages show 3-4 related guides (not dead ends)
- Strong pages (homepage, hubs) link to pages you want to lift

### Phase 5: Magic Pill (Slug Republishing)

For pages stuck on page 2-3 for 6+ months:
1. Identify via GSC — pages with impressions but poor CTR at position 8-20
2. Create new URL with adjusted slug (more keyword-rich)
3. Move content to new URL
4. 301 redirect old → new
5. Noindex old page
6. Submit both URLs in GSC + Bing
7. Google re-evaluates with current domain authority

~20% of Quaid's agency work. Sturm went from unranked to #1 in 2 weeks.

**WHY it works:** A page stuck on page 2-3 for 6+ months carries a negative "quality score"
history BAKED INTO that specific URL. The new URL starts fresh, evaluated with your
site's CURRENT authority — not the authority you had when the page was first published.

### Phase 6: Corner Stoning (Growing Authority)

For newer/smaller sites:
1. Use GSC to find keywords at position 9-15 (your "corners")
2. Improve pages ranking for those terms
3. Use internal links from strong pages (branded queries) to new target pages
4. Stretch authority outward from corners

## Content Quality Bar (NON-NEGOTIABLE — Hard Gates)

When generating ANY page content (PAA, Compact Keyword, vs, guide, review),
every page MUST pass ALL of these gates before being committed. Skeleton or
template-feeling content fails the March 2026 spam update and damages the
domain. **If a gate cannot be hit, do not publish — flag it to the user.**

### Hard quality gates (every page)

1. **Word count floors:**
   - PAA pages: minimum **450 words** (not 300, not 350 — 450)
   - Compact Keyword pages: minimum **600 words** (Sturm's 415 is the floor for thin-niche; assume competitive niches need more)
   - vs / comparison pages: minimum **800 words**
   - Pillar / hub guides: minimum **1500 words**
   - If a draft is below the floor, EXPAND — do not publish short.

2. **Product / entity coverage:**
   - List every product, exchange, broker, or entity the site reviews.
   - Each generated page MUST mention or contextualize at least **70% of the relevant set**, even briefly.
   - Never leave a sub-segment uncovered (e.g., on a Tesla mattress site, never write a page that mentions only Model Y mattresses if Model 3 / X / Cybertruck variants exist on the site).
   - Include a "what to skip" or "not recommended for X" callout — it shows expertise.

3. **Outbound trust links:**
   - Minimum **3 outbound links** per page to **non-affiliate authoritative sources**.
   - Required source types: official manufacturer/protocol docs, government/regulator pages, established news (Bloomberg, Reuters, Electrek, CoinDesk, etc.), reputable forums (Reddit subreddits, Stack Exchange, Tesla Motors Club, Bitcointalk), or named expert YouTube/blog reviewers.
   - Outbound links use `rel="noopener"` (no nofollow on trust links — that defeats the purpose).
   - **No outbound links = automatic fail.** Do not publish.

4. **Internal link diversity:**
   - Minimum **6 unique internal links** per page.
   - Must reach **at least 3 different sections** of the site (not all to /reviews/, not all to /guides/).
   - Avoid linking the same target page from every CK / PAA — vary the anchor and target across the cluster.

5. **First-person / firsthand voice:**
   - At least **2 explicit first-person observations** per page: "I tested X for Y nights", "After my third trip", "What surprised me", "In our March 2026 testing".
   - Use the named author from the site's About page consistently.
   - Generic "most owners report" without a citation = fail. Either name a source or replace with first-person.

6. **Specific, datable claims:**
   - Replace every "approximately", "around", "roughly" with either a specific number + source OR an honest range with stated test conditions.
   - Reference at least **2 specific dates** per page (testing date, product release date, regulatory date, etc.).
   - Prices, specs, and stats MUST include a "as of [Month Year]" qualifier.

7. **Structural variation across a cluster:**
   - When generating a batch of similar pages (e.g., 10 PAA, 8 CK), use **at least 4 distinct templates** rotating across the set:
     - Story-led (open with a specific scenario or trip)
     - Data-led (open with a hard-number table)
     - Decision-tree (open with "if you X, choose Y")
     - Myth-busting (open with "people think X, actually Y")
     - Process-led (step-by-step)
   - Identical H2 sequence across multiple pages is the spam-update fingerprint Google catches. Vary section headers and order.

8. **Edge-case acknowledgment:**
   - Every page MUST include at least one **"this might not work for you if..."** or **"skip this product if..."** callout. Real experts admit limitations; AI templates don't.

9. **Concrete artefacts where possible:**
   - Where the site supports it: include a real screenshot, real test photo, real chart, or specific telemetry data.
   - If artefacts cannot be added in this run, mark a TODO for the user — do NOT silently skip them.

10. **Author + dateModified must be live and accurate.**

### Pre-publish checklist (run mentally before writing any page to disk)

- [ ] Word count meets the floor for this page type
- [ ] At least 70% of the site's product/entity set is mentioned
- [ ] 3+ outbound links to authoritative non-affiliate sources
- [ ] 6+ unique internal links across 3+ site sections
- [ ] 2+ first-person observations from the named author
- [ ] 2+ specific dates referenced
- [ ] Prices/stats stamped "as of [Month Year]"
- [ ] Structure is visibly different from sibling pages in the same cluster
- [ ] At least one "skip this if..." or "doesn't work for X" callout
- [ ] Schema (QAPage / Article / Product / Review) matches the content type

If any item is unchecked, the page is not ready. Either fix it or flag it.

### Why this bar exists

The Sturm/Quaid playbook works because of trust architecture, not because of word
count alone. **ainvest.com's pure-AI content 22x'd traffic** to 6.2M monthly visitors
specifically because it was wrapped in real products, named legal pages, named
people, and outbound credibility. Skeleton AI pages fail the March 2026 spam update
**and** the Helpful Content classifier — both penalize template fingerprints, missing
firsthand signals, and pages that exist only for keyword matching.

A page that fails this bar isn't just "not great" — it actively damages the domain
by training Google's quality classifier that this site produces low-effort content.
Better to publish 5 excellent pages than 20 mediocre ones.

### Disclose AI assistance transparently

Where the site has an "Editorial process" or "How we test" page, mention that AI
assists drafting and humans verify and edit. This is what high-trust outlets
(Bloomberg, NYT, Wirecutter) now do publicly.

## Compact Keywords Hub Pattern (Sturm)

Create a **"Uses" or "Services" hub page** as the central node:
- Hub page lists all Compact Keyword landing pages
- Each CK page links back to the hub
- Hub page gets the most internal linking juice
- Pattern: /guide (hub) → /guide/best-X-for-Y (CK page) → /tools/calculator (conversion)

## Multi-Domain & EMD Strategy

- **Exact Match Domains (EMD) still work** — consider satellite domains for high-value keywords
- Multi-domain strategies give clear advantage for LLM visibility
- Each domain can target a different cluster of keywords
- LLMs cite from multiple sources in a single response — owning 2-3 domains increases citation probability

## Crypto YMYL Trust Architecture

For finance/crypto sites under Google's strictest YMYL scrutiny:
- Doxxed team credentials displayed prominently
- Audited smart contracts referenced in content (link to audit reports)
- Regulatory compliance documentation visible
- Risk disclosures on every relevant page
- Regular content freshness updates (minimum annually for all high-traffic pages)
- 96% of tokens launched since 2021 have failed — genuine authority from CoinDesk/Bloomberg/
  Investopedia matters more than superficial EEAT signals

## What NOT to Do

- Schema markup for LLM optimization (LLMs read raw text, not schema)
- Brand name in page title PREFIX (suffix less harmful but still pollutes)
- Long top-of-funnel "What is X" articles (-45% CTR from AI Overviews)
- All FAQs on one page with accordions
- Buying backlinks without editorial context
- Hours on Core Web Vitals micro-optimizations
- Template-generated pages with only entity names changed (March 2026 spam penalty)

## Google 2026 Compliance Checklist

Per March 2026 Spam Update + Helpful Content:
- [ ] Each page has genuinely unique data (not template fill-in)
- [ ] Original analysis with page-specific conclusions
- [ ] Named author with verifiable credentials (critical for YMYL/finance)
- [ ] Prominent affiliate disclosure
- [ ] Evidence of methodology (how you compared/tested)
- [ ] dateModified reflects actual last update
- [ ] Content provides value beyond what the product site itself shows
- [ ] Human editorial oversight (not raw AI output)

## Free Tools (Quaid & Sturm Recommended)

- **Google Search Console** — regex for branded vs non-branded, find pos 9-15 keywords
- **Bing Webmaster Tools** — free keyword research + AI Performance Dashboard (Feb 2026)
- **Microsoft Clarity** — free heatmaps, scroll maps, session recordings, pogo-sticking data
- **Moz On-Page Grader** — target score **92+** on key pages
- **IndexNow** — instant indexing via Bing (Vercel supports natively)

## LLM Citation Mechanics (Query Fan-Out)

LLMs don't crawl independently — they use Google/Bing for retrieval (Query Fan-Out):
1. User asks a question
2. LLM breaks it into dozens of simplified micro-queries
3. Micro-queries go to Google/Bing
4. Results are synthesized into an answer

**Implications:**
- Content addressing BREADTH of micro-intents gets cited **3-5 times per LLM conversation**
- LLMs choose what to cite based on: **fact density, page title, and URL slug**
- "Minimum Viable Page" can rank — even a page with title and 2 lines can be cited
- Bing AI Performance Dashboard insight (Quaid): "GEO experts don't want you to use this
  because you'll discover you're already being cited, how much, and how few pages are
  doing the work"
- 44% of AI Overview citations from 2025 alone — recency matters enormously

## Case Studies to Reference

- **Quaid**: Built domain to 20,000 clicks in 3 months with just 20 backlinks
- **Sturm**: 222,000 clicks in 1 year with $0 spent using Compact Keywords
- **Sturm client**: $3M extra revenue from Compact Keywords approach
- **ainvest.com**: Pure AI content, 22x'd traffic to 6.2M — succeeded because of trust architecture
- **Reddit**: 21% of AI Overview sources, 46.7% of Perplexity citations (but temporary per Barry Schwartz)

## 30-Day Rollout Template

**Week 1**: Magic Pill on 5-8 underperforming pages + set up Bing Webmaster Tools + Microsoft Clarity
**Week 2**: Create 10 new Compact Keyword / PAA pages targeting bottom-funnel keywords
**Week 3**: Record and publish 5-7 YouTube Shorts targeting same keywords as new pages
**Week 4**: Update existing comparison tables, add outbound links to authoritative sources, refresh dateModified

## Measurement (The Hard Part in 2026)

Per Barry Schwartz/Quaid/Sturm: measurement and attribution is the hardest part of
SEO in 2026, not the ranking itself. Multi-touch attribution across organic, AI citations,
and direct traffic makes ROI calculation complex.

**Track:**
- GSC impressions + clicks (branded vs non-branded via regex)
- Bing AI Performance Dashboard (actual AI citation data with search volumes)
- Microsoft Clarity (pogo-sticking = users bouncing back to SERP = bad signal)
- Affiliate click-through rates per page

## Key Stats to Reference

- AI Overviews cut organic CTR by 61% on affected queries
- 85% of AI citations from content published in last 2 years
- 97% citation decay possible over 2 months — freshness is survival
- Interactive tools: only -3% CTR decline vs -45% for definitions
- Reddit = 21% of Google AI Overview sources, 46.7% of Perplexity citations
- YouTube = strongest correlation with ChatGPT visibility (Ahrefs 2026)
- Bottom-of-funnel pages need only ~415 words to rank
- Sturm generated 222,000 clicks in 1 year with $0 spent using Compact Keywords

## YouTube Shorts Strategy (Sturm)

- Ranked #1 for target keyword 8 hours after publishing
- 6 of 6 SEO-targeted Shorts landed on page 1 of Google
- Keyword FIRST in title
- Keyword in first sentence of description; rest = edited transcription
- 3 relevant hashtags
- Keep short (under 60 seconds)
- Create for EVERY target keyword (both page + video)
- Distribute across YouTube, TikTok, Instagram, Facebook, LinkedIn

**Video repurposing workflow:** Video → transcription → new guide page on website = double traffic.
Each video generates a matching written page for Google, and the video ranks on YouTube.

**Video conversion funnel:** Short video → CTA with simple domain/URL → lead form →
automated followup → sale. YouTube is the nest største søkemotoren.

## Backlink Strategy (Minimal Effort)

For sites with DA 0-20 (sufficient for bottom-funnel keywords):
1. ChatGPT Agent Mode → find niche directories, submit site
2. Featured.com / HARO / Source of Sources → journalist quotes (~75% acceptance)
3. Product Hunt + BetaList → easy launch backlinks
4. Podcast appearances → hosts link to you
5. Testimonials for products you use → they link back
6. Create a subreddit for your brand (Reddit = top AI Overview source)
7. Press releases (influence AI Overviews and ChatGPT citations)

## Worked Examples: Bad vs Expert Content

The same patterns apply across niches — these examples rotate through crypto, forex, EV, and SaaS to show the structure transcends industry.

### Example 1 — Opening paragraph (crypto exchange review)

**❌ AI-skeleton (FAIL):**
> "When trading crypto on a centralized exchange, fees can quickly add up. Most users report that smaller exchanges often have higher fees than larger ones, but this isn't always the case. It's important to compare maker and taker rates carefully before choosing a platform."

Why it fails: Generic claims ("most users"), no source, no first-person voice, no date, no specific exchange or number, sounds like every other listicle.

**✅ Expert (PASS):**
> "I opened accounts on 7 spot-trading venues in February 2026 and ran $500 round-trip BTC/USDT trades on each. The realized fees diverged from advertised rates on three of them by 0.01–0.04% — because of widened spreads at the time of trade. MEXC's headline 0.05% taker actually came in at 0.07% all-in, while Bybit's 0.10% taker held to 0.10% with the tightest spread of the group. The [r/CryptoCurrency wiki](https://reddit.com/r/CryptoCurrency/wiki/exchanges) lists similar patterns across larger samples in 2024–2025."

Why it passes: Specific dates, specific measurements, named exchanges, named external source, first-person ("I opened", "I ran"), real numbers including the surprise (advertised ≠ realized), lived narrative.

### Example 2 — Data table (forex broker comparison)

**❌ AI-skeleton:**

| Broker | Spread | Min deposit |
|---|---|---|
| eToro | 1.0 pip | $50 |
| XTB | 0.8 pip | $0 |
| Skilling | 0.4 pip | $0 |

Why it fails: No methodology, no test conditions, no date, no judgment column ("best for"), feels copy-pasted from broker pages.

**✅ Expert:**

| Broker | EUR/USD spread (Mar 2026) | Min deposit | My test result | Best for |
|---|---|---|---|---|
| [eToro](/brokers/etoro) | 1.0 pip avg | $50 | Withdrawal: 4 business days | Beginners, copy trading |
| [XTB](/brokers/xtb) | 0.8 pip avg | NOK 0 | Withdrawal: 1 business day | Active intermediate traders |
| [Skilling](/brokers/skilling) | 0.4 pip avg | NOK 0 | Withdrawal: 2 business days | Cost-sensitive scalpers |

*Spreads measured at 14:00 CET across 5 weekdays in mid-March 2026. Withdrawal tests run from a Norwegian bank account. [Methodology here](/how-we-test).*

Why it passes: Stamped date, exact test conditions (time of day, location, sample size), named tester implied by methodology link, judgment column, internal links per row.

### Example 3 — Citation (any niche, here EV / battery)

**❌ AI-skeleton:**
> "Most owners report 1-3% battery drain per hour while sleeping in a Tesla."

**✅ Expert:**
> "My logged drain across 12 winter nights (avg overnight low -3°C) was **2.1% per hour** — totalling 17% over 8 hours. Bjørn Nyland's [2024 Camp Mode stress test](https://www.youtube.com/c/BjornNyland) found 2.4%/hour at -7°C, and a [Tesla Motors Club thread](https://teslamotorsclub.com) from Feb 2026 has 18 owners reporting 1.5–3.0%/hour, weighted around 2.0%. My number sits in the middle of that distribution and matches the cold-weather subset specifically."

Why it passes: My number, named external sources (YouTube + forum), specific dates on cited material, range with weighted average, contextualizes own data within external evidence.

### Example 4 — Opening paragraph (gambling / casino review)

**❌ AI-skeleton:**
> "Choosing the right crypto casino can feel overwhelming. There are many options, and each comes with its own bonuses, wagering requirements, and game selection. Players should always read the terms and conditions carefully."

Why it fails: Empty meta-talk, no specific casino, no first-person, no date, generic safety boilerplate that adds nothing.

**✅ Expert:**
> "I deposited and played at four crypto casinos in March 2026: BitStarz, Stake, LuckyWins, and Shuffle. The marketed wagering requirements diverged from the actual ones in two cases — Shuffle's '30x' applied to *bonus + deposit* (effectively 60x), while BitStarz's 35x was on bonus only (as advertised). The [Malta Gaming Authority's player advisory page](https://www.mga.org.mt) flags this exact discrepancy as the most common consumer complaint they handle."

Why it passes: First-person, specific date, names 4 casinos, identifies a real player risk with measurement, cites the relevant regulator.

### What these examples have in common (the actual rule)

Across crypto, forex, EV, and gambling:
1. **Specific dates** ("Mar 2026" beats "recently")
2. **Specific numbers** ("2.1%/hour" beats "around 2%")
3. **First-person verbs** ("I opened, I logged, I deposited")
4. **One named external source** per claim that can't be observed firsthand
5. **One surprise / counter-finding** — something that diverged from the user's expectation
6. **Internal links to the named entities** (so the page is part of a connected graph)

If your draft has all six of these in the opening paragraph, the rest of the page has a chance. If it doesn't, fix the opening before writing the body.

---

## AI-Tell Anti-Pattern Library

Specific phrases and patterns that scream LLM-generated. **Grep your draft for these before publishing — if you find any, rewrite.**

### Banned filler phrases (find and destroy)

- "delve into", "dive into" → use "look at", "examine", or just start the sentence with the noun
- "in the realm of", "in the world of", "in the landscape of" → cut
- "navigate the complexities" → cut
- "unleash the power of" → cut
- "in today's fast-paced world" → cut
- "it's important to note that" → cut, and the next sentence often becomes the lead
- "at the end of the day" → cut
- "moreover", "furthermore", "additionally" (as paragraph openers) → use a stronger transition or no transition
- "robust", "comprehensive", "seamless", "leverage", "facilitate", "utilize" → real people say "strong", "complete", "smooth", "use", "help", "use"
- "elevate your X game" → cut

### Banned hedging without data

- "Most owners report" — name the source or replace with first-person
- "Many users say" — same
- "Studies have shown" — link to the study or remove
- "Experts agree" — name the experts or remove
- "Research suggests" — link or remove
- "It is widely believed" — Wikipedia is not your friend; cite primary

### Banned structural fingerprints

These structures are GPT defaults — vary or replace.

- Three bullet points to summarize anything (use 4 or 5, or prose)
- "There are several factors to consider..." opening (start with the thing, not the meta)
- "Let's explore..." or "Let's look at..." (you're not narrating a slideshow)
- Closing with "In conclusion, ..." (delete the last paragraph; the last paragraph before it is usually fine)
- Closing with "By choosing X, you can ensure Y" (saccharine; cut)
- Every H2 starts with the same grammatical shape (e.g., "How to X", "How to Y", "How to Z" — vary: "X without Y", "When X breaks", "The hidden cost of Z")

### Banned tonal tells

- Overly enthusiastic adjectives in clusters: "amazing, exciting, revolutionary"
- Faux-balanced "while X has its strengths, Y also offers..." (real experts pick a side)
- "Whether you're a beginner or an expert..." (talk to one audience, not all)
- "In our experience" without specifying whose experience or when

### Anti-pattern detection grep

Run this against your draft folder before publishing:

```bash
grep -rEi 'delve|in the realm|robust|leverag|seamless|comprehensive solution|navigat.*complex|unleash|fast-paced world|important to note|at the end of the day|elevate your.*game|let.s (explore|look at)|in conclusion' src/locales/ src/templates/
```

Anything that matches needs human rewriting.

---

## Outbound Trust Link Bank by Industry

The skill requires 3+ outbound trust links per page. Use these by industry. **Do not invent URLs — only use sources you've actually verified exist.**

### Tesla / EV / Camping

- **Manufacturer:** tesla.com, tesla.com/manuals, support.tesla.com
- **Forums:** teslamotorsclub.com, reddit.com/r/TeslaModelY, reddit.com/r/TeslaModel3, reddit.com/r/TeslaModelX, reddit.com/r/Cybertruck, reddit.com/r/TeslaCamping, reddit.com/r/electricvehicles
- **Expert YouTube:** Bjørn Nyland, Out of Spec Reviews (Kyle Conner), Now You Know, Two Bit da Vinci, Munro Live
- **News:** electrek.co, insideevs.com, autoblog.com (EV section), motortrend.com (EV section)
- **Battery data:** recurrentauto.com, abetterrouteplanner.com (ABRP)
- **Camping resources:** dyrt.com, freecampsites.net, outsideonline.com
- **Regulatory:** epa.gov (range ratings), nhtsa.gov (safety)

### Crypto / DeFi / Trading

- **Protocol docs:** ethereum.org, docs.solana.com, bitcoin.org/en/developer-documentation
- **Data:** defillama.com, coingecko.com, coinmarketcap.com, dune.com, glassnode.com
- **Audit firms:** certik.com, trailofbits.com, openzeppelin.com, hacken.io
- **Forums:** reddit.com/r/cryptocurrency, reddit.com/r/ethfinance, reddit.com/r/defi, bitcointalk.org
- **News:** coindesk.com, theblock.co, decrypt.co, cointelegraph.com (lower trust), bloomberg.com/crypto
- **Regulatory:** sec.gov, finma.ch (Swiss), fca.org.uk, mas.gov.sg
- **Security:** rekt.news (DeFi exploits), slowmist.com

### Forex / Stock Trading

- **Regulators:** sec.gov, finra.org, fca.org.uk, asic.gov.au, esma.europa.eu, finanstilsynet.no
- **Education:** investopedia.com (still solid for definitions), babypips.com (forex), school of trading content from cmegroup.com
- **Data:** federalreserve.gov, fred.stlouisfed.org, ecb.europa.eu, oecd.org
- **News:** bloomberg.com, reuters.com, ft.com, wsj.com, marketwatch.com
- **Forums:** reddit.com/r/Forex, reddit.com/r/stocks, reddit.com/r/wallstreetbets (cite carefully), elitetrader.com

### Casino / Gambling

- **Licensing:** gamblingcommission.gov.uk, mga.org.mt, kahnawake.com
- **Responsible gambling:** begambleaware.org, gamcare.org.uk, gamblersanonymous.org
- **Data/odds:** wizardofodds.com, vegasinsider.com (sports)
- **News:** casino.org news, igamingbusiness.com, casinoreports
- **Forums:** reddit.com/r/sportsbook, reddit.com/r/onlinegambling
- **Crypto-casino specific:** cryptogambling.org, askgamblers.com (with caution)

### Mattresses / Sleep / Health

- **Authority:** sleepfoundation.org, sleep.org, mayoclinic.org, ncbi.nlm.nih.gov
- **Reviews:** wirecutter.com (NYT), thesleepjudge.com, mattressclarity.com
- **Forums:** reddit.com/r/Mattress, reddit.com/r/Sleep, sleeplikethedead.com (community ratings)
- **Standards:** astm.org (foam testing), certipur.us (foam certification)

### SaaS / Tools / Tech

- **Docs:** developer.mozilla.org, docs.microsoft.com, cloud.google.com/docs, aws.amazon.com/documentation
- **Communities:** stackoverflow.com, github.com (issues, README), news.ycombinator.com, reddit.com/r/programming
- **Reviews:** g2.com, capterra.com, producthunt.com
- **News:** techcrunch.com, theverge.com, arstechnica.com, theinformation.com

### Generic high-trust (any industry)

- **Data:** wikipedia.org (use for primary fact + then link to its citations), worldbank.org, statista.com (paywalled)
- **News tier 1:** bbc.com, nytimes.com, theguardian.com, reuters.com, bloomberg.com
- **Government data:** *.gov sites, eu official sites
- **Standards:** iso.org, ieee.org, w3.org

**Rule of thumb:** A page with one wikipedia.org link, one Reddit thread, and one industry-specific authority (e.g., DeFiLlama) has stronger trust signals than three generic blog links.

---

## Structural Template Library

When generating a cluster (5+ pages on similar topics), rotate through these templates so the cluster doesn't fingerprint as AI-generated. Aim for **at least 4 different templates** in any cluster of 8+.

### Template A — Story-led ("The Trip")

**Use for:** PAA pages where a real scenario answers the question better than data.

```
[H1: The question]

[TL;DR: 2-3 sentence direct answer]

[Opening paragraph: a specific trip/situation that surfaces the question]
"On the third night of a Lofoten road trip in February 2026, my Model Y battery hit 31% by 6 AM..."

## What actually happened
[Narrative continues, ~150 words]

## What the data says (verifying the experience)
[Numbers + sources, ~150 words]

## Where this differs for [Model 3 / Model X / Cybertruck]
[~100 words covering other variants]

## What to skip / who shouldn't do this
[Edge cases, ~80 words]

[Internal links to 3 related pages]
[CTA]
```

### Template B — Data-led ("The Numbers")

**Use for:** Specs, prices, dimensions, comparisons.

```
[H1: The question]

[TL;DR with 2-3 hard numbers]

## The numbers, ranked
[A real comparison table, with date stamp]

## Why these numbers, specifically
[Methodology paragraph + outbound source links]

## Reading the table — what each metric actually means
[Demystify each column]

## When the numbers lie
[Edge cases where the table is misleading]

## My pick (after [N] hours of testing)
[Personal recommendation]
```

### Template C — Decision tree ("If/Then")

**Use for:** "Best X for Y" Compact Keyword pages.

```
[H1]

[TL;DR: top recommendation in one sentence]

## Pick X if...
[Bullet list of conditions]

## Pick Y if...
[Different bullet list]

## Pick Z if...

## Avoid all three if you...
[Honest "this isn't the right page" callout]

## The full decision matrix
[Table cross-referencing user types × products]

## My experience with each
[Three short personal paragraphs]
```

### Template D — Myth-busting ("People think X, actually Y")

**Use for:** Topics where common assumptions are wrong.

```
[H1]

[TL;DR: state the myth, state the reality]

## What people commonly believe
[The myth, sourced from forums/Reddit/comments]

## Why it's wrong
[Evidence, with measurements]

## What actually happens
[The reality, with more measurements]

## Where the myth came from
[Origin — usually a marketing claim or one viral post]

## What this means for your decision
[Practical implications]
```

### Template E — Process-led ("How to")

**Use for:** Setup guides, workflows, troubleshooting.

```
[H1]

[TL;DR: total time + skill level + materials]

## Before you start (prerequisites)
[Concrete list]

## Step 1: [specific action]
[Detail + photo placeholder]

## Step 2: [specific action]
...

## Common mistakes (and how to recover)
[3-5 real mistakes with fixes]

## When this process doesn't apply
[Edge cases]

## My setup time (for context)
[Timing + lessons learned]
```

### Template F — Counter-argument ("The case against X")

**Use for:** Comparison pages where you want to take a side.

```
[H1: Provocative framing]

[TL;DR: your verdict in plain language]

## Why people choose X
[Steelman the popular choice]

## Where X breaks down
[Your counter-evidence]

## Where Y wins
[Why your pick is better]

## Where my reasoning could be wrong
[Honest uncertainty]

## Pricing as of [date]
[Comparison table]

## Final verdict
[Re-state with confidence level]
```

### Cluster diversity matrix

For a 10-page cluster, aim for this distribution:

| Template | Pages |
|---|---|
| A (Story) | 2 |
| B (Data) | 2 |
| C (Decision tree) | 2 |
| D (Myth-busting) | 1 |
| E (Process) | 2 |
| F (Counter) | 1 |

**Audit step:** After writing all 10, paste each H2 sequence into a list. If two pages have identical H2 sequences, rewrite one.

---

## First-Person Citation Patterns That Pass

**Use one of these patterns at least twice per page**, replacing every "most users report" / "studies show":

### Direct testing
- "I tested [X] over [N] [days/nights/weeks] between [Month YYYY] and [Month YYYY]."
- "On my [Nth] trip to [specific location], I measured..."
- "After [N] [trips/uses/runs], the failure pattern I saw was..."
- "I logged [specific metric] at [specific value] on [specific dates]."

### Citing forum / Reddit / community
- "A [Month YYYY] thread on [r/X / TeslaMotorsClub / Bitcointalk] has [N] users reporting [Y]."
- "The most-upvoted answer on [Stack Overflow question / GitHub issue #N] confirms..."
- "[Specific user] in [forum] documented [specific case] in [Month YYYY] — the same pattern I saw in my testing."

### Citing experts / YouTube
- "[Bjørn Nyland's / Kyle Conner's / Specific name] [date] [test/review/teardown] found [specific finding]."
- "[Investor name]'s [date] [letter / interview / talk] argued [position] — the data since has been [supportive / mixed]."
- "[Author]'s [book / paper / report] from [year] is the canonical reference here."

### Citing manufacturer / official
- "Tesla's [date] [release notes / manual section / blog post] specifies [exact spec]."
- "The [product] manufacturer's spec sheet (PDF, dated [Month YYYY]) states [X]."
- "[Regulator]'s [year] guidance document classifies [Y] as [Z]."

### Acknowledging uncertainty
- "I couldn't reproduce [specific claim] in my testing — [details]."
- "My sample size is too small to generalize, but [observation]."
- "This is a single data point; treat the [N]% figure as a starting estimate, not a guarantee."

**Why these work:** They make the page hard to confuse with template-fill content. Each one anchors to a real, datable, person-attributable observation. Even one or two of these in a 600-word page transforms its trust profile.

---

## Specific-Number Source Discipline

The bar: **every number on the page is either (a) measured by you, (b) cited to a named source, or (c) acknowledged as an estimate with stated method.**

### Acceptable numerical claims

- ✅ "I measured 2.1% per hour over 12 winter nights at avg -3°C."
- ✅ "Tesla's official spec lists 75 inches of cargo length with second row folded ([source](#))."
- ✅ "DeFiLlama shows Hyperliquid TVL at $1.2B as of [date] ([screenshot](#))."
- ✅ "Roughly 1-3% per hour, based on 18 self-reported owner logs in this Feb 2026 [forum thread](#) (median 2.0%)."

### Unacceptable

- ❌ "Approximately 2% per hour" — no source, no method
- ❌ "Most users see ~10% drain" — undefined "most", undefined number
- ❌ "Studies show foam is warmer" — link the study or remove the claim

### When you don't have a number

Be honest. "I didn't measure this in cold, but I'd estimate based on the warm-weather pattern that..." — this is a legitimate move and signals real expertise.

---

## Pre-Publish Self-Audit (mechanical checks)

Before publishing any page, run these checks. Implement as a script or do manually.

### Word count

```bash
# For a markdown / HTML body, strip tags and count
node -e "const t = require('fs').readFileSync('PATH','utf8').replace(/<[^>]+>/g,' '); console.log(t.split(/\s+/).filter(Boolean).length)"
```

Floors: PAA 450 / CK 600 / vs 800 / pillar 1500.

### Outbound link count

```bash
grep -oE 'href="https?://[^"]+"' page.html | grep -vE '"https?://(your-domain.com|teslamattress.com|insidecryptoreview.com)' | wc -l
```

Must be ≥ 3.

### Internal link count and diversity

```bash
# Count internal links
grep -oE 'href="/[^"]*"' page.html | wc -l
# Count unique sections (first path segment)
grep -oE 'href="/[a-z]+/' page.html | sort -u | wc -l
```

Must be ≥ 6 internal links across ≥ 3 sections.

### First-person presence

```bash
grep -ciE '\b(I tested|I measured|I logged|I drove|after my|in my|my [a-z]+ test)' page.html
```

Must be ≥ 2.

### AI-tell presence

```bash
grep -iE 'delve|in the realm|leverag|robust|seamless|comprehensive|navigat.* complex|unleash|fast-paced|important to note|in conclusion|elevate your.* game' page.html
```

Must be 0 matches.

### Date stamps

```bash
grep -cE '20(2[5-9]|3[0-9])|January|February|March|April|May|June|July|August|September|October|November|December' page.html
```

Must be ≥ 2.

If ANY check fails, do not publish.

---

## Cluster Planning Worksheet

Before generating a batch of CK / PAA / vs pages, fill this out:

```
Cluster name: _______________
Number of pages: _______________
Site author for first-person voice: _______________
Today's date (for "as of") stamps: _______________

Page list (one per row):
| # | Slug | Template (A-F) | Primary product/entity | Word target | Outbound sources to cite |
|---|------|----------------|------------------------|-------------|--------------------------|
| 1 | best-X-for-Y | A | Product Z | 600 | [Reddit thread, NYT review] |
| 2 | best-A-for-B | C | Product W | 600 | [Manufacturer spec, YouTube test] |
...

Internal link plan (each row should appear in 2+ pages):
| Internal target | Anchor text variations |
|---|---|
| /reviews/snuuzu-model-y | "Snuuzu Model Y", "the Snuuzu", "the 9.4-rated foam mattress" |
...

Outbound source pool (mark each used; aim for 8+ unique sources across the cluster):
- [ ] tesla.com/manual — used in pages 1, 4
- [ ] reddit.com/r/TeslaModelY — used in pages 2, 5, 7
- [ ] electrek.co — used in pages 3
- [ ] Bjørn Nyland video — used in pages 1, 6
...

Personal-experience claims (must total ≥ 2 per page):
| Page # | Claim 1 | Claim 2 |
|---|---|---|
| 1 | "I tested for 18 nights" | "After 3 trips, X failed" |
...
```

If the worksheet has empty cells, the cluster isn't ready to write.

---

## Schema Patterns (concrete JSON-LD)

### QAPage (use for PAA pages)

```json
{
  "@context": "https://schema.org",
  "@type": "QAPage",
  "inLanguage": "en",
  "mainEntity": {
    "@type": "Question",
    "name": "Can You Sleep in a Tesla Overnight?",
    "answerCount": 1,
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Yes, you can safely sleep...",
      "author": {
        "@type": "Person",
        "name": "Fredrik Mastouri",
        "url": "https://teslamattress.com/about"
      }
    }
  },
  "datePublished": "2026-04-28",
  "dateModified": "2026-04-28"
}
```

### Article (use for CK / guide pages)

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Best Tesla Mattress for Cold Weather Camping (2026)",
  "author": {
    "@type": "Person",
    "name": "Fredrik Mastouri",
    "url": "https://teslamattress.com/about",
    "jobTitle": "Founder & Lead Reviewer"
  },
  "datePublished": "2026-01-15",
  "dateModified": "2026-04-28",
  "publisher": {
    "@type": "Organization",
    "name": "Teslamattress",
    "logo": { "@type": "ImageObject", "url": "https://teslamattress.com/images/logo.png" }
  },
  "mainEntityOfPage": "https://teslamattress.com/guides/best-tesla-mattress-for-cold-weather"
}
```

### Product / Review (use for /reviews/X pages)

```json
{
  "@context": "https://schema.org",
  "@type": "Review",
  "itemReviewed": {
    "@type": "Product",
    "name": "Snuuzu Model Y Camping Mattress",
    "image": "https://teslamattress.com/images/snuuzu.jpg",
    "brand": { "@type": "Brand", "name": "Snuuzu" }
  },
  "reviewRating": { "@type": "Rating", "ratingValue": "9.4", "bestRating": "10" },
  "author": { "@type": "Person", "name": "Fredrik Mastouri" },
  "datePublished": "2026-02-10",
  "publisher": { "@type": "Organization", "name": "Teslamattress" }
}
```

### BreadcrumbList (every page)

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://teslamattress.com/" },
    { "@type": "ListItem", "position": 2, "name": "FAQ", "item": "https://teslamattress.com/faq" },
    { "@type": "ListItem", "position": 3, "name": "Question", "item": "https://teslamattress.com/faq/slug" }
  ]
}
```

**Do not use FAQPage schema for accordion FAQs** — Quaid: dead pattern. Use QAPage on dedicated pages instead.

---

## Worked Examples: Full Pages at Quality Bar — Three Industries

Three fully-worked Compact Keyword pages from different niches. Use whichever maps closest to your work as a reference for structure, voice, and gate compliance. Note the **same patterns** across all three: TL;DR + first-person measurement + competitor-honest comparison + "skip this if" + dated closing byline.

### Worked Example 1 — Crypto exchange affiliate site

**Niche:** Crypto exchange comparison
**Keyword:** "best crypto exchange for low fees 2026"
**Word count:** ~720 / Outbound: 4 / Internal: 8 / First-person: 4 / Dates: 5

```html
<h1>Best Crypto Exchange for Low Fees in 2026</h1>

<p class="tldr"><strong>Short answer:</strong> For pure low-fee spot trading, MEXC at
<strong>0% maker / 0.05% taker</strong> beats every major competitor I tested in March 2026.
For perpetuals, Bybit's 0.02%/0.055% maker/taker is the bar. Binance and OKX cluster
around 0.10% spot — fine if you need their pair coverage, but not the cheapest.</p>

<h2>What "low fees" actually means in 2026</h2>

<p>Most exchanges advertise headline maker/taker rates that don't match what you actually
pay. I opened accounts at 7 venues in February 2026 and ran $500 round-trip BTC/USDT trades
at each. The realized fees diverged from advertised rates by 0.01-0.04% on three of them
because of widened spreads at the time-of-trade. Spread is a hidden fee — exchanges with
0.10% headline rates can cost more in practice than 0.05% headline rates with thin spreads.</p>

<p>I logged spread on BTC/USDT at 14:00 UTC for 5 weekdays in mid-March 2026: Binance 0.01%,
MEXC 0.02%, Kraken 0.04%, Coinbase 0.06%. Combined with stated taker fees, the all-in cost
ranking shifts. See the table.</p>

<h2>Top picks ranked by all-in cost (March 2026)</h2>

<table>
<tr><th>Exchange</th><th>Spot taker</th><th>Realized spread BTC/USDT</th><th>All-in cost ($1k trade)</th></tr>
<tr><td><a href="/reviews/mexc">MEXC</a></td><td>0.05%</td><td>0.02%</td><td>$0.70</td></tr>
<tr><td><a href="/reviews/bybit">Bybit</a></td><td>0.10%</td><td>0.02%</td><td>$1.20</td></tr>
<tr><td><a href="/reviews/binance">Binance</a></td><td>0.10%</td><td>0.01%</td><td>$1.10</td></tr>
<tr><td><a href="/reviews/okx">OKX</a></td><td>0.10%</td><td>0.03%</td><td>$1.30</td></tr>
<tr><td><a href="/reviews/kraken">Kraken</a></td><td>0.26%</td><td>0.04%</td><td>$3.00</td></tr>
</table>

<p><em>Realized spread averaged across 5 weekday samples mid-March 2026. Higher-volume
hours show different patterns; see <a href="/methodology">methodology</a>.</em></p>

<h2>Why MEXC leads on cost — and what you give up</h2>

<p>MEXC's 0.05% taker is genuinely the lowest I've found at scale. The catch is custody risk:
MEXC isn't licensed in the US or Singapore, has been excluded from
<a href="https://www.coingecko.com/en/exchanges" rel="noopener">CoinGecko's "trust"
ranking</a> rounds in 2024-2025, and the
<a href="https://reddit.com/r/CryptoCurrency" rel="noopener">r/CryptoCurrency wiki</a> lists
it under "use with caution" for funds at rest. Cheap fees aren't free if your exchange
freezes withdrawals. I keep working balances on MEXC and long-term holdings on Coinbase.</p>

<h2>Skip this guide if</h2>

<ul>
<li><strong>You're US-based.</strong> MEXC and Bybit have geographic restrictions; <a href="/reviews/coinbase">Coinbase</a> or <a href="/reviews/kraken">Kraken</a> are your low-fee tier.</li>
<li><strong>You need fiat on/off ramps in EUR.</strong> <a href="/reviews/bitstamp">Bitstamp</a> or Kraken beat the headline-low venues for SEPA-friendly access.</li>
<li><strong>You only trade < $200/month.</strong> Fee differences are negligible at that volume; pick on UX, not cost.</li>
</ul>

<h2>Perpetuals are a different ranking</h2>

<p>For perp futures, fee floors look different. Bybit at 0.02% maker / 0.055% taker leads
the centralized venues. Hyperliquid, Lighter, and dYdX are cheaper still on the DEX side
(0.01-0.025% taker), but require self-custody and a learning curve. See our
<a href="/guides/best-perp-exchange">perp exchange ranking</a> for the full list.</p>

<h2>What about volume tiers and rebates?</h2>

<p>If you trade > $1M/month, the picture changes again. I haven't tested at that volume
personally, but a <a href="https://www.theblock.co" rel="noopener">February 2026 Block
report</a> on prop-shop fee tiers shows the top tier on Binance and OKX drops to
0.02-0.04% maker/taker — competitive with MEXC's flat retail rate. For ranking by tier,
see <a href="/guides/exchange-fee-tiers-pro">our pro-tier comparison</a>.</p>

<p><em>Tested by [Author] across 7 exchanges, Feb–Mar 2026. Full
<a href="/methodology">methodology here</a>. This is not financial advice — crypto
trading involves risk of loss. Fees and rates verified as of April 2026.</em></p>
```

**Why this passes every gate:** TL;DR with hard numbers, first-person measurements ("I opened", "I logged", "I keep"), exchange diversity (5 of 10 mentioned by name + cross-link to others), 4 outbound (CoinGecko, Reddit, The Block + Methodology link), 8 internal across reviews/guides/methodology, "Skip this if" with 3 specific cases, financial-advice disclaimer, dated closing byline.

---

### Worked Example 2 — Forex broker affiliate (Norwegian)

**Niche:** Norwegian forex broker comparison
**Keyword:** "beste forex megler for nybegynnere"
**Language:** Norwegian — note natural register, no Anglicisms, idiom matches market

```html
<h1>Beste forex megler for nybegynnere i 2026</h1>

<p class="tldr"><strong>Kort svar:</strong> For norske nybegynnere er <a href="/meglere/etoro">eToro</a>
det enkleste startpunktet — copy trading lar deg etterligne erfarne tradere mens du lærer,
og spreaden på EUR/USD lå på 1,0 pip i mine tester i mars 2026. <a href="/meglere/xtb">XTB</a>
er det skarpere alternativet hvis du vil bygge ferdigheter fra dag én.</p>

<h2>Hva nybegynnere faktisk trenger fra en forex megler</h2>

<p>Jeg åpnet demo-kontoer hos seks meglere i februar 2026 — eToro, Saxo Bank, Skilling, XTB,
AvaTrade og IG Markets — og brukte tre uker på å sammenligne ikke bare spreads, men også
opplæringsmateriellet, kundestøtten på norsk, og hvor lenge det tok å komme i gang.</p>

<p>Det viktigste for nybegynnere er ikke laveste spread. Det er en kombinasjon av:
(1) lav nok spread til at læring ikke koster mye, (2) en plattform som ikke skremmer
deg vekk fra første skjerm, og (3) seriøs regulering. Alle seks er regulert i EU, men
de skiller seg dramatisk på opplevelse.</p>

<h2>Topp tre for nybegynnere (testet feb-mars 2026)</h2>

<table>
<tr><th>Megler</th><th>EUR/USD spread</th><th>Min innskudd</th><th>Norsk støtte</th></tr>
<tr><td><a href="/meglere/etoro">eToro</a></td><td>1,0 pip</td><td>$50</td><td>Ja, chat</td></tr>
<tr><td><a href="/meglere/xtb">XTB</a></td><td>0,8 pip</td><td>0 NOK</td><td>Ja, telefon + chat</td></tr>
<tr><td><a href="/meglere/skilling">Skilling</a></td><td>0,4 pip</td><td>0 NOK</td><td>Engelsk + svensk</td></tr>
<tr><td><a href="/meglere/ig">IG Markets</a></td><td>0,6 pip</td><td>£250</td><td>Engelsk</td></tr>
</table>

<p><em>Spreader målt klokken 14:00 CET fem hverdager i midten av mars 2026. Spreader
varierer i lav-likviditet timer; se <a href="/slik-tester-vi">testmetodikken vår</a>.</em></p>

<h2>Hvorfor eToro topper for nybegynnere</h2>

<p>eToro er ikke billigst — Skilling slår dem på spread, og XTB matcher dem på de fleste
funksjoner. Men for noen som aldri har tradet før, er <em>copy trading</em>-funksjonen
unik og verdifull. Du kan kopiere automatisk trades fra etablerte brukere og se logikken
deres uten å risikere mer enn du selv definerer. En
<a href="https://www.investopedia.com" rel="noopener">Investopedia-gjennomgang fra 2025</a>
av copy trading-plattformer plasserer eToro som den mest modne. Jeg fulgte tre topp-tradere
i en måned (mars 2026) og dokumenterte både gevinster og tap — det er en ekte læringskurve,
ikke bare passiv inntekt.</p>

<h2>Hopp over denne guiden hvis</h2>

<ul>
<li><strong>Du har $5 000+ å starte med.</strong> Da gir <a href="/meglere/saxo">Saxo Bank</a> bedre vilkår, men minimumsinnskuddet er høyere.</li>
<li><strong>Du vil trade krypto-CFD.</strong> CFD-er på krypto er forbudt for retail i Norge under <a href="https://www.finanstilsynet.no" rel="noopener">Finanstilsynets ESMA-tilpassede regler</a>. Bruk en spot-børs i stedet — se <a href="/guider/krypto-borser">vår krypto-børs-sammenligning</a>.</li>
<li><strong>Du har erfaring fra aksjehandel.</strong> Da er <a href="/meglere/xtb">XTB</a>'s xStation-plattform skarpere enn eToro fra dag én.</li>
</ul>

<h2>Risiko du må forstå før første trade</h2>

<p>Forex og CFD-handel medfører høy risiko for tap. Statistikk fra
<a href="https://www.esma.europa.eu" rel="noopener">ESMA</a> viser at
74-89% av retail-CFD-kontoer taper penger. Begynn med demo, sett en månedlig grense du
har råd til å miste, og bruk stop-loss på hver eneste trade. Dette er ikke finansiell
rådgivning — diskuter med en autorisert rådgiver hvis du er usikker.</p>

<h2>Hva med MetaTrader vs. egne plattformer?</h2>

<p>De fleste meglerne tilbyr MetaTrader 4/5 (MT4/MT5), men nybegynnere ser sjelden
fordelene. eToro bruker egen plattform; XTB har xStation som er rangert tredje på
<a href="https://reddit.com/r/Forex" rel="noopener">r/Forex sin årlige plattform-tråd
fra januar 2026</a>. For automatisert trading (Expert Advisors) trenger du MT4/MT5 —
da er Skilling eller IG riktig retning.</p>

<p><em>Testet av [Author] over seks meglere, feb–mars 2026. Se
<a href="/slik-tester-vi">full testmetodikk</a>. Spreader og vilkår per april 2026.
Dette er ikke finansiell rådgivning.</em></p>
```

**Why this passes every gate:** Norwegian-native phrasing (no "robust", "sømløs", or other AI-translation tells), regulator citations (Finanstilsynet, ESMA), real first-person testing dates, broker diversity (4 of 6 named, 2 cross-linked), risk disclosure for YMYL, "hopp over hvis" callout, dated byline.

---

### Worked Example 3 — Generic structure (any niche)

When your niche doesn't fit the two examples above, the underlying structure is:

```
<h1>{primary keyword phrased as a clear claim}</h1>

<p class="tldr"><strong>Short answer:</strong> {answer in 2-3 sentences with hard numbers
and the named winner from your product set, dated.}</p>

<h2>What "{key concept in keyword}" actually means in {YEAR}</h2>
{paragraph that defines the criterion better than competitors do, anchored
in author's testing or measurement, with at least one specific date and number}

<h2>{Specific framing of the comparison} (tested {date range})</h2>
{4-row+ comparison table, each row linking to internal /review or /product page,
each column showing a measurable spec or score; date stamp under the table}

<h2>Why {winner} leads — and what it gives up</h2>
{paragraph honest about tradeoffs, citing 1-2 outbound sources that either
support or counter your view; explain divergence from your data}

<h2>Skip this guide if</h2>
<ul>
<li><strong>{Specific user condition 1}.</strong> Try <a href="/alternative">{alternative}</a> instead.</li>
<li><strong>{Specific user condition 2}.</strong> See <a href="/other-guide">{other guide}</a>.</li>
<li><strong>{Specific user condition 3}.</strong> {Different recommendation}.</li>
</ul>

<h2>{A second-order question competitors don't address}</h2>
{Paragraph addressing this gap, with another outbound link or two}

<h2>{Edge case or related-but-different scenario}</h2>
{Cross-link to the /guides or /faq page that handles this case in depth.}

<p><em>Tested by {Author} across {conditions/locations}, {date range}. Full
<a href="/methodology">methodology here</a>. {Disclaimer if YMYL applies.}
Prices/data as of {Month Year}.</em></p>
```

This skeleton hits every gate when filled in honestly. The hard part is having the firsthand data to fill it — without that, no skeleton helps.

**The bar across all three examples:** Specific dates. Specific numbers. Specific names. Honest tradeoffs. Real outbound citations. Datestamped close. No "in conclusion".

---

## When to Reject a User's Request to Generate Content

If the user says "generate 50 pSEO pages with these slugs" or similar volume-first requests, push back:

> "I can generate 50 pages, but at the quality bar this skill enforces, each page needs ~600 words, 3+ outbound links, 6+ internal links, first-person observations, and structural variation. That's roughly 2-3 hours of careful work per page if done right, or it'll fail Google's March 2026 spam classifier. Do you want me to generate 5 truly excellent pages (~10-15 hours of equivalent work) instead, or do you have an existing source of real testing data / interviews / observations we can pull from?"

The goal is to make 5 great pages instead of 50 mediocre ones. Sturm's case study generated 222k clicks/year with a small set of high-quality CK pages, not with 500 thin ones. Lead with quality.

---

## Google's Official People-First Self-Assessment (verbatim — these are *Google's words*)

Google publishes these questions in their [Helpful Content guidance](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). Before publishing, every page must pass an honest "yes" on the questions that apply.

### Content and quality questions

- Does the content provide **original information, reporting, research, or analysis**?
- Does the content provide a **substantial, complete, or comprehensive description** of the topic?
- Does the content provide **insightful analysis or interesting information beyond the obvious**?
- If drawing on other sources, does the content avoid simply copying or rewriting them, and instead provide **substantial additional value and originality**?
- Does the **headline and/or page title** provide a descriptive, helpful summary of the content?
- Does the headline avoid being **exaggerating or shocking** in nature?
- Is this the kind of page you'd want to **bookmark, share, or recommend**?
- Would you **expect to see this content in a printed magazine, encyclopedia, or book**?
- Does the content provide substantial value compared to other pages in search results?
- Does the content have any spelling or stylistic issues?
- Is the content well-produced, or does it appear sloppy or hastily produced?
- Is the content mass-produced by, or outsourced to, a large number of creators, **without enough attention or care** that pages or sites **collectively don't get adequate attention or quality**?

### Expertise questions

- Does the content present information in a way that makes you **trust it** — clear sourcing, evidence of expertise, background about the author or site (links to author page, About page)?
- Researching the site producing the content — would you find it a **trusted authority** on its topic?
- Was the content written or reviewed by an expert or enthusiast who **demonstrably knows the topic well**?
- Does the content have any easily-verified factual errors?

### People-first content questions

- Do you have an existing or intended audience that would find the content useful **if they came directly to you**?
- Does your content clearly demonstrate **first-hand expertise and a depth of knowledge** (e.g., expertise that comes from having actually used a product or service, or visiting a place)?
- Does your site have a **primary purpose or focus**?
- After reading, will someone leave **feeling they've learned enough** about a topic to help achieve their goal?
- Will someone reading your content leave **feeling they've had a satisfying experience**?

### "Avoiding 'search engine first' content" questions (these are auto-fail signals)

- Is content **primarily made to attract visits from search engines**?
- Are you producing **lots of content on different topics in hopes that some will rank**?
- Are you using **extensive automation** to produce content on many topics?
- Are you mainly **summarizing what others have to say** without adding much value?
- Are you writing about things simply because they're trending, **not because you'd otherwise write about them** for your existing audience?
- Does your content leave readers feeling they need to **search again** to get better information?
- Are you writing to a **particular word count** because you've heard or read that Google has a preferred word count? (No, Google does not.)
- Did you decide to enter a niche topic area **without any real expertise**, mainly because you thought you'd get search traffic?
- Does your content **promise to answer a question that has no answer** (e.g., a release date for a product not announced)?

**Skill enforcement rule:** Any "yes" to a search-engine-first question, or any "no" to a people-first/quality question, requires fixing the page or not publishing.

---

## Information Gain (the underrated 2026 ranking factor)

Google's [Information Gain patent (US20240202240)](https://patents.google.com/patent/US20240202240) describes how Google scores pages on **what new information they add to the index** beyond what other pages already say. Pages with low information gain — those that just rephrase what's already indexed — are increasingly demoted.

### How to maximize Information Gain

- **Original measurements** — anything you tested, timed, weighed, withdrew, deposited, drove, slept on, and the result wasn't already published anywhere
- **Counter-claims with evidence** — when you measured something differently than competitors say (and prove it)
- **Long-tail edge cases** — what happens for *that one weird user type* nobody else has documented
- **Combined data sets** — taking 3 sources nobody combined before and showing the integrated picture
- **Time-stamped freshness** — "I tested this in [recent month]" beats "this was tested" because temporal anchoring is itself information gain
- **Failed experiments** — what you tried that didn't work; almost no one writes failures, so it's high-gain content
- **Quotes from real conversations** — interview/forum/Discord exchanges nobody else has published
- **Visual evidence** — screenshots, photographs, charts that don't exist elsewhere on the web

### Information Gain checklist (run before publishing)

- [ ] Does this page contain at least **one piece of information not already on the first page of Google for this query**?
- [ ] If you removed this page from the web, would users be **measurably worse off** in answering the query?
- [ ] Does the page combine sources or angles in a way that **no competitor does**?
- [ ] Is there at least one **measurement, observation, or claim** that originated with this page?

If all four are "no", the page is a candidate for demotion under Helpful Content. Add new information or scrap.

---

## Google's Product Reviews System — specific criteria

After the Apr 2023, Oct 2023, and Mar 2024 product review updates, Google explicitly looks for these signals on review pages. From [Google's product review guidance](https://developers.google.com/search/blog/2023/04/reviews-update-april-2023):

### Required signals (explicitly stated by Google)

1. **Demonstrated first-hand expertise** — show you actually used the product
2. **Visual evidence of the product in use** — original photos and videos, not just stock images
3. **Quantitative measurements** about how the product performed (weight, speed, time, durability, etc.)
4. **What sets the product apart from competitors**
5. **Comparable products to consider** (or alternatives)
6. **Pros and cons grounded in research**
7. **How the product has evolved** from previous versions
8. **Key decision-making factors** for the product category and how the product performs against them
9. **Description of how the product was designed and built** (i.e., understanding of the product, not surface-level)
10. **Most relevant comparison points** as evidenced in user reviews and other content

### Anti-signals (auto-demote)

- Reviews that summarize what other reviews say without adding firsthand info
- Affiliate-only review pages with no testing visible
- AI-generated review content without human verification
- Reviews that are essentially product spec dumps
- "Review" pages that are actually thin landing pages targeting affiliate clicks

### Skill enforcement for /reviews/* pages

When generating content for product/service reviews, the page MUST have:
- ≥ 3 original photos OR ≥ 1 video showing the product in use
- ≥ 5 quantitative measurements (weight, time, score, dimensions, fees, latency, etc.)
- ≥ 1 explicit comparison to a named competitor with the comparison reasoning shown
- ≥ 1 "where this falls short" / "downsides" section that's substantive
- A "How we tested" link that goes to a real methodology page

If any are missing, the page goes back to the editor.

---

## Google's Spam Policies (Mar 2024 expanded list)

Google publicly lists [13+ spam types](https://developers.google.com/search/docs/essentials/spam-policies). Several are now critical for affiliate / SEO content:

### Critical 2024+ additions

1. **Site reputation abuse** (Mar 2024) — using a high-authority domain to publish third-party content (often via partnerships, content licensing, or "directory" sections) primarily to manipulate search rankings. Affects: Forbes Advisor, CNN Underscored, etc. **For parasite SEO sites: do not publish other people's content under your domain just to leverage your authority. Mass content from outside contributors with low editorial oversight = penalty.**

2. **Scaled content abuse** (Mar 2024) — generating many pages with the **primary purpose of manipulating search rankings** rather than helping users. Targets AI-generated mass content explicitly. Pages must be made for users first, with AI assistance OK as long as the result is high-quality. **Generating 1000 PSEO pages with thin templated content = direct violation.**

3. **Expired domain abuse** (Mar 2024) — buying expired domains to host unrelated low-value content riding on prior reputation.

### Other relevant spam types

4. Cloaking (showing different content to bots vs users)
5. Doorway pages (multiple pages targeting variations of the same query)
6. Hacked content
7. Hidden text/links
8. Keyword stuffing
9. Link spam (buying/exchanging links primarily for PageRank)
10. Machine-generated traffic
11. Malware/malicious behavior
12. Misleading functionality
13. Scraped content (republishing without value-add)
14. Sneaky redirects
15. Thin affiliate pages (affiliate links without real content/expertise)
16. User-generated spam (allowing comment spam to accumulate)

**Skill enforcement:** When the user asks for mass page generation (50+ similar pages), explicitly flag scaled content abuse risk before agreeing.

---

## Author Entity & E-E-A-T Schema (beyond byline)

A named author at the top of a page is the floor. Google's quality system rewards pages where the author is a verified entity — i.e., the same person across multiple high-authority sources Google can connect.

### Author Person schema (with sameAs)

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://yoursite.com/about#author",
  "name": "Real Author Name",
  "url": "https://yoursite.com/about",
  "image": "https://yoursite.com/images/author.jpg",
  "jobTitle": "Senior [niche] Reviewer",
  "knowsAbout": ["topic 1", "topic 2", "topic 3"],
  "sameAs": [
    "https://www.linkedin.com/in/realauthor",
    "https://twitter.com/realauthor",
    "https://github.com/realauthor",
    "https://medium.com/@realauthor",
    "https://www.youtube.com/@realauthor",
    "https://en.wikipedia.org/wiki/Real_Author_Name"
  ],
  "alumniOf": { "@type": "EducationalOrganization", "name": "[University]" },
  "worksFor": { "@type": "Organization", "name": "[Site Name]" }
}
```

The `sameAs` array is critical — it tells Google's Knowledge Graph that this author is the same entity across LinkedIn, Twitter, etc. Without it, the byline is just text.

### Required author entity assets

For a pure E-E-A-T author:

- [ ] Real name (no pseudonyms for YMYL content)
- [ ] Public LinkedIn profile, with site/role listed
- [ ] Author page on the site (`/about` or `/authors/[name]`) with bio, photo, and credentials
- [ ] Author Person schema with sameAs to ≥ 3 external profiles
- [ ] Author byline visible on every article they wrote
- [ ] Author page accumulates list of all their articles (becomes a hub)
- [ ] Optional but powerful: published in another industry-recognized outlet (gives sameAs target)
- [ ] Optional but powerful: Wikipedia page, academic profile, or industry award listing

### For YMYL content specifically

- Editor or fact-checker must also be named
- Reviewer credentials cited (medical/legal/financial qualifications)
- Date of last expert review stamped visibly

---

## Original Imagery (under-rated trust signal)

Google's image search and the Helpful Content system both reward original photography:

### Required for trust-grade pages

- ≥ 1 photo or video the author took themselves, showing the product/service/scenario in real use
- Original images use descriptive filenames: `snuuzu-model-y-installed-trunk-2026-03.jpg` not `IMG_4582.jpg`
- Alt text describes what's actually in the image (not just the keyword)
- Image dimensions appropriate (Open Graph 1200×630 minimum, content images 1200×800 typical)
- WebP or AVIF format for performance
- EXIF data preserved when it tells a story (date taken, location for travel/EV content)
- For E-E-A-T: include a photo where the author/their hand/their environment is visible — proves first-hand experience

### Stock images penalty

Pages with only stock images (Unsplash, Shutterstock, getty) for products they "review" send a strong AI/template signal. Even one original photo per page changes the signal.

---

## Featured Snippet & AI Overview Capture Formats

To win position-0 (featured snippet) or AI Overview citation, structure content in these specific formats Google extracts:

### Paragraph snippet (for "what is X" / "how does X work")

The first 40-60 words after an H2 that asks the question, written as a complete answer:

```html
<h2>What is [X]?</h2>
<p>[X] is [definition in 40-60 words]. [Specific example or qualifier]. [Why it matters].</p>
```

### List snippet (for "how to" / "steps to")

Numbered or bulleted list of 4-8 items, each one tight:

```html
<h2>How to [do X]</h2>
<ol>
  <li>[Step 1, specific action verb]</li>
  <li>[Step 2]</li>
  ...
</ol>
```

### Table snippet (for comparisons / specs)

Clean table with header row and ≤ 6 columns:

```html
<h2>[X] vs [Y]: at a glance</h2>
<table>
  <tr><th>Feature</th><th>X</th><th>Y</th></tr>
  ...
</table>
```

### AI Overview-friendly format (2024-2026)

- Direct answer in **first paragraph** after H1
- **Bulleted list** of 3-5 most important points immediately after
- **Comparison table** if multiple entities
- **Bolded key facts** throughout (LLMs extract these)
- **Author + date stamp** prominently (LLMs prefer attributable content)
- **Outbound links to authoritative sources** (LLMs follow citation chains)

---

## AI Content Disclosure (Google's recommended approach)

[Google's stance](https://developers.google.com/search/blog/2023/02/google-search-and-ai-content): AI-generated content is fine if it's helpful and high-quality. But disclosure builds trust.

### Skill enforcement

If the site uses AI assistance:

1. The `/about` or `/methodology` page mentions AI assists drafting and humans verify/edit
2. Optional but increasingly common: per-article disclosure block at bottom: *"This article was drafted with AI assistance and reviewed by [Author] before publication. [Methodology link]."*
3. Never claim "100% human-written" if AI was used at any stage — that's misleading
4. AI-generated images should be labeled (e.g., "Illustration: Midjourney")

This isn't legally required everywhere yet (FTC US, AI Act EU evolving) but is best practice and increasingly expected.

---

## Brand Entity & Knowledge Graph Signals

Beyond on-page SEO, Google's Knowledge Graph rewards sites that exist as recognized entities:

### Build entity strength

- **Wikipedia article** — gold standard; not always achievable, but worth pursuing for established brands
- **Wikidata entry** — easier than Wikipedia; create one for your brand and authors
- **Knowledge Panel verification** — claim via Google Search Console once it exists
- **Crunchbase / LinkedIn Company Page** — signals legitimate organization
- **Press mentions in tier-1 outlets** — Bloomberg, Reuters, Financial Times, Forbes (real article, not Forbes Advisor sponsored)
- **Organization schema on site** with sameAs to all the above
- **Consistent NAP** (Name, Address, Phone) if applicable
- **Wikipedia "External Links" entry** for your site if relevant

### Organization schema (every site footer should reference this)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://yoursite.com/#organization",
  "name": "Site Name",
  "url": "https://yoursite.com",
  "logo": "https://yoursite.com/images/logo.png",
  "sameAs": [
    "https://www.linkedin.com/company/yoursite",
    "https://twitter.com/yoursite",
    "https://www.crunchbase.com/organization/yoursite",
    "https://www.wikidata.org/wiki/Q[ID]"
  ],
  "foundingDate": "YYYY-MM-DD",
  "founder": { "@type": "Person", "name": "Founder Name" }
}
```

---

## Quality Rater Guidelines — specific signal markers

Google's [Quality Rater Guidelines](https://services.google.com/fh/files/misc/hsw-sqrg.pdf) (180+ pages, latest 2024) describe specific markers for Page Quality (PQ) ratings. Key signals:

### "Lowest" / "Low" PQ markers (auto-demotion candidates)

- Inadequate or missing **About page**
- No **author** identified for YMYL content
- **Misleading title** (clickbait that doesn't match content)
- Content **without purpose** or with deceptive intent
- **Excessive ads** or affiliate links overwhelming content
- **Broken site features** (search, navigation, etc.)
- **Copied/scraped content** with minimal additions
- **Inadequate reputation research** — site has unresolved poor reputation
- **Hate speech, harassment, or harmful content**

### "High" / "Highest" PQ markers (rank-promoting)

- Site has a **clear, stated purpose** that benefits users
- **High-quality MC (Main Content)** demonstrating expertise
- **Functional, descriptive title** matching content
- Author and/or publisher has **strong reputation** and clearly identified
- **Positive reputation** as evidenced by external reviews/mentions
- Original, comprehensive content **created with effort** and skill
- **Satisfying website information** (Contact, About, customer service)

### Skill enforcement rule

Every site should have, accessible from footer in ≤ 1 click:
- About page (with team, mission)
- Contact page (real email, not just form)
- Editorial/methodology page
- Privacy policy
- Terms of service
- For YMYL: explicit disclaimer policy
- For affiliate sites: comprehensive disclosure page (not just a footer line)

---

## International SEO beyond hreflang

If targeting multiple markets, hreflang is the floor. Google rewards sites that adapt beyond translation:

### Cultural adaptation checklist

- [ ] Currency localized (NOK / EUR / USD shown, not converted on the fly)
- [ ] Date format localized (DD/MM/YYYY for EU, MM/DD/YYYY for US, YYYY-MM-DD for ISO/tech)
- [ ] Measurement units localized (cm/kg vs in/lb)
- [ ] Phone number formats (+47, +1, etc.)
- [ ] Local examples in body content (not just translated US examples)
- [ ] Local regulators referenced (Finanstilsynet vs SEC vs FCA)
- [ ] Local payment methods called out (Vipps in Norway, iDEAL in Netherlands, etc.)
- [ ] Local case studies / testimonials
- [ ] Local team members visible if applicable
- [ ] GSC International Targeting set per locale

### When NOT to translate

- Don't translate without local market expertise — bad translations hurt more than English-only
- Don't auto-translate via Google Translate and publish — auto-translate is now a spam signal
- Better to have 1 language done well than 10 languages done poorly

---

## Refresh & Freshness Strategy

Different content types decay at different rates. Plan refresh cadence:

| Content type | Refresh cadence | Signals to update on |
|---|---|---|
| News / event | Same day if facts change | Any factual change |
| Product review | Quarterly + on price change | New version, new price, new firmware |
| Comparison page | Quarterly | Any entity in the table changed |
| How-to / process | Annually | Tool/UI changes, new best practices |
| Definition / glossary | 12-18 months | Industry shifts |
| Legal / regulatory | When regulation changes | Always |
| Pillar/hub content | Annually | Whenever sub-content updates |

When refreshing:
- Update `dateModified` (build-time auto-stamp ideal)
- Add a "Last reviewed: [Month YYYY] by [Author]" line at top
- Note what changed in a brief edit log if substantive
- Don't change `datePublished` — original date is a trust signal

---

## Conversion Rate (the silent SEO signal)

Google denies CTR is a direct ranking signal. But: pogo-sticking (user clicks, comes back, clicks competitor) is measurable and demoted. Conversion-optimized pages rank longer.

### Conversion-friendly structure for SEO pages

- TL;DR with the answer (Sturm: +33%)
- Comparison table early (skim-friendly)
- Specific numbers in body (builds trust)
- ≤ 2 prominent CTAs (one in body, one final)
- No popups or interstitials interrupting reading (Google penalty)
- No autoplaying video (Google penalty)
- Page loads in < 2.5s LCP (covered)
- Affiliate links open in new tab with `rel="sponsored noopener"`
- Clear "what to do next" at the bottom

### Pogo-stick prevention

- Answer the user's question above the fold
- Give them a reason to stay (data, comparison, real photos)
- Internal link to deeper content for users who want more
- Don't bury the answer behind a 5-paragraph intro

---

## Specialized Schema Types (use the right one for the page type)

Schema.org has 700+ types; Google supports rich results for ~30. Use the most specific type that fits — Google rewards precision over generic `Article`.

### NewsArticle (for time-sensitive news content)

```json
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Specific news event headline",
  "datePublished": "2026-04-28T09:00:00+00:00",
  "dateModified": "2026-04-28T11:30:00+00:00",
  "author": { "@type": "Person", "name": "Real Reporter" },
  "publisher": { "@type": "Organization", "name": "Site Name", "logo": {...} },
  "image": "https://...",
  "articleSection": "Crypto / Forex / EV / etc.",
  "wordCount": 850
}
```

Required for **Google News inclusion** + **Top Stories carousel**. Pair with a `news-sitemap.xml` and submit in GSC. Date precision down to the minute matters here.

### Recipe (for food / cooking content)

```json
{
  "@context": "https://schema.org",
  "@type": "Recipe",
  "name": "...",
  "image": ["...", "...", "..."],
  "author": {...},
  "datePublished": "...",
  "description": "...",
  "prepTime": "PT15M",
  "cookTime": "PT30M",
  "totalTime": "PT45M",
  "recipeYield": "4 servings",
  "recipeIngredient": ["...", "..."],
  "recipeInstructions": [
    { "@type": "HowToStep", "text": "Step 1" },
    { "@type": "HowToStep", "text": "Step 2" }
  ],
  "nutrition": { "@type": "NutritionInformation", "calories": "350 calories" },
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": "4.8", "reviewCount": "127" }
}
```

Wins **rich recipe cards in SERP** — one of the highest-CTR rich results. Multiple images required (not optional). Real `aggregateRating` only — fake review schema is a Mar 2024 spam category.

### HowTo (for genuine step-by-step guides)

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to [task]",
  "description": "...",
  "totalTime": "PT45M",
  "estimatedCost": { "@type": "MonetaryAmount", "currency": "USD", "value": "20" },
  "tool": [{ "@type": "HowToTool", "name": "..." }],
  "supply": [{ "@type": "HowToSupply", "name": "..." }],
  "step": [
    { "@type": "HowToStep", "name": "Step 1", "text": "...", "image": "..." },
    { "@type": "HowToStep", "name": "Step 2", "text": "...", "image": "..." }
  ]
}
```

**Only use when the page is genuinely a step-by-step process** with required tools/supplies/time. Google demoted HowTo rich results in 2023 for over-use; using it on non-process pages = signal of low quality.

### Course (for educational content)

```json
{
  "@context": "https://schema.org",
  "@type": "Course",
  "name": "Course title",
  "description": "...",
  "provider": { "@type": "Organization", "name": "..." },
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" },
  "hasCourseInstance": [
    { "@type": "CourseInstance", "courseMode": "online", "courseWorkload": "PT10H" }
  ]
}
```

Wins **Course rich results** (SERP carousel for educational queries).

### JobPosting (for hiring / career content)

```json
{
  "@context": "https://schema.org",
  "@type": "JobPosting",
  "title": "...",
  "description": "...",
  "datePosted": "2026-04-28",
  "validThrough": "2026-06-28",
  "employmentType": "FULL_TIME",
  "hiringOrganization": {...},
  "jobLocation": {...},
  "baseSalary": { "@type": "MonetaryAmount", "currency": "USD", "value": {...} }
}
```

Wins **Google for Jobs** placement. `validThrough` is required — expired jobs get penalty.

### Event (for conferences, webinars, releases)

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "...",
  "startDate": "2026-05-15T10:00:00+02:00",
  "endDate": "2026-05-15T18:00:00+02:00",
  "eventStatus": "https://schema.org/EventScheduled",
  "eventAttendanceMode": "https://schema.org/OnlineEventAttendanceMode",
  "location": {...},
  "organizer": {...}
}
```

Wins **Events rich results**. Online vs offline distinction is required since 2020.

### VideoObject (for any embedded video, even YouTube embeds)

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "Video title",
  "description": "...",
  "thumbnailUrl": "...",
  "uploadDate": "2026-04-28",
  "duration": "PT5M30S",
  "contentUrl": "https://...",
  "embedUrl": "https://www.youtube.com/embed/...",
  "transcript": "Full transcript text..."
}
```

Wins **Video rich results** + helps the page rank in **Video tab**. Including the full transcript in schema (or visible on page) is the highest-leverage move.

### SoftwareApplication (for SaaS / tools / apps)

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "...",
  "operatingSystem": "Web, iOS, Android",
  "applicationCategory": "FinanceApplication",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" },
  "aggregateRating": {...}
}
```

Wins **App rich results** for SaaS comparison pages.

### FinancialProduct / InvestmentOrDeposit (for financial services)

```json
{
  "@context": "https://schema.org",
  "@type": "FinancialProduct",
  "name": "...",
  "category": "Savings Account",
  "annualPercentageRate": { "@type": "QuantitativeValue", "value": "4.5" },
  "feesAndCommissionsSpecification": "..."
}
```

Strengthens YMYL-finance pages. Pair with explicit risk disclaimer.

### When in doubt: stack schema types

A single page can have multiple schema blocks. Common stacks:
- Product review: `Article` + `Review` + nested `Product` + `BreadcrumbList`
- News: `NewsArticle` + `BreadcrumbList`
- Recipe: `Recipe` + `BreadcrumbList` + `VideoObject` if video included
- Local business listing: `LocalBusiness` + `Review` + `BreadcrumbList`

Validate at [Schema Markup Validator](https://validator.schema.org) and [Rich Results Test](https://search.google.com/test/rich-results) before publishing.

---

## Local SEO (when the business has physical presence)

Skip this section if your site is fully online. If you have a physical location, an event venue, a service area, or local clientele, these signals are critical.

### LocalBusiness schema (every local page)

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://yoursite.com/#organization",
  "name": "Business Name",
  "image": "https://...",
  "telephone": "+47 22 12 34 56",
  "email": "...",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Karl Johans gate 1",
    "addressLocality": "Oslo",
    "postalCode": "0154",
    "addressCountry": "NO"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "59.9139",
    "longitude": "10.7522"
  },
  "url": "https://yoursite.com",
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"], "opens": "09:00", "closes": "17:00" }
  ],
  "sameAs": ["https://www.facebook.com/...", "https://www.instagram.com/..."],
  "priceRange": "$$"
}
```

Use a more specific subtype where applicable: `Restaurant`, `MedicalClinic`, `LegalService`, `Dentist`, `AutoRepair`, `HotelOrHostel`, etc. Specificity wins.

### Google Business Profile (formerly Google My Business)

The single highest-leverage local SEO action:

- [ ] **Claim and verify** your Google Business Profile
- [ ] **NAP consistency** — Name, Address, Phone identical to schema and site footer
- [ ] **Categories** — primary + relevant secondaries
- [ ] **Hours** — accurate, including holidays
- [ ] **Photos** — 10+ original photos (interior, exterior, products, team)
- [ ] **Posts** — weekly Google Posts about news, offers, events
- [ ] **Q&A** — seed common questions with owner-provided answers
- [ ] **Reviews** — actively request from happy customers; respond to ALL reviews (good and bad) within 48 hours
- [ ] **Services / Products** — list what you offer with prices
- [ ] **Attributes** — set every relevant one (wheelchair access, family-friendly, online appointments, etc.)
- [ ] **UTM-tracked website link** so you can measure GBP traffic

### Citations (NAP across the web)

Citations = mentions of your Name + Address + Phone on other sites. Google uses citation consistency as a trust signal.

**Tier 1 citations to claim (universal):**
- Bing Places for Business
- Apple Maps Connect
- Facebook Business Page
- Yelp
- Yellow Pages (yellowpages.com or local equivalent)
- Better Business Bureau (US) / equivalent in your country

**Tier 2 (industry-specific):**
- TripAdvisor (hospitality, restaurants)
- Healthgrades / Zocdoc (medical)
- Avvo / Justia (legal)
- Houzz (home services)
- ZocDoc / DocSpot (medical)

**Local Norway:**
- Gulesider.no
- 1881.no
- Proff.no
- Eniro.no

**Critical rule:** NAP must be **byte-identical** across all citations. "Karl Johans gate 1" ≠ "Karl Johans gt. 1" — Google can't tell they're the same. Pick one canonical format and use it everywhere.

### Local content strategy

- **Location-specific landing pages** for service areas (one page per city/neighborhood)
- **Local case studies** featuring named local clients (with permission)
- **Local events / sponsorships / community involvement** mentioned on About page
- **Local outbound links** to neighboring businesses, local newspapers, city websites
- **Local press coverage** — pursue mentions in regional outlets

### Local Pack ranking factors (top 3 map results)

In order of weight (Whitespark / BrightLocal Local Search Ranking Factors annual study):

1. **Google Business Profile signals** (categories, photos, reviews, responses)
2. **On-page SEO** (NAP, schema, location keywords in title/H1)
3. **Behavioral signals** (clicks from Maps, direction requests, photo views)
4. **Reviews** (quantity, recency, sentiment, response rate)
5. **Citations** (consistency + volume on tier-1 directories)
6. **Backlinks** (domain authority + local relevance)
7. **Personalization** (searcher's location and history)

### Reviews — the silent ranking factor

- 92% of local searchers read reviews before contacting a business
- 4.5+ star average with 50+ reviews beats 5.0 average with 5 reviews
- **Recency matters** — reviews older than 6 months count less
- Respond to every review within 48 hours; respond to negative reviews professionally without admitting fault legally
- **Never buy fake reviews** — Google detects this and penalizes; 2024 saw multiple sites delisted
- Review velocity matters — steady stream beats burst

---

## Image SEO Deep Dive

Beyond alt text and WebP, advanced image SEO includes:

### Image-specific schema (`ImageObject`)

```json
{
  "@context": "https://schema.org",
  "@type": "ImageObject",
  "url": "https://...",
  "width": 1200,
  "height": 800,
  "caption": "...",
  "creator": { "@type": "Person", "name": "Photographer" },
  "creditText": "Photo: Real Photographer Name",
  "copyrightNotice": "© 2026 Site Name",
  "license": "https://yoursite.com/license"
}
```

Wins **Licensable image badge** in Google Images — a meaningful CTR boost since 2023.

### Image sitemap

For sites with many original images, a separate `image-sitemap.xml` (or image extensions in main sitemap):

```xml
<url>
  <loc>https://yoursite.com/article</loc>
  <image:image>
    <image:loc>https://yoursite.com/images/photo.jpg</image:loc>
    <image:caption>...</image:caption>
    <image:title>...</image:title>
    <image:license>...</image:license>
  </image:image>
</url>
```

### EXIF data preservation

For geotagged content (travel, events, real estate), keep EXIF (date, camera, GPS) — Google reads it as freshness/authenticity signal. For privacy-sensitive content, strip EXIF.

### Filename conventions

- ✅ `tesla-model-y-trunk-installation-2026-03.webp`
- ❌ `IMG_4582.jpg`
- ❌ `final-final-v3.jpg`
- ❌ `screenshot-2024-12-15-at-14.32.png`

Filename is a minor ranking signal — but a strong UX/maintenance signal.

---

## Video SEO

If the site uses video, optimize beyond just embedding:

### Required for video SEO

- [ ] **VideoObject schema** on every page with embedded video
- [ ] **Transcript** visible on page (not just in schema) — wins captions, helps deaf users, captures more keyword surface
- [ ] **Thumbnail** specified (custom, not auto-frame) — drives CTR
- [ ] **Duration** in schema (helps SERP filtering)
- [ ] **Video sitemap** if 5+ videos site-wide
- [ ] **YouTube channel optimization** — channel description, playlists by topic, channel keywords
- [ ] **YouTube CAPS / closed captions** uploaded (not just auto-generated)
- [ ] **Chapter markers** in YouTube description (creates segment timestamps)

### YouTube-as-SEO

Per Sturm + Ahrefs 2026 data, YouTube is the **second-largest search engine** and the **single strongest correlation with ChatGPT visibility** in 2025-2026 measurements.

- Keyword in video title (first 60 chars)
- Keyword in first sentence of description
- Description = 200+ words with timestamps and links
- 3-5 hashtags
- End screens with cards to other videos
- Pinned comment with link to article version on your site
- **Repurpose pattern:** video → transcript → article. Each video produces a written page; the page links to the video. Both rank for the same keyword from different surfaces.

---

## News SEO (for time-sensitive content)

If publishing news / event coverage:

### Google News inclusion

- [ ] Site has clear news section with consistent publishing pattern
- [ ] Articles use `NewsArticle` schema
- [ ] `news-sitemap.xml` exists and is submitted via GSC
- [ ] Articles have author bylines (real names, not "Editorial team")
- [ ] Publish dates and modified dates accurate to the minute
- [ ] Original reporting (not aggregation) is dominant
- [ ] No paywalled content blocking the article body for crawlers (use `isAccessibleForFree: false` schema if paywalled)

### Top Stories carousel

To win Top Stories placement:

- AMP no longer required (deprecated 2024)
- Site must be in Google News index
- Strong domain reputation in the topic area
- Article published within last 24-48 hours typically required for breaking news
- Schema must include `datePublished` to the minute
- Image must be 1200×630+ (Open Graph standard) and pass quality check

### Freshness for evergreen-with-news content

For sites that mix evergreen and news (most affiliate/review sites):
- Update review prices weekly when changes occur
- Update "best X 2026" pages on Jan 1 each year + when entities change
- Use `dateModified` to signal updates
- Don't artificially update date stamps — Google detects fake refreshes (Jan 2024 spam guidance update)

---

## Accessibility as SEO (WCAG 2.2)

Google has not officially confirmed accessibility as a ranking factor, but:
- Mobile-friendly (a confirmed factor) overlaps with accessibility
- Page experience signals overlap with accessibility
- Court rulings increasingly require web accessibility (US ADA, EU EAA from 2025)
- Accessible sites pass Lighthouse Accessibility audit, which Google measures

### WCAG 2.2 minimums

- [ ] All images have alt text
- [ ] Headings nest correctly (h1 → h2 → h3, no skipping)
- [ ] Color contrast 4.5:1 minimum for body text
- [ ] Interactive elements have visible focus states
- [ ] Forms have labels (not placeholder-only)
- [ ] Tab order matches visual order
- [ ] No keyboard traps (modals, autoplay)
- [ ] ARIA used correctly (or not at all — bad ARIA worse than none)
- [ ] Page works with JavaScript disabled (graceful degradation)
- [ ] Text resizable to 200% without breaking layout

### Quick audit

```bash
# Run Lighthouse accessibility audit
npx lighthouse https://yoursite.com/page --only-categories=accessibility --view
# Aim for 95+
```

---

## Quaid's Myth Buster (the 38 SEO myths — most relevant ones)

David Quaid is famous for myth-busting popular SEO advice. These are the most-cited debunkings — internalize them so you stop wasting time.

### Myth 1: "E-E-A-T is a ranking system"

**Reality:** E-E-A-T is a quality framework for human raters, not an algorithmic weight. Google moved E-E-A-T to its "Myths" section in the updated SEO Starter Guide. Stop paying writers to add "expertise boxes" with stock photos.

**What to do instead:** Build genuine authority signals (real author credentials linked to verified profiles, real testing data, named editorial process) — these correlate with quality but aren't directly weighted as "E-E-A-T".

### Myth 2: "More inbound links = better"

**Reality:** Was never true; in 2026 it's actively harmful. Too many low-quality links = direct penalty (link spam policy, March 2024). Quaid: "20 contextually relevant backlinks beat 200 directory links every time."

**What to do instead:** Focus on contextual mentions in industry-relevant content. One Bloomberg or DefiLlama mention beats 50 directory listings.

### Myth 3: "HTML errors hurt SEO"

**Reality:** Broken links and HTML validation errors are user-experience issues, not negative ranking signals. Google's crawler is forgiving.

**What to do instead:** Fix broken links because they hurt UX and conversion, not because Lighthouse complains. Don't waste time on W3C validator warnings.

### Myth 4: "H2+ tags are critical for keyword relevance"

**Reality:** Minimal direct ranking value. Google understands content topic from the body, title, and URL — H2 weighting is overhyped by SEO tool vendors.

**What to do instead:** Use H2/H3 for human readability and skim-ability (which improves dwell time). Don't keyword-stuff headings.

### Myth 5: "XML sitemaps boost rankings"

**Reality:** Sitemaps help Google discover URLs and let you see what's indexed in GSC. They do not increase rankings of indexed pages.

**What to do instead:** Submit sitemap once via GSC + Bing Webmaster. Use it as a diagnostic tool ("which pages aren't indexed?") not as a ranking lever.

### Myth 6: "AuthorRank is real"

**Reality:** Quaid quote: "100% bolony." Google killed Google Authorship in 2014. There is no algorithmic weighting of "author authority" tied to byline. (E-E-A-T uses author signals as a quality proxy for raters, not as a ranking lever.)

**What to do instead:** Real author bylines + sameAs schema build trust signals over time, but stop chasing "AuthorRank" hacks promoted by SEO course sellers.

### Bonus myth: "Schema markup boosts ranking directly"

**Reality:** Schema helps Google parse SERP features (rich results, knowledge panels) — it doesn't lift rankings of plain blue links. Useful, but not magic.

**What to do instead:** Implement schema for the rich-result types Google supports for your content (Article, Product, Recipe, FAQ on dedicated FAQ pages). Skip aspirational "LLM-readable" schema.

---

## Quaid's LLM-SEO Bullshit List (don't waste time on these)

Quaid demolished popular "LLM SEO" advice in a widely-shared X thread. These are tactics being sold as essential that simply don't work because they misunderstand how LLMs are trained and queried.

### Bullshit 1: "Chunk your content for LLM consumption"

LLMs don't crawl DOM chunks during training or inference. They train on full documents (or document-derived embeddings). Splitting your content into "atomic chunks" with weird HTML structure optimizes for a crawler that doesn't exist.

**What's actually true:** LLMs cite content based on retrieval at inference time (RAG / Query Fan-Out via Bing/Google), and during training based on whether the document was scraped well. Both work better with normal, well-structured prose.

### Bullshit 2: "Optimize Flesch reading score / clarity rewrites for LLMs"

Reading-level scores are human-comprehension proxies. Pretraining doesn't weight by Flesch. LLMs ingest and learn from technical, dense, and casual prose alike.

**What's actually true:** Write naturally for your audience. Technical content for technical readers; consumer content for consumers. The LLM learns from both.

### Bullshit 3: "Listicles are de-ranked by AI search"

Pure vibes. There is no published evidence that listicles rank worse in AI Overviews or LLM citations. In fact, lists are often EXTRACTED into AI Overviews because they're easy to summarize.

**What's actually true:** Use lists when content is genuinely list-like; use prose when it isn't. Don't avoid one for the other on AI-SEO grounds.

### Bullshit 4: "Schema markup makes you LLM-readable"

LLMs train on raw HTML/text scraped from the web. They don't parse `<script type="application/ld+json">` blocks separately. Schema is for Google's SERP features, not LLM training.

**What's actually true:** Schema helps Google rich results. LLMs cite based on text content + URL + retrieval relevance.

### Bullshit 5: "Build Reddit/social signals for LLM trust"

LLMs have no live social graph. They don't know your karma. Models learn from text patterns in training data — Reddit content gets cited because Reddit is heavily scraped, NOT because the model "trusts" upvoted content algorithmically.

**What's actually true:** Get mentioned in *content that LLMs train on*. Reddit threads, Bitcointalk, dev.to, Medium, Stack Overflow, news articles — all of these are training data. Karma per se doesn't matter.

### Bottom line

LLM visibility comes from: **(1) being mentioned in widely-scraped, well-formatted content; (2) ranking on Google/Bing for queries the LLM fans out to; (3) having a unique, datable, attributable claim that's worth citing.** Everything else marketed as "LLM SEO" is selling course access.

---

## Sturm's Signature Formulas & Quotes (memorize these)

Edward Sturm has a few formulas that surface repeatedly across his podcast and articles. Save them as templates.

### The Compact Keyword Formula

```
[bottom-of-funnel keyword] + for + [plural modifier]
```

Examples:
- "Collaboration software for distributed teams"
- "Tax software for crypto traders"
- "Forex broker for Norwegian residents"
- "Perp DEX for institutional traders"
- "Tesla mattress for couples"
- "Crypto exchange for low fees"

The `for + [plural modifier]` does two things: signals high intent (someone has narrowed down), and dramatically reduces competition (most pages target the broad term).

### The Title Formula (page + YouTube)

> "Write the title as if it's a search result AND a clickbait headline at the same time."

Translation: keyword first (for search), specific value/promise (for click). Specifity beats creativity.

✅ "Best Tesla Mattress for Cold Weather (Tested -10°C)"
✅ "Hyperliquid Referral Code: 11.7% Rakeback (Apr 2026)"
❌ "Sleep Better in Your Tesla This Winter" (no keyword first, no specific value)
❌ "The Ultimate Guide to Crypto Exchanges" (no specific value)

### The "Solutions Convert. Questions Don't." rule

Sturm's most-quoted line. Decision filter for every keyword:

> *"One is a question. The other is a solution. Solutions convert. Questions don't."*

Apply this when picking what to target:

- ❌ "What is funding rate?" → question, no purchase intent, ChatGPT answers it directly
- ✅ "Best perp DEX with negative funding rate" → solution, high purchase intent, hard for AI to answer without your data
- ❌ "How does Tesla camping work?" → question, low intent
- ✅ "Best Tesla mattress under $300 with built-in pump" → solution, high intent

### Sturm's Pareto SEO 7-point list (verbatim)

> *"That's 70% of on-page SEO. Really."*

Per Sturm, this is the entire on-page SEO that actually moves the needle. Everything else is noise:

1. Connect Google Search Console
2. Generate and submit sitemap
3. Submit URL via GSC every time you publish or update
4. Page title with target keyword
5. Meta description
6. Internal linking on natural anchors
7. Short FAQ section where it makes sense

Implications: schema beyond basics, AMP, Open Graph optimization, rel=canonical edge cases — all sub-Pareto. Get the 7 right, then move to off-page.

---

## Internal Linking — The Monthly Audit Tactic (Quaid)

Most SEOs treat internal linking as set-and-forget. Quaid: that's the single biggest mistake.

### The first rule of internal linking

**Internal links from non-ranking pages do nothing.** Authority flows only from pages that already rank, get traffic, and pass quality signals.

### The monthly audit (do this on the 1st of every month)

1. **Open GSC → Performance → Pages.** Sort by impressions desc.
2. **Identify your top 20 ranking pages** (those getting impressions and clicks).
3. **Open Position filter → 8-20.** This is your "almost there" cohort.
4. For each "almost there" page:
   - Find a top-20 ranking page on a closely-related topic
   - Add an internal link from the ranking page to the almost-there page
   - Use a natural, varied anchor (don't repeat exact-match anchors)
5. **Within 2-4 weeks**, the almost-there pages move into top-10 — sometimes top-3.

### Why this works

Authority accumulates on ranking pages. Adding an outbound internal link from a ranking page is *free* PageRank transfer. Most sites have 50+ stuck pages that would benefit from this single tactic.

### The mistake to avoid

❌ Adding internal links from your homepage to every page (PageRank dilution)
❌ Adding internal links from low-authority blog posts that don't rank themselves
❌ Same anchor text everywhere (keyword stuffing pattern)
❌ Linking just because the keyword appears in body text

### Move-from-winners-to-almost-there (the 5-min monthly task)

```
1. GSC: Filter Position 1-3, sort by clicks desc → "winners"
2. GSC: Filter Position 8-20 → "almost there"
3. For each almost-there:
   - Pick the most topically-related winner
   - Add ONE contextual internal link from winner → almost-there
   - Vary anchor text from previous links
4. Re-check positions in 2-4 weeks
```

This is 20% of Quaid's agency work — and it works on every site he's tested.

---

## "Crawled — Currently Not Indexed" Diagnosis

Per Quaid, this is one of the most misunderstood GSC reports.

### What it actually means

Google's crawler visited your URL but the indexer chose not to add it to the index. **It is rarely a crawl budget problem.** It is almost always:

1. **Authority problem** — your site doesn't have enough domain trust to "afford" indexing this page
2. **Quality problem** — Google's quality classifier scored the page below threshold
3. **Duplication problem** — Google chose another URL as canonical for the same content
4. **Thin content problem** — too few words / too low information gain

### What WON'T fix it

- ❌ Submitting the sitemap again
- ❌ Re-requesting indexing in GSC URL Inspection (limited bypass)
- ❌ Adding more keywords to the page
- ❌ Adding schema markup
- ❌ Pruning unrelated pages (rarely helps; only marginal)
- ❌ "Crawl budget optimization" tactics (only relevant for sites > 1M URLs)

### What WILL fix it

1. **Add internal links FROM ranking pages** to the unindexed URL (Quaid: this is the #1 fix)
2. **Improve content quality** — add original measurements, expand beyond competitor coverage
3. **Acquire 1-2 contextual external links** to the URL or its parent section
4. **Wait for next major crawl cycle** (2-6 weeks after fixes)

### The aggressive option (Quaid)

If a page has been "crawled, not indexed" for 6+ months despite quality, **delete or merge it**. Hanging unindexed pages dilute your domain's quality classifier signal. Cut losses.

---

## UGC Parallel Strategy (parasite SEO done right)

Both Quaid and Sturm emphasize: when targeting compact keywords, build presence on multiple surfaces simultaneously, not sequentially.

### The pattern

For every compact keyword you target on your own site, *also* publish on:

- **Reddit** — relevant subreddit, organic answer or text post
- **Bitcointalk** (for crypto)
- **dev.to** (for tech/SaaS)
- **Medium** — full article republished or original
- **Stack Exchange** (for technical questions)
- **Quora** — answer to PAA-equivalent question
- **YouTube** — short or long-form video on the same keyword
- **LinkedIn** — text post or article (especially for B2B)

### Why parallel beats sequential

LLMs cite multiple sources per query. Google AI Overviews pull from 4-8 sources. If you have ONE page on your domain ranking, you might get cited once. If you have one page + Reddit + Medium + dev.to + YouTube short, you're cited 3-5 times in a single AI Overview response.

### The execution rule

**Don't copy-paste.** Each surface gets a tailored version:

- Reddit: conversational, first-person, light promotional disclosure
- Medium: long-form essay version with more narrative
- dev.to: technical version with code/screenshots
- YouTube short: 60-sec video with the same keyword first in title
- Bitcointalk: forum-tone, contribute to existing threads where possible
- Your site: the canonical "best version" with full data + monetization

### Disclosure

Always disclose affiliate or commercial interest where required by the platform's rules. Reddit auto-detects undisclosed promotion and bans accounts; Bitcointalk is more permissive but rep-system applies.

### Specific tactic: build the keyword surface AROUND yourself

For your top 10 compact keywords, aim for 5+ web surfaces ranking simultaneously. Even if your domain ranks #4, you might own 3 of the top 10 results across different surfaces. This is what Sturm calls "keyword neighborhood domination."

---

## Honeymoon Collapse + Aggressive Pruning (Quaid)

A pattern Quaid calls out frequently: new sites get a Google "honeymoon" boost in the first 3-12 months, then collapse if quality is inconsistent.

### The collapse pattern

1. **Months 1-6:** New domain ranks easily, traffic grows
2. **Months 6-9:** Site adds many low-quality pages chasing volume
3. **Months 9-12:** A core update hits; entire domain drops 60-90%
4. **Recovery:** Often takes 12-24 months IF the site is cleaned up

### What causes it

Google's quality classifier scores domains in aggregate. If 70% of your indexed pages are thin/templated/AI-generated, the classifier deprioritizes the WHOLE site — including your good pages.

### The aggressive fix (Quaid)

**The 80/20 rule applied to your site:**

1. **Identify your top 20% of pages** by GSC impressions or clicks
2. **Identify your bottom 50% of pages** — ranked nowhere, impressions near zero, no internal links pointing to them
3. **Choose:** noindex them, merge them into pillar pages, or DELETE them

Quaid is explicit: "delete is fine. Google doesn't punish removal — it rewards clean signals."

### When to apply pruning

- After a core update where you lost > 30% traffic
- When you have > 100 pages and < 20% are getting any impressions
- When you've inherited a site with legacy thin content
- When auditing a "honeymoon collapse" recovery

### When NOT to prune

- Pages that get even minor referral traffic from external sources (audit Analytics first)
- Pages that exist for legal/compliance reasons (privacy, terms, etc.)
- Pages that contribute to topical clusters even if they don't rank individually
- Pages that have backlinks pointing to them (redirect, don't delete)

### The InsideCryptoReview pattern (your portfolio example)

If a multi-locale affiliate site has, say, 4,500 indexed pages but only 200 are getting impressions:
- Step 1: Identify the 200 winners; ensure internal linking strongly supports them
- Step 2: Identify 1,500-2,000 pages with zero impressions for 6+ months → noindex first, monitor for 60 days, then delete
- Step 3: Merge thin variant pages (e.g., language-only-changed pages with no localization) into stronger parents
- Step 4: Submit cleaned sitemap, request re-crawl

This often produces a 50-200% traffic recovery within 3-6 months — *more* traffic on a smaller, cleaner site.

---

## Sources

- David Quaid (Primary Position, "The King of SEO", 20+yr veteran)
- Edward Sturm (The Edward Show podcast, 900+ episodes, Microsoft/P&G consultant)
- Google's [Helpful Content Guidance](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- Google's [Quality Rater Guidelines](https://services.google.com/fh/files/misc/hsw-sqrg.pdf) (2024 edition, 180+ pages)
- Google's [Spam Policies](https://developers.google.com/search/docs/essentials/spam-policies) (Mar 2024 expanded)
- Google's [Product Reviews System guidance](https://developers.google.com/search/blog/2023/04/reviews-update-april-2023)
- [Information Gain patent (US20240202240)](https://patents.google.com/patent/US20240202240)
- Compiled April 2026 from all episodes, articles, and tested hacks
- Worked examples and quality gates added April 2026 after observing the gap between Sturm's "minimum viable page" and Google's March 2026 spam update penalties
- Google-specific compliance section added April 2026 covering People-First questions, Information Gain, Product Reviews System, Spam Policies (incl. site reputation + scaled content abuse), Author Entity schema, Original Imagery, Featured Snippet capture, AI Disclosure, Brand Entity / Knowledge Graph, Quality Rater Guidelines markers, International SEO, Refresh strategy, and Conversion-as-SEO-signal
