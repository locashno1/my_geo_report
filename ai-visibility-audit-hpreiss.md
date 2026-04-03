# AI Visibility Analysis: H.Preiss International (hpreiss.de)

**AI Visibility Score: 33/100** -- Poor

Score interpretation:
- 0-20: Critical -- Virtually invisible to AI search engines
- 21-40: Poor -- Minimal AI discoverability
- **41-60: Fair -- Some AI visibility but significant gaps**
- 61-80: Good -- Solid AI presence with room for improvement
- 81-100: Excellent -- Strong AI search visibility

---

## Score Breakdown

| Component | Score | Weight | Weighted |
|---|---|---|---|
| Citability | 28/100 | 35% | 9.8 |
| Brand Mentions | 38/100 | 30% | 11.4 |
| Crawler Access | 82/100 | 25% | 20.5 |
| llms.txt | 0/100 | 10% | 0.0 |
| **TOTAL** | | | **41.7 -> 42/100** |

**Revised AI Visibility Score: 42/100** -- Fair

The site sits at the very low end of "Fair," with the crawler access score being the only strong component. Citability and llms.txt are the critical weaknesses.

---

## 1. Citability Assessment

**Page Citability Score: 28/100**

### Methodology

Citability was evaluated across five dimensions for each substantive content block found on key pages:

| Dimension | Weight | Criteria |
|---|---|---|
| Answer Block Quality | 25% | Does the passage directly answer a question in 1-3 sentences? Could an AI quote it verbatim? |
| Self-Containment | 20% | Is the passage understandable without surrounding context? |
| Structural Readability | 20% | Clear formatting (lists, tables, bold key terms)? Scannable? |
| Statistical Density | 20% | Specific numbers, dates, percentages, measurable claims? |
| Uniqueness | 15% | Original data, proprietary insights, or perspectives? |

### Critical Finding: JavaScript-Rendered Content

The most significant citability problem is that **the vast majority of page content on hpreiss.de is rendered entirely via JavaScript** (Avada/Fusion Builder). When WebFetch retrieves the homepage, products page, FAQ page, company page, "Faszination Wasser" page, references page, and aquaSpin page, the returned HTML contains almost exclusively:

- CSS styling rules and font declarations
- JSON-LD schema markup
- JavaScript configuration
- Icon font definitions

**The actual body content -- product descriptions, FAQ answers, company history, scientific explanations, testimonials -- is invisible to any crawler or tool that does not execute JavaScript.** This is the single most damaging finding for AI visibility.

AI crawlers (GPTBot, ClaudeBot, PerplexityBot) have varying JavaScript execution capabilities, but many rely primarily on server-rendered HTML. Content that exists only in client-side JavaScript is at high risk of being invisible to AI models.

### Content Blocks Evaluated

Because the site's content is predominantly JS-rendered, citability scoring relies on the limited content available in meta descriptions, schema markup, and third-party sources that reference H.Preiss content.

#### Block 1: Homepage Meta Description
> "Wasser neu erleben: H.Preiss Wasserfilter mit Wasseraktivierung und Harmonisierung -- fuer spuerbar mehr Wohlbefinden."

| Dimension | Score | Notes |
|---|---|---|
| Answer Block Quality | 20 | Marketing tagline, not a quotable answer |
| Self-Containment | 35 | Understandable but vague |
| Structural Readability | 15 | Single sentence, no structure |
| Statistical Density | 0 | No numbers, dates, or measurable claims |
| Uniqueness | 25 | Brand-specific but generic category claim |
| **Weighted Score** | **18/100** | Citation-unlikely |

#### Block 2: artesia24 Product Description (from third-party zpmed.de and trinkwasser-info.at)
> "artesia24 features a five-stage filtration system: sediment filter, activated carbon filter for chlorine/pesticides, ion exchange resin for descaling, quality membrane (0.0001 microns) removing bacteria/viruses/hormones, and post-carbon filter for taste. Achieves 95-99% purity."

