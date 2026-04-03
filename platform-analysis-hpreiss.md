# Platform Readiness Analysis: H.Preiss International

**Audit Date:** 2026-04-02
**URL:** https://hpreiss.de/
**Business:** H.Preiss International -- Water filtration, activation & harmonization
**Platform:** WordPress (Avada/Fusion theme)
**Language:** German (de-DE)
**Sitemap Pages:** 245 URLs
**Location:** Wasserallee 1-3, 91472 Ipsheim, Germany

---

## Platform Readiness Average: 34/100 (Poor)

### Platform Scores Overview

| Platform | Score | Status |
|---|---|---|
| Google AI Overviews | 38/100 | Poor |
| ChatGPT Web Search | 32/100 | Poor |
| Perplexity AI | 28/100 | Poor |
| Google Gemini | 41/100 | Fair |
| Bing Copilot | 29/100 | Poor |

**Strongest Platform:** Google Gemini (41/100) -- H.Preiss has the strongest signals in Google's ecosystem thanks to a verified Google Business Profile with 108 reviews (4.6/5 stars), a physical business location, and 30 years of business history creating some Knowledge Graph signals.

**Weakest Platform:** Perplexity AI (28/100) -- Zero Reddit presence, no forum discussions since 2015, no third-party review platforms (Trustpilot/ProvenExpert absent), and stale sitemap dates (all lastmod timestamps frozen at 2018-08-30) signal abandoned content to a freshness-focused platform.

---

### Google AI Overviews

**Score: 38/100**

| Signal Category | Score | Key Findings |
|---|---|---|
| Content Structure | 14/40 | No question-based headings found. No FAQ schema or structured Q&A content. Product pages lack comparison tables, specification lists, and "answer target" patterns. The Avada theme renders content heavily via CSS/JS with limited semantic HTML heading hierarchy visible in source. No definition patterns ("Wasserfilter ist...") detected on key pages. The "10 Gruende fuer reines vitales Wasser" page -- which should be a prime AIO target -- lacks structured numbered content in the HTML source. |
| Source Authority | 12/30 | Content is comprehensive on water filtration topics but lacks authoritative outbound citations (no links to scientific studies, government water quality standards, or recognized testing bodies like TUV/DVGW). No expert credentials displayed for content authors (author "Daniel" and "Tamas" have no visible qualifications). The site is unlikely to rank top 10 for competitive German queries like "Wasserfilter Test" given the lack of E-E-A-T signals and the dominance of comparison portals (vergleich.org, Stiftung Warentest). |
| Technical Signals | 12/30 | LocalBusiness and Organization schema present but no Product schema, no FAQPage schema, no HowTo schema, and no Review/AggregateRating schema despite having a references page. Heading hierarchy not cleanly structured -- Avada theme relies on styled divs rather than semantic H1-H6 tags. Sitemap lastmod dates all frozen at 2018-08-30, giving Google stale freshness signals. No structured data for individual products (artesia24, aquattro24, etc.). |

**Optimization Actions:**

1. **Add FAQPage schema with question-based H2/H3 headings.** Create a proper FAQ page structured as: `<h2>Entfernt ein Wasserfilter wichtige Mineralien?</h2>` followed by a 40-60 word direct answer paragraph, then deeper explanation. Implement FAQPage JSON-LD schema matching each Q&A pair. The current FAQ page at /faq/ appears to redirect to a "Wasser & Wissen" page with no actual FAQ content.

2. **Add Product schema to all product pages.** Each product page (artesia24, aquattro24, cascada24, etc.) should include Product schema with: name, description, brand ("H.Preiss International"), offers (price, availability, currency EUR), image, and ideally AggregateRating from customer references. Currently zero Product schema exists across 20+ product pages.

3. **Restructure content pages with "answer target" patterns.** On pages like "/faszination-wasser/10-gruende-fuer-reines-vitales-wasser/", use numbered H2 headings ("Grund 1: Wasserfilter entfernen Schadstoffe aus dem Leitungswasser") followed by a concise 2-3 sentence answer paragraph, then expanded detail. This pattern is what Google AI Overviews extracts most frequently.

---

### ChatGPT Web Search

**Score: 32/100**

