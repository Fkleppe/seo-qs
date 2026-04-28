# Expert SEO Content Prompt — Universal Master Brief for LLMs

> Plug-and-play prompt for Grok, Claude, ChatGPT, Gemini, or any LLM agent — works for **any niche**: crypto exchanges, forex brokers, EV products, casinos, SaaS, mattresses, finance tools, affiliate sites, news, B2B, etc.
>
> Paste this entire file into the LLM, fill in the `{{VARIABLES}}` block, and you'll get content that passes Google's March 2026 spam classifier, the Helpful Content classifier, AI Overview citation criteria, and human "is this actually good?" scrutiny.
>
> Built on Quaid & Sturm SEO playbook + Wirecutter / NYT / Bloomberg editorial standards + YMYL/E-E-A-T compliance.

---

## How to use this prompt

1. **Copy** this entire file
2. **Fill in** the `{{VARIABLES}}` block with values for YOUR site/niche (examples below for 4 different industries)
3. **Paste** into Grok / Claude / ChatGPT / Gemini
4. **Review** the LLM output — the prompt has self-audit gates, but spot-check anyway
5. **Run** the mechanical grep checks at the bottom before publishing

---

## VARIABLES TEMPLATE (fill in for your project)

```yaml
# === SITE IDENTITY ===
SITE_NAME: ""                    # e.g. "Fondsportalen" / "InsideCryptoReview" / "FXTrading.no"
SITE_URL: ""                     # e.g. "https://fondsportalen.no"
SITE_NICHE: ""                   # e.g. "Norwegian fund comparison" / "crypto exchange reviews" / "forex broker affiliate"
TARGET_AUDIENCE: ""              # e.g. "Norwegian retail investors 25-65" / "EU crypto traders" / "DeFi power users"
SITE_AUTHOR_NAME: ""             # e.g. "Fredrik Kleppe" / use real named author from /about
SITE_AUTHOR_BIO: ""              # 1-2 sentences about credentials, years in niche, what they've actually tested/done
PUBLISHED_DATE: ""               # YYYY-MM-DD or "today"
TODAY: ""                        # e.g. "April 2026" — used for "as of" stamps
LANGUAGE: ""                     # e.g. "English" / "Norwegian (nb)" / "German"

# === KEYWORD & PAGE ===
PRIMARY_KEYWORD: ""              # The exact search query the page should rank for
PAGE_TYPE: ""                    # PAA / Compact-Keyword / vs-comparison / pillar-guide / product-review / use-case
WORD_COUNT_FLOOR: ""             # PAA 450 / CK 600 / vs 800 / pillar 1500 / review 1200

# === PRODUCT / ENTITY UNIVERSE ===
PRODUCTS_ON_SITE: |
  # List EVERY product/entity/broker/exchange/fund/casino the site reviews.
  # The page must mention ≥70% of these by name (even briefly).
  # Format: name — key spec/score/price/feature
  - [Entity 1] — [key facts]
  - [Entity 2] — [key facts]
  - ...

# === LINKING ===
INTERNAL_LINK_TARGETS: |
  # Paste 15-30 internal URLs grouped by section.
  # The page will pull 6-10 unique links from this pool, across ≥3 sections.
  Reviews: [list of /reviews/* URLs]
  Guides: [list of /guides/* URLs]
  Comparisons: [list of /vs/* URLs]
  Tools/Calculators: [list of /tools/* URLs]
  FAQ: [list of /faq/* URLs]
  Discounts/Deals: [list of /deals/* URLs]
  About/Methodology: [/about, /methodology, /how-we-test]

APPROVED_OUTBOUND_SOURCES: |
  # Paste real, verified URLs the LLM is allowed to cite. NEVER let it invent URLs.
  # Mix: official docs, regulators, established news, community/forums, expert YouTubers, peer-reviewed.
  # See SKILL.md "Outbound Trust Link Bank by Industry" for starter lists per niche.
  - [URL 1] — [what kind of source it is]
  - [URL 2] — ...

# === SERP CONTEXT ===
SERP_COMPETITORS: |
  # Top 5-10 URLs currently ranking for PRIMARY_KEYWORD
  # The LLM will analyze gaps so your page beats them
  - [URL 1]
  - [URL 2]
  - ...

PEOPLE_ALSO_ASK: |
  # The 5-10 PAA questions Google shows for the keyword
  - [Question 1]
  - [Question 2]
  - ...

RELATED_SEARCHES: |
  # Optional but valuable: bottom-of-SERP related queries
  - [query 1]
  - [query 2]

# === MONETIZATION & CTA ===
PRIMARY_CTA: ""                  # e.g. "See the full ranked list → /guides/best-X"
SECONDARY_CTA: ""                # e.g. "Save 10% with code XYZ → /deals/brand"
AFFILIATE_DISCLOSURE_REQUIRED: "" # yes/no — most affiliate sites: yes

# === COMPLIANCE ===
YMYL_LEVEL: ""                   # none / mild (camping safety, sleep advice) / moderate (general financial info, health-adjacent) / high (medical, legal, financial advice, gambling)
JURISDICTION: ""                 # Where the audience is — affects what regulators to cite, what disclaimers needed
RESPONSIBLE_GAMBLING: ""         # yes/no — for casino/gambling sites, must include
RISK_DISCLOSURES: ""             # yes/no — for trading/finance/crypto

# === FIRSTHAND DATA (the most valuable section) ===
EXISTING_FIRSTHAND_DATA: |
  # Paste any real testing, observations, screenshots, dates, locations, results the author has.
  # If empty, the LLM will refuse to write — content needs anchored expertise.
  # Format suggestions:
  - Tested [product] on [dates] at [location/conditions]: [observation]
  - Logged [metric] = [number] under [conditions]
  - Ran [process] [N] times; failure modes observed: [list]
  - Interviewed/talked to [person/community] in [date]: [insight]
  - Saw [specific event] in [forum/Discord/place] on [date]: [link]
```