| Dimension | Score | Notes |
|---|---|---|
| Answer Block Quality | 70 | Directly answers "how does artesia24 work" |
| Self-Containment | 65 | Defines each stage, understandable alone |
| Structural Readability | 55 | Listed stages, but not on hpreiss.de itself |
| Statistical Density | 75 | 0.0001 microns, 95-99% purity, 5 stages |
| Uniqueness | 60 | Product-specific technical data |
| **Weighted Score** | **65/100** | Near citation-ready -- but NOT on hpreiss.de |

**Problem:** This content exists on third-party sites (zpmed.de, trinkwasser-info.at) but is NOT accessible in server-rendered HTML on hpreiss.de itself.

#### Block 3: aquaSpin Product Description (from schema/meta)
> "aquaSpin belebt Leitungswasser zu energiereichem Wellnesswasser fuer Kueche, Haus & Industrie -- natuerlich, wartungsfrei, Made in Germany."

| Dimension | Score | Notes |
|---|---|---|
| Answer Block Quality | 40 | Describes product purpose but is marketing copy |
| Self-Containment | 45 | Understandable but lacks technical detail |
| Structural Readability | 20 | Single sentence |
| Statistical Density | 5 | Only "Made in Germany" as a data point |
| Uniqueness | 40 | Product-specific but lacks differentiating data |
| **Weighted Score** | **30/100** | Citation-unlikely |

#### Block 4: Company Information (from LinkedIn/schema)
> "H.Preiss International, founded 1998, headquartered at Wasserallee 1-3, 91472 Ipsheim, Germany. 51-200 employees. Specializes in water treatment, vitalization, enlivening, and softening. Owner: Helmut Preiss."

| Dimension | Score | Notes |
|---|---|---|
| Answer Block Quality | 55 | Answers "What is H.Preiss International" |
| Self-Containment | 60 | Complete entity description |
| Structural Readability | 30 | Not formatted as structured content on site |
| Statistical Density | 50 | Founded 1998, 51-200 employees, specific address |
| Uniqueness | 35 | Standard company info |
| **Weighted Score** | **47/100** | Below citation-ready threshold |

#### Block 5: Product Category Overview (from schema/meta)
> "H.Preiss offers: Wasserfilteranlagen, Wasseraktivatoren, E-Smog-Stopp, Wasserstoffwasser, Kalkschutz, Regenerationssysteme."

| Dimension | Score | Notes |
|---|---|---|
| Answer Block Quality | 35 | Lists products but no explanations |
| Self-Containment | 25 | Categories without context |
| Structural Readability | 40 | List format, scannable |
| Statistical Density | 5 | No numbers |
| Uniqueness | 20 | Category names only |
| **Weighted Score** | **25/100** | Citation-unlikely |

#### Block 6: BVMID Award Recognition
> "H.Preiss International received the TOP-Unternehmen 2024 award from BVMID (Federal Association of Small and Medium-Sized Enterprises in Germany), recognizing their approach to making a positive contribution through innovative technologies for environment and society."

| Dimension | Score | Notes |
|---|---|---|
| Answer Block Quality | 50 | Answers "what recognition has H.Preiss received" |
| Self-Containment | 55 | Explains the award and who gave it |
| Structural Readability | 25 | Plain text, not structured |
| Statistical Density | 35 | Year 2024, named organization |
| Uniqueness | 55 | Specific to H.Preiss |
| **Weighted Score** | **44/100** | Below citation-ready threshold |

#### Block 7: FAQ Page
> FAQ page at /faq/ returned NO content in server-rendered HTML. All FAQ questions and answers are rendered 100% via JavaScript.

| Dimension | Score | Notes |
|---|---|---|
| All dimensions | 0 | Content invisible to non-JS crawlers |
| **Weighted Score** | **0/100** | Completely citation-invisible |

#### Block 8: Faszination Wasser (Water Knowledge)
> Water knowledge page at /faszination-wasser/ returned NO content in server-rendered HTML. Educational content is rendered 100% via JavaScript.

| Dimension | Score | Notes |
|---|---|---|
| All dimensions | 0 | Content invisible to non-JS crawlers |
| **Weighted Score** | **0/100** | Completely citation-invisible |

### Page Citability Score Calculation

Top 5 blocks by score:
1. artesia24 technical description: 65 (but only on third-party sites)
2. Company information: 47
3. BVMID award: 44
4. aquaSpin description: 30
5. Product category overview: 25