| Signal Category | Score | Key Findings |
|---|---|---|
| Entity Recognition | 8/35 | H.Preiss International has NO Wikipedia article and NO Wikidata entry. This is the single most important entity signal for ChatGPT. The brand does not appear in any authoritative knowledge bases. The Organization schema on the site lacks sameAs properties linking to LinkedIn, Crunchbase, or any external profiles. Without Wikipedia/Wikidata presence, ChatGPT has no reliable entity anchor for the brand. |
| Content Preferences | 14/40 | Content lacks factual, quotable statements with statistical backing. No visible publication/modification dates on page content (only in schema metadata). Author "Daniel" has no byline with credentials. No "who, what, when, where, why, how" structuring. Product descriptions are marketing-oriented rather than factual/informational. No expert attribution or third-party validation of claims. The site does have some useful content on water quality topics but it is not formatted for direct quotation by AI systems. |
| Crawler Access | 10/25 | robots.txt does not block any AI crawlers (OAI-SearchBot, ChatGPT-User, GPTBot all implicitly allowed). This is positive. However, there is no llms.txt file at /llms.txt or /.well-known/llms.txt to provide ChatGPT with structured context about the business. The heavy CSS/JS rendering of the Avada theme may limit what crawlers can extract from the raw HTML source. |

**Optimization Actions:**

1. **Create a Wikidata entry for H.Preiss International.** The company has 30+ years of history (founded 1995), a physical headquarters (Wasserallee 1-3, 91472 Ipsheim), and a named founder (Helmut Preiss). Create a Wikidata item with properties: instance of (Q4830453, business), industry (Q1368662, water treatment), founded (1995), headquarters location (Ipsheim), founder (Helmut Preiss), official website (hpreiss.de), and sameAs links to LinkedIn, Crunchbase, and TheOrg profiles. Then add the Wikidata Q-ID to the Organization schema on the site via sameAs.

2. **Add sameAs properties to Organization schema.** The current Organization/LocalBusiness schema contains only basic contact info. Add sameAs array linking to: LinkedIn company page (linkedin.com/company/h-preiss-international), Facebook page (facebook.com/h.preissinternational), Instagram (instagram.com/h.preiss_international), Crunchbase (crunchbase.com/organization/h-preiss-international), TheOrg (theorg.com/org/h-preiss-international), and the future Wikidata entry.

3. **Create an llms.txt file.** Deploy at hpreiss.de/llms.txt with: company name, founding year, product portfolio summary, core differentiators (water filtration + activation + harmonization), physical location, and links to key product and informational pages. This gives ChatGPT (and other AI systems) a structured overview of the business.

---

### Perplexity AI

**Score: 28/100**

| Signal Category | Score | Key Findings |
|---|---|---|
| Community Validation | 4/30 | ZERO Reddit mentions. No discussions on any Reddit subreddit about H.Preiss products. The only German forum discussions found are on gutefrage.net (2010, 16 answers) and gesundheitsfrage.net (undated) -- both over 10 years old. No Trustpilot profile. No ProvenExpert profile. No recent community discussions anywhere. Perplexity heavily indexes Reddit and community forums; the complete absence here is a critical gap. |
| Source Directness | 10/30 | The site has original product information that could serve as a primary source for queries about specific H.Preiss products (artesia24, aquattro24, etc.). However, the content lacks verifiable data (no independent test results, no TUV certifications displayed, no comparison data against competitors). The references/testimonials page appears to load content dynamically (server-side content was empty on fetch), reducing its citability. The company does operate trink-was-reines.de and trinkwasser-info.at as additional content properties, which slightly improves source coverage. |
| Content Freshness | 6/20 | Sitemap lastmod dates are ALL frozen at 2018-08-30 -- nearly 8 years old. While individual page schema shows more recent dates (homepage modified 2025-11-06), the sitemap signals are what crawlers check first. The news section appears to be a newsletter signup page rather than an active blog/news feed. No visible content publication cadence. The most recent verifiable content update was November 2025. |
| Technical Access | 8/20 | PerplexityBot is not blocked in robots.txt (positive). However, the Avada/Fusion theme renders significant content via JavaScript, and Perplexity does limited JS execution. Content that relies on Avada's dynamic column/fusion builder rendering may be partially or fully invisible to PerplexityBot. No server-side rendering (SSR) optimizations detected. |

**Optimization Actions:**