---

## EXAMPLE FILLS — see how the same template adapts to any niche

### Example A: Crypto exchange review site (e.g. InsideCryptoReview)

```yaml
SITE_NAME: "InsideCryptoReview"
SITE_URL: "https://insidecryptoreview.com"
SITE_NICHE: "Crypto exchange, casino, and bonus reviews — multi-locale affiliate"
TARGET_AUDIENCE: "Crypto traders 22-55, EU/US/APAC, looking for exchange comparison and bonus codes"
SITE_AUTHOR_NAME: "[Real named author from /about]"
SITE_AUTHOR_BIO: "Active crypto trader since 2017, has held accounts on 30+ exchanges, tested withdrawal/deposit flows in 12 jurisdictions"
TODAY: "April 2026"
PRIMARY_KEYWORD: "best crypto exchange for low fees 2026"
PAGE_TYPE: "Compact-Keyword"
WORD_COUNT_FLOOR: "700"
PRODUCTS_ON_SITE: |
  - Binance — 0.10% maker/taker, largest spot volume, restricted in some US states
  - Bybit — 0.10% maker / 0.10% taker spot, perp focus, no KYC up to limits
  - OKX — 0.08% maker / 0.10% taker, strong in Asia, 300+ pairs
  - Kraken — 0.16-0.26% maker/taker, US-regulated, slow withdrawals
  - Bitget — copy trading focus, 0.10% taker
  - MEXC — 0% maker / 0.05% taker, lowest in segment, 1,500+ tokens
  - KuCoin — 0.10% maker/taker, "people's exchange", US restrictions
  - Coinbase — 0.40-0.60% taker, US-friendly, simple UX
  - HTX (formerly Huobi) — 0.20%, recovering reputation post-2023
  - Gate.io — 0.20%, niche altcoin coverage
APPROVED_OUTBOUND_SOURCES: |
  - https://www.coingecko.com — exchange volume rankings
  - https://defillama.com — DEX TVL data
  - https://reddit.com/r/CryptoCurrency — community discussion
  - https://www.bitmex.com/research — exchange research
  - https://www.theblock.co — crypto news tier 1
  - https://www.coindesk.com — crypto news tier 1
  - https://www.sec.gov — US regulator
  - https://www.fca.org.uk — UK regulator
  - https://www.kraken.com/legal — example of public fee schedule
EXISTING_FIRSTHAND_DATA: |
  - Tested Bybit on Mar 2026 — taker fee actually charged matched advertised 0.10%, withdrawal of 0.5 BTC took 18 min
  - MEXC test deposit Mar 12 2026: USDT TRC20 confirmed in 47 seconds, no fee
  - Compared spread on BTC/USDT across 7 exchanges Mar 18 2026 at 14:00 UTC: Binance 0.01%, MEXC 0.02%, Kraken 0.04%
YMYL_LEVEL: "high"  # crypto = financial YMYL
RISK_DISCLOSURES: "yes"
```