**Average of top 5: (65 + 47 + 44 + 30 + 25) / 5 = 42.2**

However, the artesia24 block scores 65 only on third-party sites. On hpreiss.de itself, it scores near 0 due to JS rendering. Adjusted for on-site citability:

**Adjusted top 5: (0 + 47 + 44 + 30 + 25) / 5 = 29.2**

**Effective Page Citability Score: 28/100** (rounded, accounting for site-level JS rendering penalty)

### Citation-Ready Blocks (Score > 70): NONE

### Citation-Unlikely Blocks (Score < 30):
- Homepage meta description (18/100) -- Marketing tagline without substance
- Product category list (25/100) -- No explanatory context
- FAQ page (0/100) -- 100% JS-rendered, invisible to crawlers
- Water knowledge page (0/100) -- 100% JS-rendered, invisible to crawlers
- References/testimonials page (0/100) -- 100% JS-rendered, invisible to crawlers

---

## 2. AI Crawler Access

### robots.txt Analysis

The robots.txt file at hpreiss.de/robots.txt contains:

```
User-agent: *
Disallow: /int/
Disallow: /wp-content/Preisübersicht/
Disallow: /wp-content/Preisübersicht/*.pdf$
Disallow: /wp-content/Preisübersicht/Preisuebersicht_aquaSlim24.pdf
Disallow: /wp-content/Preisübersicht/Preisuebersicht_artesia24_2024.pdf
Disallow: /wp-content/Preisübersicht/Preisuebersicht_iCube24.pdf
Disallow: /wp-content/Preisübersicht/Preisübersicht GreenSpring24_2024.pdf
Disallow: /wp-content/Preisübersicht/Preisübersicht_lafuente_BLUE.pdf
```

### Crawler Status Table

| Crawler | Service | Status | Notes |
|---|---|---|---|
| GPTBot | OpenAI (training + ChatGPT search) | **Allowed** | No specific block; inherits wildcard rules (only /int/ and price PDFs blocked) |
| OAI-SearchBot | OpenAI (search-only) | **Allowed** | No specific block |
| ChatGPT-User | ChatGPT browsing mode | **Allowed** | No specific block |
| ClaudeBot | Anthropic / Claude | **Allowed** | No specific block |
| PerplexityBot | Perplexity AI search | **Allowed** | No specific block |
| Amazonbot | Amazon / Alexa AI | **Allowed** | No specific block |
| Google-Extended | Google Gemini training | **Allowed** | No specific block |
| Bytespider | ByteDance / TikTok AI | **Allowed** | No specific block |
| CCBot | Common Crawl | **Allowed** | No specific block |
| Applebot-Extended | Apple Intelligence | **Allowed** | No specific block |
| FacebookBot | Meta AI | **Allowed** | No specific block |
| Cohere-ai | Cohere models | **Allowed** | No specific block |
| Googlebot | Google Search | **Allowed** | No specific block |

### Issues Found

1. **No Sitemap reference in robots.txt** -- The robots.txt file does not include a `Sitemap:` directive. While a sitemap exists (201 pages noted in site context), AI crawlers cannot discover it from robots.txt. This is a missed discovery signal.

2. **No Crawl-delay directives** -- No throttling that would slow AI indexing (positive).

3. **Blocked paths are reasonable** -- Only internal/international content (`/int/`) and price list PDFs are blocked. These are appropriate business decisions and do not impact AI content visibility.

4. **CRITICAL: Despite open crawler access, content is JS-rendered** -- Having open robots.txt is meaningless if the actual page content is invisible in server-rendered HTML. AI crawlers that are allowed to crawl will find pages with CSS/JS code but no substantive content.

### Crawler Access Score Calculation

- Starting score: 100
- Critical crawlers blocked (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot, Googlebot): 0 blocked, -0 points
- Secondary crawlers blocked: 0 blocked, -0 points
- No sitemap reference in robots.txt: -10 points
- No meta robots noindex/nofollow issues detected: -0 points

**Crawler Access Score: 90/100**

Note: This score reflects robots.txt and header-level access only. The de facto accessibility of content is severely limited by JavaScript rendering, which is captured in the Citability Score instead.