1. **Build Reddit presence in German-language subreddits.** Identify relevant subreddits (r/de, r/Haushalt, r/Gesundheit, r/Trinkwasser if existing, or general water quality threads) and participate authentically in discussions about water quality in Germany. Share expertise about topics like Leitungswasser quality, limescale issues in German water, and filtration technologies. Do NOT spam product links -- build authority through helpful answers that naturally reference H.Preiss when relevant. Even 5-10 substantive Reddit posts would dramatically improve Perplexity's ability to validate the brand.

2. **Create profiles on Trustpilot and ProvenExpert.** With 108 Google reviews (4.6 stars), H.Preiss clearly has satisfied customers. Redirect some review collection efforts to Trustpilot (trustpilot.com) and ProvenExpert (provenexpert.com), which are heavily indexed by Perplexity for German businesses. Target 20+ reviews on each platform within 6 months.

3. **Fix sitemap lastmod dates to reflect actual content modification dates.** The current sitemap shows every single URL with lastmod of 2018-08-30, which signals to all crawlers (including Perplexity) that no content has changed in 8 years. Configure WordPress to output accurate lastmod timestamps. Install a sitemap plugin (Yoast SEO, Rank Math, or XML Sitemap Generator) that dynamically generates lastmod based on actual post/page modification dates.

---

### Google Gemini

**Score: 41/100**

| Signal Category | Score | Key Findings |
|---|---|---|
| Google Ecosystem | 18/35 | Google Business Profile VERIFIED with 108 reviews and 4.6/5 stars -- this is the strongest signal in the entire audit. YouTube channel exists but appears to have minimal content (no videos surfaced in search results). No Google News inclusion detected. No Google Scholar citations. No Google Books presence. The Google Business Profile alone provides meaningful ecosystem presence, but the other Google properties are largely untapped. |
| Knowledge Graph | 10/30 | H.Preiss International likely does NOT have a dedicated Knowledge Panel (search did not confirm one). No Wikidata entry exists, which is a primary Knowledge Graph input. The Organization schema lacks sameAs linking to Google-recognized sources. NAP (Name, Address, Phone) consistency is reasonable across the site, Facebook, LinkedIn, and directory listings (Wasserallee 1-3, 91472 Ipsheim, +49 9846 977930). However, without Wikipedia/Wikidata and with limited structured entity data, Knowledge Graph inclusion is unlikely. |
| Content Quality | 13/35 | The site has 245 pages covering water filtration topics with some depth (product pages, educational content in "Faszination Wasser" section, references). However, content is not long-form comprehensive (educational pages appear thin based on fetch analysis). No multi-format content strategy (no embedded YouTube videos on pages, no infographics detected). Internal linking structure exists through product categories but topical clustering is weak -- there are no clear topic hubs with supporting cluster pages. The trink-was-reines.de and trinkwasser-info.at satellite sites could support topical authority but are not interlinked with schema. |

**Optimization Actions:**

1. **Invest in YouTube content and embed videos on product pages.** Create product demonstration videos for each major product line (artesia24, aquattro24, cascada24, aquaSpin) showing installation, water quality before/after, and customer testimonials. Embed these on the corresponding product pages. YouTube videos are a primary Gemini source, and embedded videos signal multi-format authority to Google. Target 10-15 product/educational videos within 6 months.

2. **Create a Wikidata entry and pursue Knowledge Panel.** (Same Wikidata action as ChatGPT section.) Additionally, ensure the Google Business Profile has: complete business description, all product categories, photos of the Ipsheim WATER WORLD facility, and links to the website. Claim the Knowledge Panel once it appears via Google's verification process. The 108 Google reviews and 30-year business history provide a strong foundation.

3. **Build topical content hubs with internal linking.** Restructure the "Faszination Wasser" section into a proper content hub: create a pillar page on "Trinkwasserqualitaet in Deutschland" (drinking water quality in Germany) with cluster pages covering specific topics (Schadstoffe im Wasser, Kalkgehalt nach Region, Wasserfilter-Technologien im Vergleich, etc.). Interlink all cluster pages back to the hub and to relevant product pages. This demonstrates topical authority that Gemini values highly.

---

### Bing Copilot

**Score: 29/100**