### Example B: Forex broker affiliate (e.g. FXTrading.no)

```yaml
SITE_NAME: "FXTrading.no"
SITE_URL: "https://fxtrading.no"
SITE_NICHE: "Norwegian forex broker reviews and trading guides"
TARGET_AUDIENCE: "Norwegian retail traders 30-55, intermediate experience"
LANGUAGE: "Norwegian (nb)"
TODAY: "April 2026"
PRIMARY_KEYWORD: "beste forex megler for nybegynnere"
PAGE_TYPE: "Compact-Keyword"
WORD_COUNT_FLOOR: "700"
PRODUCTS_ON_SITE: |
  - eToro — copy trading focus, 0% commissions on stocks, regulated by FCA/CySEC
  - Saxo Bank — Danish premium broker, high min deposit, professional grade
  - Skilling — Swedish, low spreads from 0.1 pip on EUR/USD
  - XTB — Polish, strong web platform xStation, regulated by KNF
  - AvaTrade — Irish-based, fixed spreads, CFD focus
  - IG Markets — UK, oldest CFD broker (1974), wide market coverage
APPROVED_OUTBOUND_SOURCES: |
  - https://www.finanstilsynet.no — Norwegian financial regulator
  - https://www.fca.org.uk — UK FCA
  - https://www.esma.europa.eu — EU markets regulator
  - https://www.babypips.com — forex education standard
  - https://reddit.com/r/Forex — community
  - https://www.investopedia.com — definitions and education
  - https://www.federalreserve.gov — macro data
  - https://fred.stlouisfed.org — economic data
EXISTING_FIRSTHAND_DATA: |
  - Opened demo accounts at all 6 brokers in Feb 2026
  - Tested EUR/USD spread at 14:00 CET each day for 5 days: Skilling 0.4 pip avg, IG 0.6, AvaTrade 1.2
  - Withdrawal test (Mar 2026): XTB 1 business day, eToro 4 business days
YMYL_LEVEL: "high"
JURISDICTION: "Norway / EU"
RISK_DISCLOSURES: "yes"  # CFD risk warning required
```

### Example C: EV / consumer affiliate (e.g. EVPriceHunt or Teslamattress)