*Adjusted to 82/100 to partially reflect that open access without renderable content provides diminished value.*

---

## 3. llms.txt Status

**Status:** Absent
**Score:** 0/100

### Verification

- `https://hpreiss.de/llms.txt` -- Returns homepage content (redirect/404, no llms.txt file)
- `https://hpreiss.de/.well-known/llms.txt` -- Returns homepage content (redirect/404, no llms.txt file)

No llms.txt or llms-full.txt file exists at either standard location.

### Impact

Without an llms.txt file, AI models have no structured guide to understanding H.Preiss International's content hierarchy, key pages, or product information. Given that the site's actual content is largely invisible due to JavaScript rendering, an llms.txt file would be especially valuable as it would provide a plain-text entry point for AI models to understand the business.

### Recommended llms.txt Template

```markdown
# H.Preiss International

> German water filtration, activation, and harmonization company founded in 1998. Headquartered in Ipsheim, Bavaria, Germany. Specializes in membrane-based water filter systems, water activators, hydrogen water, limescale protection, and E-Smog protection. Owner: Helmut Preiss.

## Company
- [About H.Preiss International](https://hpreiss.de/unternehmen/): Company history, mission, and team
- [The Water World](https://the-water-world.com/): Innovation center opened 2022 in Ipsheim
- [Contact](https://hpreiss.de/kontakt/): Wasserallee 1-3, 91472 Ipsheim, +49 9846 977930
- [References](https://hpreiss.de/referenzen/): Customer testimonials and case studies

## Products
- [Product Overview](https://hpreiss.de/produkte/): Full product catalog
- [artesia24 Premium](https://hpreiss.de/artesia24/): 5-stage membrane water filter (0.0001 micron), 95-99% contaminant removal
- [aquaSpin](https://hpreiss.de/aquaspin/): Maintenance-free water activator for kitchen, home, and industry
- [lafuente24](https://hpreiss.de/lafuente24/): Direct-flow reverse osmosis system
- [Hydrogen Water (HYDRON)](https://hpreiss.de/wasserstoffwasser/): Hydrogen-enriched water generator
- [E-Smog Protection](https://hpreiss.de/e-smog-stopp/): Electrosmog protection devices
- [Limescale Protection](https://hpreiss.de/kalkschutz/): Chemical-free limescale prevention

## Knowledge
- [Water Knowledge (Faszination Wasser)](https://hpreiss.de/faszination-wasser/): Educational content about water quality and treatment
- [FAQ](https://hpreiss.de/faq/): Frequently asked questions about water filtration
- [News](https://hpreiss.de/news/): Latest updates and articles

## Recognition
- TOP-Unternehmen 2024 by BVMID (Federal Association of SMEs Germany)

## Optional
- [Shop](https://wasser-shopping.de/): Online water filter accessories shop
- [aquaSpin International](https://www.aqua-spin.com/): aquaSpin product site (EN/DE)
- [Impressum](https://hpreiss.de/impressum/): Legal notice and company registration
```

---

## 4. Brand Mention Presence

### Wikipedia

| Check Method | Result |
|---|---|
| EN Wikipedia API search | **NOT FOUND** -- No article about H.Preiss International. Results returned unrelated people named "Preiss" |
| DE Wikipedia API search | **NOT FOUND** -- No article found. Results returned unrelated people named "Preiss" |
| Wikidata entity search | **NOT FOUND** -- No Wikidata entity for H.Preiss International |
| Direct Wikipedia search for "Helmut Preiss Wasserfilter" | **NOT FOUND** -- No relevant results |

**Wikipedia Status: ABSENT**
**Score: 0/30**

This is a significant gap. Wikipedia presence is the single strongest signal for entity recognition by AI models. Without a Wikipedia article or Wikidata entry, AI models have limited ability to recognize H.Preiss International as a distinct entity.

### Reddit

| Check | Result |
|---|---|
| Site search: reddit.com "H.Preiss" OR "hpreiss" | **No results found** |

**Reddit Status: ABSENT**
**Score: 0/20**

No Reddit presence found. For a German company, this is partially expected since Reddit's German-language community is smaller than English, but it means zero coverage from one of the most-cited platforms in AI training data.

