---
phase: quick
plan: 01
type: execute
wave: 1
depends_on: []
files_modified:
  - llms-txt/emmewasser-llms.txt
  - llms-txt/emmewasser-llms-full.txt
autonomous: true
requirements: [LLMS-TXT-01]
must_haves:
  truths:
    - "llms.txt file exists with correct spec-compliant format (H1, blockquote, H2 sections, markdown link lists)"
    - "All product categories with direct URLs are listed"
    - "All 21+ blog articles are individually referenced with descriptive notes"
    - "Business entity information (company, founder, CHE number, contact) is present for AI entity resolution"
    - "Both a standard llms.txt and a comprehensive llms-full.txt version exist"
  artifacts:
    - path: "llms-txt/emmewasser-llms.txt"
      provides: "Standard llms.txt with key pages and categories"
      min_lines: 60
    - path: "llms-txt/emmewasser-llms-full.txt"
      provides: "Comprehensive llms-full.txt with every product category, all blog articles, and detailed business context"
      min_lines: 150
  key_links: []
---

<objective>
Create two comprehensive llms.txt files for emmewasser.ch following the llmstxt.org specification.

Purpose: EMMEWASSER currently has no llms.txt file (identified as a CRITICAL issue in the GEO audit, scoring 43/100). This file helps AI systems (ChatGPT, Perplexity, Claude, Gemini) understand the site's business, product catalog, content library, and expertise areas -- directly improving AI citability and entity recognition.

Output: Two files in `llms-txt/` directory:
1. `emmewasser-llms.txt` -- Standard version with key sections (suitable for `/llms.txt` deployment)
2. `emmewasser-llms-full.txt` -- Comprehensive version with every page, product, and article individually linked (suitable for `/llms-full.txt` deployment)
</objective>

<execution_context>
@C:/Users/locash/.claude/get-shit-done/workflows/execute-plan.md
@C:/Users/locash/.claude/get-shit-done/templates/summary.md
</execution_context>

<context>
@C:/Daten/digiboost/GEO-Analyse/GEO-AUDIT-REPORT-emmewasser.md
@C:/Daten/digiboost/GEO-Analyse/schema-audit-emmewasser.md
@C:/Daten/digiboost/GEO-Analyse/geo-audit-data-emmewasser.json

The GEO audit report contains all necessary data:
- Full product catalog with URLs (Appendix A, product pages section)
- All 21+ blog article URLs with titles and topics
- All collection category URLs
- Business details (CHE-451.189.720, founded June 2023, Utzenstorf, Lukas Koziel)
- Contact info (support@emmewasser.ch, +41 78 268 78 19)
- Social profiles (Instagram, TikTok, YouTube)
- Trustpilot rating (4.6/5, 130+ reviews)
- Languages: DE (primary), FR (/fr/ prefix), IT (/it/ prefix)
- Key pages: About, Contact, Impressum, FAQ, Joy Subscription

llms.txt specification (from llmstxt.org):
- H1: Site/project name (required)
- Blockquote: Short summary with key info (optional but recommended)
- Content sections: Markdown paragraphs with detailed info
- H2 sections: File lists with markdown links `- [Name](URL): Description`
- "Optional" H2 section: URLs that can be skipped for shorter context
</context>

<tasks>

<task type="auto">
  <name>Task 1: Create standard emmewasser-llms.txt</name>
  <files>llms-txt/emmewasser-llms.txt</files>
  <action>
Create the standard llms.txt file following the llmstxt.org specification exactly. This is the version intended for deployment at `https://emmewasser.ch/llms.txt`.

**Format requirements (strict spec compliance):**
- Line 1: `# EMMEWASSER` (H1 -- site name)
- Lines 2-3: Blockquote with concise business summary in English (AI systems are primarily English-processing)
- After blockquote: A plain markdown paragraph section with key business facts (entity info for AI knowledge graphs)

**Required H2 sections with link lists:**