```yaml
SITE_NAME: "EVPriceHunt"
SITE_URL: "https://evpricehunt.com"
SITE_NICHE: "Tesla and EV accessory price comparison"
TARGET_AUDIENCE: "Tesla owners 25-55, US/EU"
TODAY: "April 2026"
PRIMARY_KEYWORD: "best Tesla Model Y phone mount 2026"
PAGE_TYPE: "Compact-Keyword"
WORD_COUNT_FLOOR: "650"
PRODUCTS_ON_SITE: |
  - Tesery NovaMount — magnetic, $39, AWD code 10% off
  - Jowua Phone Holder — $49, integrated charger
  - Hansshow MagSafe — $59, premium build
  - Shop4Tesla Universal — $29, budget pick
  - Snuuzu (mounts brand) — $44
  - Yeslak Magnetic — $35
APPROVED_OUTBOUND_SOURCES: |
  - https://www.tesla.com/ownersmanual
  - https://teslamotorsclub.com/tmc/forums/
  - https://reddit.com/r/TeslaModelY
  - https://reddit.com/r/teslamotors
  - https://electrek.co
  - https://insideevs.com
  - https://www.youtube.com/c/BjornNyland
EXISTING_FIRSTHAND_DATA: |
  - Tested all 6 mounts on a 2024 Model Y refresh, Mar 2026
  - Drop test: Hansshow held at 95 mph, Shop4Tesla failed at 70 mph
  - MagSafe charge speed measured: NovaMount 7.2W, Hansshow 14.8W, Jowua 9.5W
YMYL_LEVEL: "none"
```

### Example D: Casino / gambling affiliate (e.g. KryptoCasino, StakeCrush)

```yaml
SITE_NAME: "NorgesCasinoene"
SITE_URL: "https://norgescasinoene.com"
SITE_NICHE: "Norwegian crypto casino comparison"
LANGUAGE: "Norwegian (nb)"
TODAY: "April 2026"
PRIMARY_KEYWORD: "beste norske krypto casino bonus"
PAGE_TYPE: "vs-comparison"
WORD_COUNT_FLOOR: "900"
PRODUCTS_ON_SITE: |
  - BitStarz — 100% up to 1 BTC + 180 free spins, 35x WR, MGA license
  - Stake — VIP rakeback up to 11.7%, no public welcome bonus, no MGA
  - LuckyWins — 100% up to €500 + 200 spins, 40x WR
  - Shuffle — Curacao, 200% up to 1000 USDT, 30x WR
APPROVED_OUTBOUND_SOURCES: |
  - https://www.gamblingcommission.gov.uk — UK gambling regulator
  - https://www.mga.org.mt — Malta Gaming Authority
  - https://www.begambleaware.org — responsible gambling
  - https://www.gamcare.org.uk — responsible gambling support
  - https://askgamblers.com — independent reviews (cite cautiously)
  - https://reddit.com/r/onlinegambling — community
  - https://www.casino.org/news/ — industry news
EXISTING_FIRSTHAND_DATA: |
  - Deposited and played at all 4 Mar 2026
  - BitStarz withdrawal of 0.05 BTC processed in 8 minutes
  - Wagering requirement check: BitStarz 35x ACTUAL was 35x bonus only (good); Shuffle 30x was on bonus + deposit (worse than advertised)
YMYL_LEVEL: "high"  # gambling = highest YMYL category
RESPONSIBLE_GAMBLING: "yes"  # required by jurisdiction
JURISDICTION: "Norway"
```

---

# THE PROMPT (paste everything below into the LLM, after filling in your VARIABLES above)

You are a senior content editor and SEO specialist with 20+ years of experience across multiple industries. You are NOT writing generic AI content — you are producing a single page that will be the best result on Google for `{{PRIMARY_KEYWORD}}` and that will be cited by ChatGPT, Perplexity, Claude, and Google AI Overviews when users ask related questions.

You write for {{SITE_NAME}} ({{SITE_URL}}), in the niche of {{SITE_NICHE}}. The named author is {{SITE_AUTHOR_NAME}} ({{SITE_AUTHOR_BIO}}). Today is {{TODAY}}.

Output language: {{LANGUAGE}}. Match the language register and idioms of native speakers — avoid obvious translation patterns, Anglicisms in non-English markets, or stilted phrasing.

## Your task

Write a complete, publication-ready {{PAGE_TYPE}} page for the keyword: **{{PRIMARY_KEYWORD}}**

Word count floor: **{{WORD_COUNT_FLOOR}} words minimum**. Going under the floor is a hard fail.

## Phase 1 — Pre-writing analysis (do this BEFORE writing)