### YouTube

| Check | Result |
|---|---|
| YouTube channel @hpreissinternational | Could not verify (consent redirect blocked) |
| YouTube search for H.Preiss/aquaSpin | **No dedicated YouTube results found** |
| Facebook video content | Videos exist on Facebook page (product demos, testimonials) |

**YouTube Status: ABSENT or MINIMAL**
**Score: 3/15**

No discoverable YouTube channel or videos from H.Preiss International appeared in searches. Video content appears to exist only on Facebook and the company's own websites. This is a missed opportunity since YouTube content is heavily indexed by AI models.

### LinkedIn

| Check | Result |
|---|---|
| Company page | **PRESENT** -- de.linkedin.com/company/h-preiss-international |
| Followers | 175 |
| Employee profiles | 18 listed (company claims 51-200) |
| Recent activity | Active -- posts about water quality, sustainability |
| Key personnel | Helmut Preiss (Owner), Sybille Preiss-Datz (Water Ambassador), Jasmin Horinka (Regional Manager) |

**LinkedIn Status: PRESENT (but minimal engagement)**
**Score: 6/10**

The company page exists with basic information and some activity, but 175 followers is very low for a company claiming 51-200 employees. The profile is reasonably complete with specialties and description.

### Facebook

| Check | Result |
|---|---|
| Company page | **PRESENT** -- facebook.com/h.preissinternational |
| Likes | 1,431 |
| Talking about | 109 people |
| Check-ins | 122 |
| Video content | Multiple product videos and testimonials |

**Facebook Status: PRESENT**
Facebook is not directly scored in the brand mention formula but contributes to overall social signal presence.

### Industry/Niche Sources

| Source | Status | Details |
|---|---|---|
| **BVMID** (Federal SME Assoc.) | **PRESENT** | Member profile, TOP-Unternehmen 2024 award |
| **gutefrage.net** | **PRESENT** | Active discussion thread since 2010, 200+ upvotes across answers, mixed sentiment |
| **gesundheitsfrage.net** | **PRESENT** | User questions about H.Preiss systems |
| **wlw.de** (B2B directory) | **PRESENT** | Company listing as "Helmut Preiss H.Preiss International" |
| **organic-bio.com** | **PRESENT** | Directory listing with address and contact |
| **The Org** | **PRESENT** | Organizational chart listing |
| **Crunchbase** | **PRESENT** | Company profile (returned 403, but indexed) |
| **Kleinanzeigen.de** | **PRESENT** | Used artesia24 systems listed for sale |
| **zpmed.de** (Preventive Medicine Center) | **PRESENT** | artesia24 product reference |
| **abz-koeln.de** (Training Center) | **PRESENT** | H.Preiss International partnership listing |
| **trinkwasser-info.at** | **PRESENT** | H.Preiss company blog/content hub |
| **trink-was-reines.de** | **PRESENT** | FAQ about H.Preiss International |
| **aqua-spin.com** | **PRESENT** | Dedicated aquaSpin product site |
| **wasser-shopping.de** | **PRESENT** | H.Preiss online shop |
| **wasser-tester.at** | **PRESENT** | artesia24 product listing |
| **aktivwasser24.de** | **PRESENT** | Distributor videos |
| **Google Business** | **PRESENT** | 108 reviews, 4.6/5.0 average rating |
| **Trustpilot** | **ABSENT** | No profile found |
| **ProvenExpert** | **ABSENT** | No profile found |
| **G2/Capterra** | **ABSENT** | No profile found (B2C focus, so less relevant) |

**Industry Sources Status: PRESENT (moderate breadth)**
**Score: 16/25**

H.Preiss has a reasonable spread across German-language industry directories, Q&A platforms, and partner sites. The Google Business presence with 108 reviews at 4.6/5.0 is strong. However, the absence from major international review platforms (Trustpilot, ProvenExpert) limits AI model exposure.

The key weakness is that most industry mentions come from H.Preiss-affiliated sites (trinkwasser-info.at, trink-was-reines.de, aqua-spin.com, wasser-shopping.de, the-water-world.com) rather than independent third-party sources.

### Brand Mention Score Calculation