| Signal Category | Score | Key Findings |
|---|---|---|
| Bing Index Signals | 6/30 | No IndexNow protocol support detected (no API key file or meta tag). No msvalidate.01 meta tag found (unverifiable whether Bing Webmaster Tools is set up). Sitemap exists but with frozen 2018 lastmod dates, which degrades Bing's crawl prioritization. No evidence of active Bing Webmaster Tools optimization. Bing index status is unknown but likely suboptimal given the stale sitemap signals. |
| Content Preferences | 10/30 | Content does not consistently answer questions directly -- product pages are marketing-focused rather than informational. No clear Q&A structures detected. Limited authoritative sourcing or citations on claims. Professional tone is adequate but content lacks the structured, factual, directly-answerable format that Copilot prefers. For enterprise/workplace queries about water filtration systems for offices or businesses (Copilot's primary context), there is some B2B content but it is not prominently structured. |
| Microsoft Ecosystem | 8/20 | LinkedIn company page EXISTS (linkedin.com/company/h-preiss-international) with posts and employee profiles -- this is positive. No GitHub presence (not expected for this business type). No Microsoft-related integrations or partnerships detected. LinkedIn activity appears moderate with some content posts. The LinkedIn presence is the strongest Microsoft ecosystem signal. |
| Technical Signals | 5/20 | Avada theme is known for heavy JavaScript rendering, which can limit Bing's crawl efficiency. No Bing-specific structured data optimizations detected. Mobile optimization likely present (Avada is responsive) but could not verify Core Web Vitals. HTML semantics are weak due to Avada's div-heavy rendering approach. Page load indicators suggest heavy CSS/JS payload (multiple custom icon font families, Google Fonts, compiled Avada styles). |

**Optimization Actions:**

1. **Implement IndexNow protocol.** Install the IndexNow WordPress plugin or manually configure IndexNow by: (a) generating an API key at indexnow.org, (b) uploading the key file to hpreiss.de root directory, (c) configuring automatic URL submission when content is published or updated. This ensures Bing immediately discovers content changes rather than waiting for periodic crawls with the stale sitemap.

2. **Verify site in Bing Webmaster Tools and submit accurate sitemap.** Register hpreiss.de in Bing Webmaster Tools (webmaster.bing.com), add the msvalidate.01 meta tag, and submit the corrected XML sitemap (with accurate lastmod dates). Review Bing's crawl reports to identify any indexing issues. Configure Bing's URL submission API for priority pages.

3. **Optimize LinkedIn company page for entity recognition.** Ensure the LinkedIn company page has: complete company description (in both German and English), industry classification (Environmental Services / Water Treatment), company size, founding year (1995), headquarters address, logo, cover image, and regular content posts (at least 2x/month). LinkedIn is Copilot's strongest entity validation source outside of Bing's own index. Add the LinkedIn URL to the website's Organization schema sameAs property.

---

### Cross-Platform Synergies

Actions that improve multiple platforms simultaneously:

1. **Create Wikidata entry for H.Preiss International** -- Impacts: ChatGPT Web Search, Google Gemini, Bing Copilot, Perplexity AI. A Wikidata entry is the single highest-ROI action. It feeds Google's Knowledge Graph (Gemini), provides ChatGPT's primary entity recognition signal, gives Perplexity a structured entity reference, and strengthens Bing's entity understanding. Estimated effort: 2-3 hours.

2. **Fix sitemap lastmod timestamps** -- Impacts: Google AI Overviews, Perplexity AI, Bing Copilot, Google Gemini. All crawlers check sitemap freshness. The frozen 2018 dates are actively harmful across every platform. A WordPress sitemap plugin fix takes under 1 hour.

3. **Add sameAs schema linking to all external profiles** -- Impacts: ChatGPT Web Search, Google Gemini, Bing Copilot. Connecting the Organization schema to LinkedIn, Facebook, Instagram, Crunchbase, TheOrg, and Wikidata creates a verified entity web that all platforms use for entity disambiguation.

4. **Deploy llms.txt file** -- Impacts: ChatGPT Web Search, Perplexity AI, Google Gemini. Provides structured business context for AI systems. Low effort (1-2 hours to create and deploy).

5. **Add Product schema to all product pages** -- Impacts: Google AI Overviews, Google Gemini, Bing Copilot. Structured product data improves rich result eligibility and AI understanding of product offerings.

---

### Priority Actions (All Platforms)

1. **[CRITICAL] Fix XML sitemap lastmod dates -- currently all frozen at 2018-08-30** -- Affects: All 5 platforms -- Effort: Low (install/configure sitemap plugin, 1 hour). Every AI crawler interprets this as "no content updated in 8 years." This is actively suppressing crawl priority and freshness signals across all platforms.

2. **[CRITICAL] Create Wikidata entry for H.Preiss International** -- Affects: ChatGPT, Gemini, Bing Copilot, Perplexity -- Effort: Low-Medium (2-3 hours). Without any Wikipedia/Wikidata presence, the brand effectively does not exist as a recognized entity for AI systems. The company has strong qualifying attributes: 30+ year history, named founder, physical headquarters, international operations.

3. **[HIGH] Add Product schema (JSON-LD) to all product pages** -- Affects: Google AIO, Gemini, Bing Copilot -- Effort: Medium (template modification in Avada theme, 4-6 hours). Zero Product schema currently exists. Each product page should include: Product type, name, description, brand, offers (price, currency, availability), and image. This unlocks rich results and structured AI understanding of the product catalog.

4. **[HIGH] Add sameAs properties to Organization schema** -- Affects: ChatGPT, Gemini, Bing Copilot -- Effort: Low (30 minutes). Add array of URLs: LinkedIn, Facebook, Instagram, Crunchbase, TheOrg, future Wikidata entry. Currently the Organization schema contains no external entity links.

5. **[HIGH] Deploy llms.txt at hpreiss.de/llms.txt** -- Affects: ChatGPT, Perplexity, Gemini -- Effort: Low (1-2 hours). Include: company identity, founding year, product portfolio (water filters, activators, E-Smog protection, hydrogen water), service area (DACH region), key differentiators, and links to primary content sections.

6. **[HIGH] Implement FAQPage schema with structured Q&A content** -- Affects: Google AIO, ChatGPT, Perplexity -- Effort: Medium (4-8 hours). Create a proper FAQ page with 15-20 common questions about water filtration in Germany, each with a concise answer paragraph and FAQPage JSON-LD schema. Questions should match real search queries: "Ist ein Wasserfilter sinnvoll?", "Was filtert ein Wasserfilter?", "Wie oft muss man Wasserfilter wechseln?"

7. **[HIGH] Create Trustpilot and ProvenExpert profiles** -- Affects: Perplexity, ChatGPT, Bing Copilot -- Effort: Low to set up (1 hour), Medium for review collection (ongoing). Leverage the existing 108 Google reviews by redirecting some customers to these platforms. Both are heavily indexed by AI systems for brand validation.

8. **[MEDIUM] Implement IndexNow protocol for Bing** -- Affects: Bing Copilot -- Effort: Low (WordPress plugin, 30 minutes). Ensures immediate URL discovery when content changes.

9. **[MEDIUM] Build Reddit presence in German-language subreddits** -- Affects: Perplexity, ChatGPT -- Effort: Medium-High (ongoing, 2-4 hours/month). Authentic participation in water quality discussions. Even minimal presence vastly improves Perplexity's ability to validate the brand.

10. **[MEDIUM] Create and embed YouTube product videos** -- Affects: Google Gemini, Google AIO -- Effort: High (video production). Product demonstrations, installation guides, and water quality comparisons on a branded YouTube channel feed directly into Gemini's multi-source understanding.

---

## Detailed Findings: External Brand Presence

### Platform Presence Matrix

| Platform | Status | Details |
|---|---|---|
| Wikipedia | NOT PRESENT | No article in any language |
| Wikidata | NOT PRESENT | No entity entry |
| LinkedIn | PRESENT | linkedin.com/company/h-preiss-international -- active with posts |
| Facebook | PRESENT | facebook.com/h.preissinternational -- 1,431 likes, active |
| Instagram | PRESENT | @h.preiss_international -- 1,401 followers, 445 posts |
| YouTube | UNCLEAR | Channel reportedly exists but no videos surfaced in search |
| Twitter/X | PRESENT | @TrinkWasReines (linked to trink-was-reines.de brand) |
| Reddit | NOT PRESENT | Zero mentions found |
| Trustpilot | NOT PRESENT | No company profile |
| ProvenExpert | NOT PRESENT | No company profile |
| Google Business | PRESENT | 108 reviews, 4.6/5 stars -- STRONGEST external signal |
| Crunchbase | PRESENT | Basic profile at crunchbase.com/organization/h-preiss-international |
| TheOrg | PRESENT | Org chart page at theorg.com/org/h-preiss-international |
| Aroundhome | PRESENT | 17 reviews, 3.7/5 stars |
| gutefrage.net | PRESENT | Discussion thread from 2010, 16 answers (stale) |
| gesundheitsfrage.net | PRESENT | Discussion thread (stale) |
| Webwiki | PRESENT | Listed but no user reviews |
| wlw.de | PRESENT | B2B directory listing |
| 11880.com | PRESENT | Business directory listing |

### Third-Party Content Assessment

| Source | Type | Sentiment | Recency |
|---|---|---|---|
| gutefrage.net | Forum discussion | Mixed (positive majority, one strong negative at 69 upvotes) | 2010-2015 (STALE) |
| gesundheitsfrage.net | Q&A | Neutral inquiry | Unknown (STALE) |
| trink-was-reines.de | Company-owned info site | Positive (owned property) | Active |
| trinkwasser-info.at | Company-owned Austrian site | Positive (owned property) | Active |
| zpmed.de | Partner/reference site | Positive recommendation | Unknown |
| aqua-spin.com | Product/subsidiary site | Positive (owned property) | Active |
| bluespring24.com | Product site | Positive (associated) | Active |
| wasser-shopping.de | Company online shop | Neutral (commerce) | Active |
| NoeN.at (Austrian newspaper) | News article | Skeptical ("Wie sinnvoll sind Wasserfilter?") | Unknown |
| schlossrudolfshausen.de | Blog article reference | Positive mention | Unknown |
| Aroundhome | Review platform | Mixed (3.7/5, 17 reviews) | Active |

### Key Observation: Entity Fragmentation

H.Preiss International operates under multiple brand names and domains:
- **hpreiss.de** (main corporate site)
- **trink-was-reines.de** (informational/marketing site)
- **trinkwasser-info.at** (Austrian market)
- **wasser-shopping.de** (online shop)
- **aqua-spin.com** (product-specific site)
- **bluespring24.com** (product-specific site)

This fragmentation dilutes entity recognition for AI systems. When AI platforms try to understand "H.Preiss International," signals are scattered across 6+ domains. Consolidating schema markup with consistent Organization schema and sameAs cross-references across all properties would significantly strengthen entity recognition.

---

## Technical Infrastructure Notes

| Element | Status | Impact |
|---|---|---|
| CMS | WordPress + Avada/Fusion | Heavy JS rendering limits AI crawler extraction |
| robots.txt | Permissive (only /int/ and price PDFs blocked) | Positive -- no AI crawler blocks |
| AI Crawler Blocks | NONE | All AI bots allowed (GPTBot, OAI-SearchBot, PerplexityBot, etc.) |
| llms.txt | NOT PRESENT | Missing at both /llms.txt and /.well-known/llms.txt |
| Sitemap | Present but ALL lastmod = 2018-08-30 | CRITICAL -- signals stale content to all crawlers |
| Schema Types Present | LocalBusiness, Organization, WebSite, WebPage, Article, Person | Basic coverage but missing Product, FAQPage, HowTo, Review |
| Schema Types Missing | Product, FAQPage, HowTo, AggregateRating, Review, BreadcrumbList | Critical gaps for AI understanding |
| hreflang | NOT PRESENT | No multilingual markup despite English URL path existing |
| SSL | HTTPS active | Standard |
| English Version | Partial (hpreiss.de/en/) | No hreflang tags, unclear coverage |
| Content Rendering | CSS/JS heavy (Avada Fusion Builder) | May limit what non-JS crawlers extract |

---

## Score Methodology

Scores use the weighted criteria defined per platform:

- **0-20:** Critical -- Fundamental gaps prevent AI platform visibility
- **21-40:** Poor -- Significant deficiencies across multiple signal categories
- **41-60:** Fair -- Basic presence with notable improvement areas
- **61-80:** Good -- Solid optimization with refinement opportunities
- **81-100:** Excellent -- Well-optimized for the specific AI platform

The Platform Readiness Average of **34/100** reflects a site that has open crawler access and some Google ecosystem presence (GBP), but is severely lacking in structured data, entity recognition, community validation, content freshness signals, and cross-platform brand presence. The most impactful improvements are low-effort infrastructure fixes (sitemap, schema, Wikidata, llms.txt) rather than content overhauls.