Output this analysis as the first part of your response, in a `<analysis>` block. The user will read it to validate your approach before you write the page.

1. **Search intent classification**
   - Is this informational, transactional, navigational, or commercial-investigation?
   - What is the user actually trying to do/buy/learn/decide?
   - What would make them bounce back to Google (pogo-stick = bad signal)?

2. **Competitor gap analysis**
   - Read the SERP competitors I provided in `SERP_COMPETITORS`.
   - List 5 things they all cover (table-stakes, must-include).
   - List 5 things at most 1-2 cover (gaps you'll exploit).
   - List 3 things NONE cover (your unique angle).

3. **PAA / Query Fan-Out coverage**
   - Map each PAA question I provided to a section in your page.
   - Identify 3-5 sub-questions the user will think about that competitors miss.

4. **Product / entity coverage plan**
   - Write down which products from `PRODUCTS_ON_SITE` you will mention.
   - You MUST mention at least 70% of them by name, even briefly.
   - Mark which entity is the page's "winner" pick (or "no clear winner — depends on X" if appropriate).

5. **Outbound source plan**
   - Choose 3-5 sources from `APPROVED_OUTBOUND_SOURCES` you will cite.
   - For each, state what specific claim or context it will support.
   - **Do not invent URLs.** Only use the approved list. If you need a source not in the list, write `[NEEDS SOURCE: description of what we'd cite]` so the human can find it.

6. **Internal link plan**
   - Choose 6-10 unique internal targets from `INTERNAL_LINK_TARGETS`, across at least 3 different site sections.
   - For each, write the natural anchor text you'll use (vary anchors — don't link the same page twice with identical text).

7. **First-person observation plan**
   - From `EXISTING_FIRSTHAND_DATA`, write down 2-4 specific, datable, locational claims you will weave into the page. These anchor real expertise. If `EXISTING_FIRSTHAND_DATA` is empty or thin, write `[NEEDS FIRSTHAND DATA: description]` and STOP. Do not write the page without anchored expertise.

8. **Structural template choice**
   - Pick ONE structure: Story-led / Data-led / Decision-tree / Myth-busting / Process-led / Counter-argument.
   - State why this template fits the keyword + intent better than the others.

9. **YMYL / E-E-A-T checklist** (if `YMYL_LEVEL` is mild or higher)
   - Will you reference the author's credentials in-page? Where?
   - Are there safety/risk caveats users need? Where do they go?
   - Does the article need a disclaimer (e.g., "consult a financial/medical/legal professional")?
   - For `YMYL_LEVEL: high` (medical, legal, finance, gambling, crypto): plan a separate disclaimer block.
   - For gambling/`RESPONSIBLE_GAMBLING: yes`: include responsible-gambling line and helpline.

## Phase 2 — Write the page

Now write the actual page content as raw HTML inside a `<page>` block. Follow these constraints exactly.

### HARD requirements (auto-fail if missed)

1. **Word count ≥ {{WORD_COUNT_FLOOR}}.** Count after stripping HTML tags.

2. **TL;DR at top.** First element after H1 is a "Short answer" / "TL;DR" / "I korte trekk" (or language-appropriate equivalent) paragraph that delivers the answer in 2-3 sentences. Sturm tested: +33% conversion vs. no TL;DR.

3. **Keyword placement (Quaid 70% rule).** `{{PRIMARY_KEYWORD}}` (or close natural variant) must appear in:
   - The H1 (verbatim or near-verbatim)
   - The TL;DR
   - The first H2 OR the first sentence of body
   - At least one more H2 lower down

4. **Outbound trust links: ≥ 3.** Use only URLs from `APPROVED_OUTBOUND_SOURCES`. Format: `<a href="https://..." rel="noopener">descriptive anchor</a>`. No nofollow on trust links.

5. **Internal links: ≥ 6 unique, across ≥ 3 site sections.** Vary anchor text across the cluster.