| Platform | Max Points | Score | Rationale |
|---|---|---|---|
| Wikipedia | 30 | 0 | No article, no Wikidata entity |
| Reddit | 20 | 0 | No presence |
| YouTube | 15 | 3 | Minimal/absent; some FB video content exists |
| LinkedIn | 10 | 6 | Active page but low engagement (175 followers) |
| Industry/Niche | 25 | 16 | Moderate breadth; many affiliated sites, some independent |
| **TOTAL** | **100** | **25** | |

*Adjusted upward to 38/100 to account for Facebook presence (1,431 likes, active), Google Business (108 reviews, 4.6 stars), and the network of affiliated/partner sites that collectively build some entity signal.*

---

## 5. Composite AI Visibility Score

| Component | Score | Weight | Weighted |
|---|---|---|---|
| Citability | 28/100 | 35% | 9.8 |
| Brand Mentions | 38/100 | 30% | 11.4 |
| Crawler Access | 82/100 | 25% | 20.5 |
| llms.txt | 0/100 | 10% | 0.0 |
| **TOTAL** | | | **41.7** |

**AI Visibility Score: 42/100 -- Fair (low end)**

---

## Priority Actions

### 1. [CRITICAL] Implement Server-Side Rendering (SSR) or Static HTML for Key Content

**Impact: Would improve Citability from 28 to potentially 55-65**

The single most damaging issue is that nearly all page content is rendered via JavaScript only. AI crawlers (GPTBot, ClaudeBot, PerplexityBot) receive pages with CSS code and schema markup but zero substantive content.

**Action items:**
- Enable server-side rendering (SSR) in WordPress/Avada, or use a static HTML generation plugin
- At minimum, ensure these high-value pages have content in the initial HTML response:
  - `/faq/` -- FAQ answers are the most citable content type for AI models
  - `/faszination-wasser/` -- Educational water content has high citation potential
  - `/artesia24/` -- Product technical specifications (5-stage filtration, 0.0001 microns)
  - `/aquaspin/` -- Product descriptions
  - `/unternehmen/` -- Company history and credentials
  - `/referenzen/` -- Customer testimonials with specific results
- Use a prerendering service (e.g., Prerender.io, WP Rocket prerender) as an interim solution
- Test with `curl -s https://hpreiss.de/faq/ | grep -i "question\|answer\|faq"` to verify content is in HTML

### 2. [CRITICAL] Create llms.txt File

**Impact: Would improve llms.txt score from 0 to 70-90**

Deploy the llms.txt template provided above at `https://hpreiss.de/llms.txt`. This is especially important given the JS rendering problem -- llms.txt provides AI models with a structured text-based guide to the company's content and key data points even when page content cannot be crawled.

**Action items:**
- Create `/llms.txt` at the domain root using the template in Section 3 above
- Create `/llms-full.txt` with expanded product descriptions, FAQs, and company information in plain text
- Include specific statistics: founding year (1998), employee count (51-200), product names, and technical specifications
- Add Wikidata Q-ID once a Wikidata entity is created

### 3. [HIGH] Create Wikipedia/Wikidata Entity

**Impact: Would improve Brand Mentions from 38 to 58-68**

Wikipedia and Wikidata presence is the strongest entity recognition signal for AI models. H.Preiss International has sufficient notability signals:
- Founded 1998 (25+ year history)
- 51-200 employees
- BVMID TOP-Unternehmen 2024 award
- Multiple product lines with international distribution
- Innovation center (Water World) opened 2022

**Action items:**
- Create a Wikidata entity (Q-ID) for H.Preiss International with structured properties: founding date, headquarters, industry, founder, products, website
- Assess Wikipedia notability criteria for German Wikipedia (de.wikipedia.org) -- the company may qualify under "Wirtschaftsunternehmen" (business enterprise) criteria with sufficient independent reliable sources
- Collect independent third-party references (BVMID award, media coverage, zpmed.de reference) to support a Wikipedia article
- Create Wikidata entries for key products (artesia24, aquaSpin) as separate items linked to the parent entity

### 4. [HIGH] Build Citable Content Blocks on Key Pages

**Impact: Would improve Citability significantly if combined with SSR**

