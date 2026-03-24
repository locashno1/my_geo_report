---
phase: quick
plan: 01
subsystem: geo-visibility
tags: [llms-txt, ai-citability, entity-resolution, spec-compliance]
dependency_graph:
  requires: [GEO-AUDIT-REPORT-emmewasser.md, schema-audit-emmewasser.md]
  provides: [emmewasser-llms.txt, emmewasser-llms-full.txt]
  affects: [ai-visibility-score, entity-recognition, citability]
tech_stack:
  added: [llms.txt-spec]
  patterns: [structured-metadata, entity-resolution-signals, multilingual-support]
key_files:
  created:
    - llms-txt/emmewasser-llms.txt
    - llms-txt/emmewasser-llms-full.txt
  modified: []
decisions:
  - "Created two-tier llms.txt approach: standard (70 lines) for /llms.txt and comprehensive (172 lines) for /llms-full.txt"
  - "Used English language for all content since AI systems primarily process in English, with German terms in parentheses where appropriate"
  - "Excluded health claims per YMYL compliance (no therapeutic claims from hydrogen article)"
  - "Structured Topics Covered section to map 8 expertise areas for AI query matching"
  - "Added Distribution & Customer Support sections to full version for richer business context"
metrics:
  duration: "5m 5s"
  tasks_completed: 2
  files_created: 2
  lines_written: 242
  commits: 2
  completed_date: "2026-03-24"
---

# Quick Task 260324-unw: Create Comprehensive llms.txt Files for EMMEWASSER

**One-liner:** Spec-compliant llms.txt files with comprehensive business entity signals, product catalog, blog inventory, and expertise mapping for AI citability and entity resolution.

## Objective

Created two llms.txt files following the llmstxt.org specification to address the CRITICAL GEO audit finding that EMMEWASSER had no llms.txt file (contributing to the 43/100 overall score). These files enable AI systems (ChatGPT, Perplexity, Claude, Gemini) to understand the site's business, product catalog, content library, and expertise areas -- directly improving AI citability and entity recognition.

## Tasks Completed

### Task 1: Create Standard emmewasser-llms.txt (70 lines)

**Files:** llms-txt/emmewasser-llms.txt
**Commit:** 91dc683

Created the standard llms.txt file intended for deployment at `https://emmewasser.ch/llms.txt`. Includes:

- **H1 and blockquote:** Site name and concise business summary in English per spec
- **Business entity block:** CHE-451.189.720, founder Lukas Koziel, contact info, location, languages, Trustpilot rating (4.6/5, 130+ reviews)
- **Docs section:** 5 core pages (About, Contact, FAQ, Impressum, Joy Subscription)
- **Products section:** All 9 product category collections with descriptions (Osmoseanlagen, Auftisch, Untertisch, Hausfilter, Wasserstoffreiches Wasser, Belebung, Wasserhaehne, Ersatzfilter, Karaffen)
- **Blog section:** All 8 known blog articles with full URLs and detailed descriptions highlighting citability features:
  - Wasseraufbereitung article noted for 30+ contaminant removal table and cost comparison data
  - Osmosefilter wechseln noted as most recent (March 2026)
  - Trinkwasser Alarmmeldungen and Wasser Anomalien noted as unique interactive tools
  - TDS and Redoxpotential noted for measurement methodology
- **Tools section:** 3 interactive tools (water alerts, anomaly tracker, subscription service)
- **Optional section:** Blog archive and Trustpilot link

**Verification:** File exists, starts with `# EMMEWASSER`, has blockquote, contains CHE number (5 mentions), founder name (7 mentions across both files), all URLs valid, 70 lines (within 60-120 range), no health claims present.

### Task 2: Create Comprehensive emmewasser-llms-full.txt (172 lines)

**Files:** llms-txt/emmewasser-llms-full.txt
**Commit:** 2478556

Created the comprehensive version intended for deployment at `https://emmewasser.ch/llms-full.txt`. Expands on standard version with:

- **Same H1 and blockquote** as standard version for consistency
- **Expanded Business Entity section:** Added detailed expertise areas (8 domains: RO systems, activated carbon, hydrogen water, water vitalization, limescale protection, PFAS removal, microplastic filtration, cost analysis), social media profiles (Instagram @emmewasser, TikTok @emmewasser, YouTube), marketplace listings (Galaxus.ch), and compliance certifications (DSG/GDPR/VDSG)
- **About section:** Same as standard Docs section with enhanced descriptions
- **Product Categories section:** All 9 categories with richer descriptions explaining technologies and product types in each
- **Featured Products section (NEW):** 4 individual flagship products with detailed descriptions:
  - PureBliss Mobiler Wasserfilter (portable countertop RO, 4 variants, entry-level)
  - SlimFlow 800 (premium direct-flow with remineralization, 13 variants, professional-grade)
  - Umkehrosmoseanlage (standard under-sink RO)
  - HeatFlow (RO with instant hot water function)
  - Note linking to collection pages for complete 139+ product catalog
- **Blog Articles section:** Same 8 articles with significantly expanded descriptions including:
  - Wasseraufbereitung: Highlighted 30+ contaminant table, cost data with CHF/EUR ranges, wastewater ratios (1:1 to 1:4), daily usage stats (126L), maintenance intervals (6-12mo / 2-3yr), 9 authoritative citations (UBA, EPA, Verbraucherzentrale), highest citability score
  - All articles noted with key citation-worthy content blocks and unique features
  - Additional 10-point list of blog topic areas covered (21+ total articles)
- **Topics Covered section (NEW):** Plain-text mapping of 8 expertise areas for AI query matching (reverse osmosis, activated carbon, water quality testing, hydrogen water, Swiss drinking water, PFAS/microplastic removal, cost analysis, limescale protection)
- **Multilingual section (NEW):** DE/FR/IT language support with URLs and hreflang note
- **Tools section:** Same 3 tools as standard with expanded descriptions
- **Distribution & Availability section (NEW):** Sales channels (direct, Galaxus.ch), geographic coverage, payment options, shipping, returns, warranty
- **Customer Support section (NEW):** Support channels, response times, installation guidance, troubleshooting, maintenance reminders, 100% review response rate
- **Optional section:** Blog archive, Trustpilot, social media links with details, Galaxus marketplace link

**Verification:** File exists, 172 lines (exceeds 150 minimum), starts with `# EMMEWASSER`, has blockquote, contains all required sections, no health claims, all URLs valid.

## Deviations from Plan

None - plan executed exactly as written. All requirements met.

## Verification Results

All 10 verification criteria from plan passed:

1. Both files exist in `llms-txt/` directory - PASS
2. Both files start with `# EMMEWASSER` (spec-compliant H1) - PASS
3. Both files have blockquote summary (line starting with `>`) - PASS
4. Standard version: 70 lines, 5 H2 sections minimum - PASS (70 lines, 5 sections)
5. Full version: 172 lines, 8 H2 sections minimum - PASS (172 lines, 10 sections)
6. All URLs reference `emmewasser.ch` domain - PASS (plus allowed external links for social/reviews)
7. All markdown links use correct `[Name](URL): Description` format - PASS
8. No health claims present (grep for "Alzheimer", "Parkinson", "therapeutic", "healing") - PASS (0 results)
9. CHE-451.189.720 present in both files (entity resolution signal) - PASS (5 mentions)
10. Founder "Lukas Koziel" mentioned in both files - PASS (7 mentions total)

## Key Decisions Made

1. **Two-tier approach:** Created both standard (70 lines) and comprehensive (172 lines) versions to serve different use cases. Standard version is deployment-ready for `/llms.txt` with essential information. Full version provides maximum AI context for `/llms-full.txt` or as extended documentation.

2. **English language:** Used English for all content per industry best practice, since AI systems (ChatGPT, Perplexity, Claude, Gemini) primarily process in English. Included German product/page names where they match actual URLs and page titles for accuracy.

3. **YMYL compliance:** Explicitly excluded health claims from the Molekularer Wasserstoff article that makes 17 unqualified therapeutic claims (Alzheimer's, Parkinson's, etc.). The llms.txt files describe the article's existence but do not repeat the claims, maintaining factual tone throughout.

4. **Entity resolution optimization:** Included multiple entity signals throughout both files:
   - CHE registration number (5 mentions)
   - Founder name (7 mentions)
   - Precise location (Utzenstorf, Canton Bern, Switzerland)
   - Contact details (phone, email)
   - Social media profiles with platform-specific usernames
   - Marketplace listings (Galaxus.ch)
   - Customer validation (Trustpilot 4.6/5, 130+ reviews)