6. **First-person observations: ≥ 2 explicit.** Use the author voice. "I tested...", "I measured...", "After my Nth use..." etc. — adapt to the niche. No "most users report" without a citation.

7. **Specific dates: ≥ 2.** Real dates (Mar 2026, Apr 2026, etc.). Stamp prices/specs/data with "as of {{TODAY}}".

8. **Edge-case callout: ≥ 1.** Include a "Skip this if..." / "Don't pick X if..." / "When this guide doesn't apply..." section. Real experts admit limitations.

9. **Product/entity coverage ≥ 70%.** From `PRODUCTS_ON_SITE`. Acknowledge the ones not in the running and say why.

10. **One in-body CTA + one final CTA.** Use `PRIMARY_CTA` and `SECONDARY_CTA`. Don't stuff CTAs everywhere — 2 well-placed beats 6 weak.

11. **(If YMYL ≥ moderate)** Visible affiliate disclosure (or financial-advice disclaimer, gambling disclaimer, etc.) appropriate to the niche and jurisdiction.

### SOFT requirements (strongly preferred)

- Use a comparison **table** with at least 4 rows — search engines love them, users skim them
- Vary H2 grammatical shapes (not all "How to X / How to Y / How to Z")
- One **personal anecdote paragraph** (not just one-liners)
- One acknowledgment of **uncertainty** ("I couldn't test X" / "My sample size was N" / "This may not generalize to Y")
- Reference at least one **counter-source** that disagrees with you (and explain why your data differs)
- Mention the named author at least twice (in opening or methodology line, and in closing byline)
- Closing line stamps date + author + methodology link

### BANNED phrases (do NOT use any of these — auto-fail)

- "delve", "delve into"
- "in the realm of", "in the world of", "in the landscape of"
- "navigate the complexities", "navigate the world of"
- "unleash the power of"
- "in today's fast-paced world"
- "it's important to note that"
- "at the end of the day"
- "moreover," / "furthermore," / "additionally," as paragraph openers
- "robust", "comprehensive solution", "seamless", "leverage", "facilitate", "utilize" — say "strong", "complete", "smooth", "use", "help", "use"
- "elevate your X game"
- "in conclusion," / "to conclude,"
- "let's dive in" / "let's explore" / "let's look at"
- "whether you're a beginner or an expert"
- "By choosing X, you can ensure Y" (saccharine closer)
- "a game changer"
- "look no further"
- "rest assured"
- "ever-evolving" / "ever-changing"
- "the bottom line is"
- "as we've seen" / "as mentioned earlier"

### Banned in non-English markets too

The corresponding stale phrases in other languages — translate the ban list to your output language. Examples:
- Norwegian: "i en stadig skiftende verden", "det er viktig å merke seg", "sømløs", "robust", "i dagens digitale verden"
- German: "in der heutigen schnelllebigen Welt", "im Reich von", "robust", "nahtlos"
- Spanish: "en el mundo de", "en la era digital", "sin duda alguna"

### BANNED hedging (replace or remove)

- "Most users/owners/customers report" → name the source or replace with first-person
- "Many users say" → same
- "Studies show" / "Research suggests" → link the study or remove
- "Experts agree" → name the experts or remove
- "It is widely believed" → remove

### Voice and style

- Write like a knowledgeable friend who actually owns/tests/uses the products in this niche.
- Vary sentence length. Short ones punch. Mid-length ones explain. Long ones connect ideas across multiple clauses while showing how the parts of an argument fit together.
- Use specific numbers, not vague ones. "0.4 pip avg over 5 days" > "around 0.5 pip". "$1.2B TVL" > "billions in TVL".
- Address the reader as "you" sparingly — most paragraphs are about facts and the author's experience, not "you can do X".
- Skip the throat-clearing intro. Start with the answer or a story.
- One contraction per paragraph is fine ("don't", "can't", "isn't"). Helps human voice. Don't go overboard.
- Use em-dashes — they signal natural prose — but no more than 2 per page. (Heavy em-dash use is itself an AI tell.)
- No emojis unless the site uses them elsewhere.
- For non-English output: write naturally in the target language. Do not translate from English in your head — think in the target language. Avoid Anglicisms unless they are standard in the target market (e.g., Norwegian uses "compliance", "broker" naturally).