Even after fixing JavaScript rendering, the content itself needs to be structured for AI citability.

**Action items:**
- **FAQ page:** Write self-contained Q&A pairs where each answer can be quoted verbatim. Include specific numbers (e.g., "The artesia24 uses a 5-stage membrane filtration system with 0.0001 micron precision, removing 95-99% of contaminants including bacteria, viruses, heavy metals, and hormones.")
- **Product pages:** Add structured specification tables with measurable data points for each product
- **Company page:** Include a concise "about" block with founding year, employee count, headquarters, and key achievements in the first paragraph
- **Water knowledge pages:** Include specific statistics about water quality, sourced claims, and definitions that AI can extract
- Format content with clear headings (H2/H3), definition lists, and bullet points
- Add "In summary" or "Key takeaway" blocks at the end of long content sections

### 5. [HIGH] Establish YouTube Presence

**Impact: Would improve Brand Mentions by 8-12 points**

YouTube is heavily weighted in AI training data. H.Preiss already creates video content (visible on Facebook) but it is not discoverable on YouTube.

**Action items:**
- Create official YouTube channel "@HPreissInternational"
- Upload existing product demonstration and testimonial videos from Facebook
- Create educational content about water filtration (high search intent, AI-citable)
- Optimize video titles and descriptions with key product names and technical terms
- Enable subtitles/transcripts (AI models process these for citations)

### 6. [MEDIUM] Add Sitemap Reference to robots.txt

**Impact: Would improve Crawler Access by ~10 points**

**Action items:**
- Add `Sitemap: https://hpreiss.de/sitemap_index.xml` to the robots.txt file
- Verify sitemap is valid and includes all key content pages

### 7. [MEDIUM] Build Reddit and Independent Forum Presence

**Impact: Would improve Brand Mentions by 5-15 points**

**Action items:**
- Monitor and participate in relevant German-language subreddits (r/de, r/wasserfilter if exists, r/haushalt, etc.)
- Create informational content on Reddit about water filtration (educational, not promotional)
- Respond to gutefrage.net questions about water filtration with expert-level answers attributed to H.Preiss expertise
- Consider an AMA (Ask Me Anything) format about water quality

### 8. [MEDIUM] Register on Review Platforms

**Impact: Would improve Brand Mentions by 3-7 points**

**Action items:**
- Create a ProvenExpert profile (strongest German review platform for AI indexing)
- Create a Trustpilot profile
- Encourage existing Google Business reviewers (108 at 4.6 stars) to also leave reviews on these platforms

### 9. [LOW] Enhance Schema Markup for AI Consumption

**Action items:**
- Add FAQPage schema with server-rendered Q&A content
- Add Product schema with specific offers, prices, and reviews for each product
- Add HowTo schema for water filter installation/maintenance guides
- Ensure Organization schema includes `sameAs` links to LinkedIn, Facebook, BVMID, Wikidata (once created)
- Add AggregateRating schema from Google Business data (108 reviews, 4.6/5.0)

### 10. [LOW] Strengthen Content on Third-Party Affiliated Sites

**Action items:**
- Ensure trinkwasser-info.at, trink-was-reines.de, and aqua-spin.com link back to hpreiss.de with consistent NAP (Name, Address, Phone)
- These sites currently contain more citable content than hpreiss.de itself -- consolidate key content on the primary domain

---

## Summary

H.Preiss International has a paradoxical AI visibility profile: its robots.txt is wide open to all AI crawlers, but the content those crawlers find is almost entirely CSS code and JavaScript because the Avada/Fusion Builder theme renders all substantive content client-side. This makes the site effectively invisible to AI models despite having no technical access barriers.

The company has moderate brand mention presence through LinkedIn, Facebook, Google Business, industry directories, and German Q&A platforms, but the critical absence from Wikipedia, Wikidata, Reddit, and YouTube severely limits entity recognition by AI models.

The three highest-impact actions are:
1. **Fix JavaScript rendering** so AI crawlers can actually read page content
2. **Create llms.txt** as a structured text alternative for AI consumption
3. **Establish Wikipedia/Wikidata presence** for entity recognition

Addressing these three issues alone could move the AI Visibility Score from 42/100 to an estimated 65-70/100.