## Docs
Core informational pages:
- [About EMMEWASSER](https://emmewasser.ch/pages/uber-uns): Company background, founder Lukas Koziel, mission
- [Contact](https://emmewasser.ch/pages/contact): Customer support, phone, email, location
- [FAQ](https://emmewasser.ch/pages/avada-faqs): Frequently asked questions about water filtration and products
- [Impressum](https://emmewasser.ch/pages/impressum): Legal information, CHE-451.189.720

## Products
Product category collections (NOT individual products -- those go in the full version):
- [Osmoseanlagen / Reverse Osmosis Systems](https://emmewasser.ch/collections/osmoseanlagen): Countertop and under-sink RO systems
- [Auftisch / Countertop Systems](https://emmewasser.ch/collections/auftisch): Portable countertop water filters
- [Untertisch / Under-Sink Systems](https://emmewasser.ch/collections/umkehrosmoseanlagen): Built-in under-sink RO installations
- [Hausfilter und Kalkschutz / Whole House and Limescale Protection](https://emmewasser.ch/collections/hausfilter-und-kalkschutz): ScaleGuard and whole-house filtration
- [Wasserstoffreiches Wasser / Hydrogen Water](https://emmewasser.ch/collections/hydrogenes-wasser): H2Flow and VitH hydrogen water generators
- [Belebung / Water Vitalization](https://emmewasser.ch/collections/belebung): UMH water energizing devices
- [Wasserhaehne / Faucets](https://emmewasser.ch/collections/wasserhaehne): 3-way and 4-way faucets for RO systems
- [Ersatzfilter und Zubehoer / Filters and Accessories](https://emmewasser.ch/collections/zubehoer): Replacement filters, membranes, spare parts
- [Karaffen / Carafes](https://emmewasser.ch/collections/karaffen): Alladin and Cadus glass carafes and bottles

## Blog
Key editorial content -- include ALL 21+ blog articles from the audit report with descriptive notes. Reference the full URLs from the audit Appendix A. For each article include:
- Title in German (as on site)
- URL
- Brief description of what the article covers and why it is relevant

Articles to include (from audit data):
1. Wasseraufbereitung im Haushalt (household water treatment -- comparison of RO and activated carbon, 30+ contaminant removal table, cost comparisons)
2. Molekularer Wasserstoff Vorteile (molecular hydrogen benefits guide)
3. Wie kann ich Wasser filtern (how to filter water)
4. Wie oft sollte man Osmosefilter wechseln (osmosis filter replacement guide -- most recent, March 2026)
5. Wasser Anomalien in deiner Gemeinde (municipal water anomaly tracker -- unique tool)
6. Trinkwasser Alarmmeldungen (drinking water alert service -- unique tool)
7. TDS Wert zur Bestimmung der Wasserqualitaet (TDS measurement guide)
8. Redoxpotential und Trinkwasser (redox potential and drinking water)

Note: The audit identified 21+ articles but only listed 8 with full URLs. Include all 8 known articles with full URLs. Add a note that the full blog archive is at https://emmewasser.ch/blogs/blog.

## Tools
Unique interactive tools:
- [Trinkwasser Alarmmeldungen](https://emmewasser.ch/blogs/blog/trinkwasser-alarmmeldungen): Live Swiss drinking water alert monitoring service
- [Wasser Anomalien Tracker](https://emmewasser.ch/blogs/blog/wasser-anomalien-in-deiner-gemeinde-jetzt-live-verfolgen-1): Municipal water anomaly live tracking by community
- [Joy Subscription / Filter Abo](https://emmewasser.ch/pages/joy-subscription): Automatic filter replacement subscription service

## Optional
Secondary pages and resources:
- [Blog Archive](https://emmewasser.ch/blogs/blog): Complete list of all blog articles
- [Trustpilot Reviews](https://www.trustpilot.com/review/emmewasser.ch): 4.6/5 stars, 130+ customer reviews

**Business entity block (plain markdown paragraph after blockquote, before first H2):**
Include these facts for AI entity resolution:
- Full legal name: EMMEWASSER GmbH
- CHE number: CHE-451.189.720
- Founded: June 2023
- Location: Utzenstorf, Canton Bern, Switzerland
- Founder/Managing Director: Lukas Koziel
- Contact: support@emmewasser.ch, +41 78 268 78 19
- Languages: German (primary), French, Italian
- Trustpilot: 4.6/5 (130+ reviews)
- Industry: Water filtration, reverse osmosis, drinking water treatment
- Markets: Switzerland (primary), EU

**Language:** Write the file in English since llms.txt is consumed by AI systems that primarily process in English. Include German product/page names in parentheses or as the link text where they match the actual URL/page title.

**Do NOT include:**
- Marketing language or sales copy
- Health claims (YMYL risk identified in audit)
- Pricing (changes frequently)
- Competitor mentions
  </action>
  <verify>
    <automated>test -f "C:/Daten/digiboost/GEO-Analyse/llms-txt/emmewasser-llms.txt" && head -1 "C:/Daten/digiboost/GEO-Analyse/llms-txt/emmewasser-llms.txt" | grep -q "^# EMMEWASSER" && echo "PASS: File exists with correct H1" || echo "FAIL"</automated>
  </verify>
  <done>
  - File exists at llms-txt/emmewasser-llms.txt
  - Starts with `# EMMEWASSER` (H1)
  - Has blockquote summary
  - Has business entity paragraph with CHE number, founder, contact
  - Has H2 sections: Docs, Products, Blog, Tools, Optional
  - All product category collection URLs from the audit are linked
  - All 8 known blog article URLs are linked with descriptions
  - All links use valid markdown format `[Name](URL): Description`
  - File is 60-120 lines (concise but comprehensive)
  - No health claims, no pricing, no marketing language
  </done>
</task>

<task type="auto">
  <name>Task 2: Create comprehensive emmewasser-llms-full.txt</name>
  <files>llms-txt/emmewasser-llms-full.txt</files>
  <action>
Create the comprehensive full version following the same llmstxt.org specification. This version goes beyond the standard by including EVERY known page, individual flagship products, detailed topic coverage descriptions, and richer business context.

**Start with the same H1 and blockquote as the standard version.**

**Enhanced business entity section (plain markdown after blockquote):**
Expand the entity block with additional details:
- All info from standard version PLUS:
- Detailed expertise areas: reverse osmosis systems (Umkehrosmoseanlagen), activated carbon filtration (Aktivkohlefilter), hydrogen water generation (Wasserstoff-Wasser), water vitalization (Wasserbelebung), limescale protection (Kalkschutz), PFAS removal, microplastic filtration
- Available on: Galaxus.ch (Switzerland's largest online retailer)
- Social: Instagram (@emmewasser), TikTok (@emmewasser), YouTube
- Certifications/compliance: Swiss GmbH registered, DSG/GDPR/VDSG compliant

**H2 sections -- expanded from standard version:**

## About
Same as Docs in standard version but add:
- [Amortisationsrechner](https://emmewasser.ch/...): Cost calculator tool (if URL known, otherwise note existence)

## Product Categories
Same as Products in standard but with richer descriptions per category explaining what types of products and technologies are in each.

## Featured Products
Individual product pages with full URLs and descriptions. Include ALL products from audit Appendix A:
- [PureBliss Mobiler Wasserfilter](https://emmewasser.ch/products/purebliss-mobiler-wasserfilter): Portable countertop reverse osmosis system, from CHF 489, 4 variants
- [SlimFlow 800](https://emmewasser.ch/products/slimflow-800-premium-direct-flow-osmose-anlage-mit-intelligenter-remineralisierung): Premium direct-flow under-sink RO system with intelligent remineralization, 13 variants
- [Umkehrosmoseanlage](https://emmewasser.ch/products/umkehrosmoseanlage): Standard reverse osmosis system
- [HeatFlow](https://emmewasser.ch/products/heatflow-osmoseanlage-heisses-wasser-auf-knopfdruck): RO system with instant hot water function

Note: The audit mentions 139 product pages total. Include the 4 individually audited products above. Add a note linking to collection pages for complete catalog.

## Blog Articles
ALL blog articles with expanded descriptions including key topics covered, data points, and citation-worthy content blocks (reference the citability analysis from the audit):
- Include the Wasseraufbereitung article's note about the 30+ contaminant removal comparison table and cost comparison data
- Include the Osmosefilter wechseln article's note about maintenance intervals
- Include the TDS and Redoxpotential articles' notes about measurement methodology
- Include the Trinkwasser Alarmmeldungen and Wasser Anomalien articles' notes about being unique interactive tools

## Topics Covered
A plain-text section (NOT link list) describing the topical areas the site covers authoritatively. This helps AI systems understand when to cite EMMEWASSER:
- Reverse osmosis (Umkehrosmose): How it works, system comparison, maintenance, filter replacement
- Activated carbon filtration (Aktivkohlefilter): Technology explanation, contaminant removal capabilities
- Water quality testing: TDS measurement, redox potential, water anomaly detection
- Hydrogen water (Wasserstoff-Wasser): Molecular hydrogen in drinking water
- Swiss drinking water: Alert monitoring, municipal water quality tracking
- PFAS and microplastic removal: Filtration capabilities for emerging contaminants
- Cost of water filtration: Amortization, running costs vs. bottled water

## Multilingual
Note the site's language support:
- [German (default)](https://emmewasser.ch/): Primary language, all content
- [French](https://emmewasser.ch/fr/): Full French translation
- [Italian](https://emmewasser.ch/it/): Full Italian translation

## Tools
Same as standard version.

## Optional
- Blog archive link
- Trustpilot link
- Social media links (Instagram, TikTok, YouTube with full URLs from schema audit)

**Same language and content rules as Task 1 (English, no health claims, no pricing beyond example ranges, no marketing).**
  </action>
  <verify>
    <automated>test -f "C:/Daten/digiboost/GEO-Analyse/llms-txt/emmewasser-llms-full.txt" && wc -l "C:/Daten/digiboost/GEO-Analyse/llms-txt/emmewasser-llms-full.txt" | awk '{if ($1 >= 150) print "PASS: " $1 " lines"; else print "FAIL: only " $1 " lines"}'</automated>
  </verify>
  <done>
  - File exists at llms-txt/emmewasser-llms-full.txt
  - Minimum 150 lines (comprehensive coverage)
  - Same H1 and blockquote as standard version
  - Expanded business entity section with expertise areas, social profiles, marketplace listings
  - H2 sections: About, Product Categories, Featured Products, Blog Articles, Topics Covered, Multilingual, Tools, Optional
  - Individual flagship products linked (PureBliss, SlimFlow 800, HeatFlow, Umkehrosmoseanlage)
  - All 8+ blog articles with expanded descriptions referencing citability data from audit
  - Topics Covered section maps expertise areas for AI query matching
  - Multilingual section lists DE/FR/IT URLs
  - No health claims, no excessive marketing, factual tone throughout
  </done>
</task>

</tasks>

<verification>
1. Both files exist in `llms-txt/` directory
2. Both files start with `# EMMEWASSER` (spec-compliant H1)
3. Both files have blockquote summary (line starting with `>`)
4. Standard version: 60-120 lines, 5 H2 sections minimum
5. Full version: 150+ lines, 8 H2 sections minimum
6. All URLs reference `emmewasser.ch` domain
7. All markdown links use correct `[Name](URL): Description` format
8. No health claims present (grep for "Alzheimer", "Parkinson", "therapeutic", "healing")
9. CHE-451.189.720 present in both files (entity resolution signal)
10. Founder "Lukas Koziel" mentioned in both files
</verification>

<success_criteria>
- Two spec-compliant llms.txt files ready for client deployment
- Standard version covers all essential pages, product categories, and blog content
- Full version provides comprehensive AI context including individual products, topic mapping, and multilingual support
- Files are factual, entity-resolution-friendly, and free of YMYL health claims
- Client can deploy standard version at `/llms.txt` and full version at `/llms-full.txt`
</success_criteria>

<output>
After completion, create `.planning/quick/260324-unw-erstelle-ausf-hrliche-llms-txt-f-r-emmew/260324-unw-SUMMARY.md`
</output>