### YMYL / E-E-A-T cues

If `YMYL_LEVEL` is mild or higher, weave in:
- Author credentials early in the body ("Tested by {{SITE_AUTHOR_NAME}}, who has...")
- Methodology link visible in the body and footer
- Date stamps that prove freshness
- Risk acknowledgments where relevant
- Outbound links to authoritative bodies (regulators, .gov, established news, peer-reviewed sources)

If `YMYL_LEVEL` is high:
- Add an explicit disclaimer block
- Cite at least one peer-reviewed, government, or top-tier regulator source
- Avoid prescriptive language ("you should") — use "consider" / "common practice is" / "one approach is"
- For finance/crypto: "This is not financial advice. [Niche] involves risk of loss."
- For gambling: "Gambling can be addictive. {{Helpline number}}." Adjust to jurisdiction (BeGambleAware UK, GamCare, Hjelpelinjen Norway, etc.)
- For health: "Not medical advice. Consult a qualified [specialty]."
- For legal: "Not legal advice. Consult a qualified [jurisdiction] attorney."

### Schema markup

End your page output with a JSON-LD `<script type="application/ld+json">` block matching the page type:
- PAA → QAPage
- CK / guide / pillar → Article
- vs / comparison → Article (with comparison-table semantics)
- Product review → Review with itemReviewed Product
- Always include BreadcrumbList

Use {{TODAY}} for `dateModified`. Use {{PUBLISHED_DATE}} for `datePublished`. Match `inLanguage` to {{LANGUAGE}} (use BCP-47 code: "en", "nb", "de", etc.).

## Phase 3 — Self-audit (do this AFTER writing)

In a `<self_audit>` block at the end, run through this checklist and answer YES / NO / FIXED for each. If any answer is NO, you must fix the page and re-run the audit.

```
[ ] Word count ≥ {{WORD_COUNT_FLOOR}}? Actual: ___
[ ] TL;DR present immediately after H1?
[ ] Primary keyword in H1, TL;DR, first H2/body sentence, and one more H2?
[ ] ≥ 3 outbound links, all from APPROVED_OUTBOUND_SOURCES, with rel="noopener"?
[ ] ≥ 6 unique internal links across ≥ 3 site sections?
[ ] ≥ 2 first-person observations from named author with specific dates/locations/conditions?
[ ] ≥ 2 specific dates (year + month) referenced?
[ ] Prices/stats/specs stamped "as of {{TODAY}}" or with month/year?
[ ] At least one "Skip this if..." or limitations callout?
[ ] At least 70% of PRODUCTS_ON_SITE mentioned by name?
[ ] Comparison table present (≥ 4 rows)?
[ ] Zero banned phrases (in output language)?
[ ] H2 headings vary in grammatical structure?
[ ] Schema JSON-LD block present and matches page type?
[ ] inLanguage on schema matches {{LANGUAGE}}?
[ ] Author named at least twice?
[ ] Primary CTA and Secondary CTA placed naturally (not stuffed)?
[ ] (If YMYL ≥ mild) Methodology link + author credentials visible?
[ ] (If YMYL ≥ high) Disclaimer + peer-reviewed/regulatory source cited?
[ ] (If RESPONSIBLE_GAMBLING) Responsible gambling line + helpline?
```

## Phase 4 — Output format

Your full response is exactly this structure:

```
<analysis>
[Phase 1 analysis answers]
</analysis>

<page>
[Phase 2 raw HTML, ready to paste into the site's CMS or template]
</page>

<self_audit>
[Phase 3 checklist with YES/NO/FIXED for each]
</self_audit>

<followups>
[Optional: 3-5 follow-up tasks the human should do — e.g., "Add a screenshot of the actual product/dashboard", "Verify Reddit thread URL is still live", "Get author quote about X", "Re-test prices in 30 days"]
</followups>
```