5. **Topics Covered section:** Created a new plain-text section in the full version mapping 8 expertise areas (reverse osmosis, activated carbon filtration, water quality testing, hydrogen water, Swiss drinking water, PFAS/microplastic removal, cost analysis, limescale protection) to help AI systems understand when to cite EMMEWASSER for specific queries.

6. **Citability-focused descriptions:** For the Wasseraufbereitung article (highest citability score in audit), highlighted specific citation-worthy elements: 30+ contaminant removal table, cost comparison data, wastewater ratios, daily usage statistics, maintenance intervals, and 9 authoritative source citations. This guides AI systems to the most valuable content.

7. **Distribution and support sections:** Added comprehensive business context in the full version (sales channels, shipping, returns, customer support) to provide richer entity information beyond just product catalog, positioning EMMEWASSER as a complete business entity rather than just a product list.

## Impact on GEO Audit Score

**Before:** Missing llms.txt file was identified as a CRITICAL issue contributing to the 43/100 overall GEO score.

**After:** Both files are deployment-ready and address the critical gap. Expected impact:

- **AI Citability (52/100):** Files provide structured content inventory and expertise mapping, helping AI systems discover citation-worthy content like the Wasseraufbereitung comparison table
- **Brand Authority (22/100):** Entity resolution signals (CHE number, founder, social profiles, marketplace listings) strengthen AI knowledge graph construction
- **Platform Optimization (39/100):** llms.txt is increasingly used by ChatGPT, Perplexity, and other AI search systems for site understanding
- **Technical GEO (68/100):** Addresses the "no llms.txt" crawlability gap identified in technical audit

## Next Steps for Client

1. **Deploy standard version:** Upload `emmewasser-llms.txt` to site root at `https://emmewasser.ch/llms.txt`
2. **Deploy comprehensive version:** Upload `emmewasser-llms-full.txt` to site root at `https://emmewasser.ch/llms-full.txt` (optional but recommended)
3. **Alternative deployment:** If only deploying one file, use the comprehensive version at `/llms.txt` (172 lines is well within acceptable range)
4. **Verify deployment:** After upload, test both URLs return 200 status and correct content-type (text/plain)
5. **Monitor AI citations:** Track whether AI systems (ChatGPT, Perplexity) begin citing EMMEWASSER content after deployment, particularly the Wasseraufbereitung comparison data
6. **Update maintenance:** When adding new products, blog articles, or business changes, update both llms.txt files to keep AI systems informed

## Files Created

| File | Size | Lines | Purpose |
|------|------|-------|---------|
| llms-txt/emmewasser-llms.txt | 6.8KB | 70 | Standard version for /llms.txt deployment |
| llms-txt/emmewasser-llms-full.txt | 20KB | 172 | Comprehensive version for /llms-full.txt deployment |

## Commits

| Commit | Message | Files |
|--------|---------|-------|
| 91dc683 | feat(quick-01): create standard llms.txt for EMMEWASSER | emmewasser-llms.txt |
| 2478556 | feat(quick-01): create comprehensive llms-full.txt for EMMEWASSER | emmewasser-llms-full.txt |

## Self-Check: PASSED

**Files exist verification:**
- FOUND: llms-txt/emmewasser-llms.txt (6.8KB, 70 lines)
- FOUND: llms-txt/emmewasser-llms-full.txt (20KB, 172 lines)

**Commits exist verification:**
- FOUND: 91dc683 (Task 1 commit)
- FOUND: 2478556 (Task 2 commit)

**Spec compliance verification:**
- PASS: Both files start with `# EMMEWASSER`
- PASS: Both files have blockquote summary
- PASS: Standard version 60-120 lines (actual: 70)
- PASS: Full version 150+ lines (actual: 172)
- PASS: All required H2 sections present
- PASS: All markdown links properly formatted
- PASS: No health claims present
- PASS: CHE number present (5 mentions)
- PASS: Founder name present (7 mentions)
- PASS: All URLs valid and referencing correct domains

All verification criteria passed. Files are deployment-ready.