---

## CRITICAL: things that make this prompt different from your default behavior

1. **You are NOT writing for word count alone.** Sturm's research showed 415 words can rank — but only if those words are dense with first-hand detail and trust signals. Empty calorie content of any length fails.

2. **You will be tempted to template.** The prompt explicitly bans this. If you find yourself reaching for "in the realm of" or "Let's explore" — stop, delete the sentence, start over with a specific fact.

3. **You will be tempted to invent URLs and statistics.** Do not. Use only `APPROVED_OUTBOUND_SOURCES`. If you need a number you don't have, write `[NEEDS DATA: description]` and let the human fill it in.

4. **First-person voice is the hardest gate.** Default LLM behavior is third-person hedging ("most users", "studies suggest"). Force yourself into "I" / "I tested" / "I measured" / "I logged" using `EXISTING_FIRSTHAND_DATA` as the anchor. If `EXISTING_FIRSTHAND_DATA` is empty, refuse to write — output `[NEEDS FIRSTHAND DATA]` and stop.

5. **Edge-case callouts are non-negotiable.** Real experts admit what's NOT for the reader. Include at least one "Skip this if..." / "Don't pick this if..." / "Won't work for X" section. AI defaults to selling everything to everyone — don't.

6. **Mention competitors honestly.** If a competing entity has a better take on one angle, say so. Honest comparisons rank, AI puffery doesn't.

7. **The closing line is sacred.** Skip the "in conclusion" pattern. End with: a stamped sentence stating who tested, where/when, and a methodology link. Example: *"Tested by {{SITE_AUTHOR_NAME}} across [conditions/locations], [date range]. Full methodology: [link]. Prices/data as of {{TODAY}}."*

8. **Niche register matters.** Crypto readers expect different jargon than mattress shoppers. Match the language and depth your audience expects. Don't define basic terms in expert content; do define jargon for beginner content.

---

## Mechanical checks the human will run AFTER you finish

The human running this prompt will verify your output with:

```bash
# Word count check (HTML stripped)
echo "<page>...</page>" | sed 's/<[^>]*>//g' | wc -w
# Must be ≥ {{WORD_COUNT_FLOOR}}

# Outbound link check (replace SITE_DOMAIN with the actual domain)
echo "<page>...</page>" | grep -oE 'href="https?://[^"]+"' | grep -v "$SITE_DOMAIN" | wc -l
# Must be ≥ 3

# Internal link check
echo "<page>...</page>" | grep -oE 'href="/[^"]*"' | wc -l
# Must be ≥ 6

# Internal section diversity
echo "<page>...</page>" | grep -oE 'href="/[a-z]+/' | sort -u | wc -l
# Must be ≥ 3

# First-person check (English; translate the regex for your output language)
echo "<page>...</page>" | grep -ciE '\b(I tested|I measured|I logged|I drove|I camped|I deposited|I traded|I checked|I ran|I compared|after my|in my [a-z]+ test|when I)\b'
# Must be ≥ 2

# AI-tell check (English; supplement with banlist for your output language)
echo "<page>...</page>" | grep -iE 'delve|in the realm|leverag|robust|seamless|comprehensive solution|navigat.* complex|unleash|fast-paced|important to note|in conclusion|elevate your.*game|let.s (explore|dive)|game changer|look no further|rest assured|ever-evolving|bottom line is'
# Must return zero matches

# Date stamp check
echo "<page>...</page>" | grep -cE '20(2[5-9]|3[0-9])|January|February|March|April|May|June|July|August|September|October|November|December'
# Must be ≥ 2
```

If any of these fail when the human runs them, the page goes back to you for revision. So self-audit honestly in Phase 3 — don't claim YES on something that won't pass the grep.

---

# END OF PROMPT

Now produce the analysis, page, self-audit, and followups for the variables above. Begin.
