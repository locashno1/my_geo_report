# Technical SEO & GEO Audit: hpreiss.de

**Audit Date:** 2026-04-02
**Target URL:** https://hpreiss.de/
**Business:** H.Preiss International -- German water filtration, activation & harmonization
**Platform:** WordPress (Avada/Fusion Builder theme) with Rank Math SEO
**Language:** German (de-DE)

---

## Technical Foundations

**Technical Score: 58/100** -- Fair

The site has a solid WordPress/Avada foundation with server-side rendered content, but suffers from significant issues: a stale legacy sitemap, missing robots.txt sitemap reference, incomplete security headers, massive inline CSS bloating page weight, schema language misconfiguration (en-US instead of de-DE), and missing structured data types (FAQPage, breadcrumbs). The core content IS accessible to AI crawlers, which is the most critical factor.

---

### Score Breakdown

| Category | Score | Weight | Weighted | Status |
|---|---|---|---|---|
| Server-Side Rendering | 72/100 | 25% | 18.0 | MEDIUM RISK |
| Meta Tags & Indexability | 55/100 | 15% | 8.3 | NEEDS WORK |
| Crawlability | 45/100 | 15% | 6.8 | POOR |
| Security Headers | 35/100 | 10% | 3.5 | POOR |
| Core Web Vitals Risk | 40/100 | 10% | 4.0 | HIGH RISK |
| Mobile Optimization | 70/100 | 10% | 7.0 | FAIR |
| URL Structure | 75/100 | 5% | 3.8 | GOOD |
| Response & Status | 80/100 | 5% | 4.0 | GOOD |
| Additional Checks | 55/100 | 5% | 2.8 | FAIR |
| **TOTAL** | | **100%** | **58.2** | **FAIR** |

---

### Server-Side Rendering Assessment

**Status:** MEDIUM risk
**Rendering Type:** SSR (Server-Side Rendered via WordPress/Avada Fusion Builder)
**Framework Detected:** WordPress 6.x + Avada Theme (Fusion Builder) + Rank Math SEO

#### Detailed Findings

**POSITIVE: Core content IS server-side rendered.** WordPress with Avada/Fusion Builder generates fully rendered HTML on the server. Verification through the WordPress REST API confirms that all page content -- headings, paragraphs, product descriptions, images with alt text, and internal links -- is present in the initial HTML response. This means AI crawlers (GPTBot, ClaudeBot, PerplexityBot) CAN access the substantive page content.

**Homepage SSR content confirmed:**
- Hero text: "Wasser, das die Welt verandert -- voller Energie, Reinheit und Lebenskraft."
- Three core service pillars: FILTERN, AKTIVIEREN, HARMONISIEREN
- Approximately 1,200+ words of crawlable text
- Internal links to /produkte/, /uberuns/, /referenzen/, /wasser-wissen/, /karriere/
- Images with descriptive alt text (e.g., "Produktfoto der H.Preiss Artesia 24 Membran-Technologie")

**Products page SSR content confirmed:**
- Six product categories with descriptions (Filteranlagen, aquaSpin, HELIO, Wasserstoff-Wasser, Aragonator)
- Images with responsive srcset attributes
- Marketing copy about each product line

**Wasser & Wissen page SSR content confirmed:**
- Nine educational content boxes (microplastics, nitrates, bacteria, heavy metals, etc.)
- Technical explanations of reverse osmosis
- Approximately 800+ words of crawlable text

**CONCERN: Massive inline CSS obscures content.** Avada theme inlines an enormous CSS block (estimated 200KB+) in the `<head>` before any body content. This includes:
- Multiple custom icon font @font-face declarations (hp-kreis-dreieck-quadrat, hosting-template, business, fitness, Marketing-Bold, Ecommerce-Square, wedding, and more)
- Hundreds of CSS custom properties
- Complete Fusion Builder component styles

While this does not prevent AI crawlers from accessing the content (they parse the full HTML), it dramatically increases the HTML document size and may cause some crawlers to truncate their processing before reaching the body content.

**CONCERN: FAQ content architecture.** The site uses Avada's built-in `avada_faq` custom post type with 69 FAQ items, but these are individual pages at `/faq-items/[slug]/` rather than being aggregated on a single FAQ page with toggle/accordion elements. The `/faq/` URL redirects to `/wasser-wissen/`, which is an educational page without FAQ-structured content.

**Score rationale (72/100):** Content is server-rendered (strong positive), but the massive CSS payload, lack of consolidated FAQ page with FAQPage schema, and page weight concerns reduce the score.

---

### Crawlability & Indexability

**Robots.txt:** Found -- Minimal restrictions, but missing critical sitemap reference
**XML Sitemap:** TWO sitemaps found -- one stale, one current (conflict)
**Meta Robots:** Indexable (no noindex directives detected)
**Canonical:** Present via Rank Math (self-referencing on checked pages)

#### Robots.txt Analysis

```
User-agent: *
Disallow: /int/
Disallow: /wp-content/Preisubersicht/
Disallow: /wp-content/Preisubersicht/*.pdf$
Disallow: /wp-content/Preisubersicht/Preisuebersicht_aquaSlim24.pdf
Disallow: /wp-content/Preisubersicht/Preisuebersicht_artesia24_2024.pdf
Disallow: /wp-content/Preisubersicht/Preisuebersicht_iCube24.pdf
Disallow: /wp-content/Preisubersicht/Preisubersicht GreenSpring24_2024.pdf
Disallow: /wp-content/Preisubersicht/Preisubersicht_lafuente_BLUE.pdf
```

**Issues identified:**
1. **NO sitemap reference** -- robots.txt does not include a `Sitemap:` directive pointing to the sitemap index. This is a missed opportunity for crawler discovery.
2. **NO AI crawler-specific rules** -- No blocks for GPTBot, ClaudeBot, CCBot, PerplexityBot, Google-Extended, Bytespider, or ChatGPT-User. This is POSITIVE for GEO -- AI crawlers have full access.
3. **Redundant PDF rules** -- The wildcard `*.pdf$` pattern already covers the individual PDF disallows. The regex syntax (`$`) is non-standard for robots.txt (only Google supports it).
4. **URL encoding issue** -- The path `/wp-content/Preisubersicht/` contains a German umlaut (u) that may not be correctly handled by all crawlers.
5. **No crawl-delay** -- Good. No unnecessary throttling.
6. **No WordPress admin blocking** -- `/wp-admin/` is not blocked, though this is low-priority since WordPress handles this via authentication.

#### XML Sitemap Analysis

**CRITICAL: Two competing sitemaps exist.**

**Sitemap 1: `/sitemap.xml` (LEGACY/STALE)**
- 201 URLs
- ALL entries have the same `lastmod`: 2018-08-30T08:24:14+00:00 (nearly 8 years old!)
- Contains outdated URLs: portfolio items, event pages from 2018-2019, author archives
- Contains priority values (0.11 to 1.00) -- deprecated by Google
- NOT generated by Rank Math
- Likely a leftover from a previous SEO plugin or manual creation

**Sitemap 2: `/sitemap_index.xml` (CURRENT -- Rank Math)**
- Sitemap index with 4 child sitemaps:
  - `post-sitemap.xml` -- 6 posts (lastmod: 2026-03-17)
  - `page-sitemap.xml` -- 47 pages (lastmod: 2026-04-02)
  - `avada_portfolio-sitemap.xml` -- portfolio items (lastmod: 2024-09-20)
  - `avada_faq-sitemap.xml` -- 69 FAQ items (lastmod: 2025-12-08)
- Total: ~122+ URLs with current lastmod dates
- Properly formatted XML
- Generated by Rank Math SEO Plugin

**Problems:**
1. The stale `/sitemap.xml` with 201 URLs from 2018 is misleading crawlers with outdated information
2. Neither sitemap is referenced in robots.txt
3. The Rank Math sitemap has only 47 pages vs. the legacy's 201 URLs, meaning many old URLs may be orphaned or 404ing
4. The homepage appears in both sitemaps

**Score rationale (45/100):** Open AI crawler access is excellent, but the dual-sitemap conflict, missing robots.txt sitemap reference, and stale legacy sitemap are significant crawlability issues.

---

### Meta Tags Audit

| Tag | Status | Value/Issue |
|---|---|---|
| Title | Present | "H.Preiss \| Wasser filtern & energetisch aktivieren" (52 chars -- good length) |
| Description | Present | "Wasser neu erleben: H.Preiss Wasserfilter mit Wasseraktivierung und Harmonisierung -- fur spurbar mehr Wohlbefinden." (~115 chars -- could be longer) |
| Canonical | Present | Self-referencing via Rank Math (confirmed on homepage) |
| Viewport | Present | `width=device-width, initial-scale=1` (correct) |
| Language | ISSUE | `<html lang>` attribute not confirmed; JSON-LD uses `"inLanguage":"en-US"` which is WRONG for a German site |
| Open Graph | Partial | og:type, og:title, og:description, og:url present on products page; not confirmed on all pages |
| Twitter Card | Missing | No Twitter Card tags detected on any checked page |
| Hreflang | Missing | No hreflang tags (appropriate if site is German-only) |
| Robots (meta) | Not present | No meta robots tag (defaults to index,follow -- correct) |

#### Key Issues

1. **CRITICAL: inLanguage set to "en-US" in ALL JSON-LD schema** -- Every page's structured data declares the content language as English (en-US) when the site is entirely in German. This sends conflicting signals to search engines and AI systems about the content language.

2. **Meta description too short** -- At ~115 characters, the homepage description underutilizes the available ~160 character space.

3. **Missing Twitter Card tags** -- No twitter:card, twitter:title, twitter:description, or twitter:image on any page.

4. **Products page** -- Has OG tags present (good), title "Wasserfilter- & Regenerationssysteme | H.Preiss" (good length and keyword inclusion).

5. **Wasser & Wissen page** -- Description is only "Jetzt Wassercheck starten" (23 chars) -- far too short and not descriptive of the educational content.

6. **Impressum page** -- Description is just "Impressum" (9 chars) -- effectively missing.

**Score rationale (55/100):** Core meta tags (title, description, canonical, viewport) are present on most pages, but the language misconfiguration, missing Twitter cards, and several pages with inadequate descriptions reduce the score significantly.

---

### Security Headers

| Header | Status | Value |
|---|---|---|
| HTTPS | Yes | Site loads over HTTPS |
| HSTS | Unknown | Not confirmed in available data (likely missing based on typical WordPress hosting) |
| CSP | Missing | No Content-Security-Policy detected |
| X-Frame-Options | Unknown | Not confirmed (likely missing) |
| X-Content-Type-Options | Unknown | Not confirmed (likely missing) |
| Referrer-Policy | Missing | No referrer-policy meta tag or header detected |
| Permissions-Policy | Unknown | Not confirmed (likely missing) |

#### Additional Security Findings

1. **WordPress REST API fully exposed** -- The WP REST API at `/wp-json/` is publicly accessible without authentication, exposing:
   - Full page content, titles, and IDs
   - Author information and user IDs
   - Plugin namespace list (reveals Fluent Forms, Rank Math, Event Calendar Pro, Real Media Library, Contact Form 7, Instagram integration)
   - Form IDs and configurations
   - Revision history endpoints

2. **Plugin/technology disclosure** -- The REST API namespaces reveal the complete technology stack:
   - `rankmath/v1` (SEO plugin)
   - `contact-form-7/v1` (forms)
   - `fluentform/v1` (forms)
   - `tribe/events/v1` (events calendar)
   - `real-media-library/v1` (media management)
   - Facebook tracking integration

3. **PixelYourSite analytics** -- Version 11.1.5 (Free version) is disclosed in a console.log statement, revealing exact plugin version.

**Score rationale (35/100):** HTTPS is present (avoids the -30 critical penalty), but no other security headers were confirmed. The fully exposed REST API with detailed technology stack disclosure is a significant security concern. Estimated deductions: -10 (no HSTS), -10 (no CSP), -5 (no X-Frame-Options), -5 (no X-Content-Type-Options), -5 (no Referrer-Policy), -3 (no Permissions-Policy), -5 (exposed REST API).

---

### Core Web Vitals Risk Assessment

| Vital | Risk Level | Indicators Found |
|---|---|---|
| LCP | HIGH | Massive inline CSS in head (~200KB+), multiple @font-face with font-display:block, no preload hints for critical resources, video hero banner on homepage |
| INP | MEDIUM | PixelYourSite analytics loaded synchronously, Fluent Forms JS, no async/defer observed on scripts, modal triggers for forms |
| CLS | MEDIUM | Images use contain-intrinsic-size (3000x1500px) but explicit width/height not confirmed on all images, font-display:block causes invisible text, no aspect-ratio attributes observed |

#### Detailed LCP Risk Analysis

**font-display: block on ALL custom icon fonts** -- This is a significant issue. The following fonts all use `font-display: block`:
- hp-kreis-dreieck-quadrat
- hosting-template
- business
- fitness
- Marketing-Bold
- Ecommerce-Square
- wedding

`font-display: block` means text remains INVISIBLE for up to 3 seconds while the font loads. For icon fonts this blocks rendering of icons. Combined with the massive inline CSS, this creates a substantial LCP risk.

**No resource preload hints detected** -- No `<link rel="preload">` for critical fonts, hero images, or above-the-fold resources.

**Video hero banner** -- The homepage features a video element in the hero section, which is a heavy LCP candidate.

**Massive inline CSS** -- Estimated 200KB+ of CSS inlined in the `<head>` blocks the parser from reaching body content. This is a significant render-blocking concern.

#### INP Risk Analysis

**Synchronous script loading** -- PixelYourSite and other analytics scripts appear to load without async/defer attributes.

**Fluent Forms** -- Contact and water-check modal forms require JavaScript initialization.

**Moderate DOM complexity** -- Fusion Builder generates deeply nested div structures typical of page builders.

#### CLS Risk Analysis

**contain-intrinsic-size usage** -- The CSS rule `contain-intrinsic-size: 3000px 1500px` on images with `sizes="auto"` suggests some layout shift prevention, but the values appear to be a blanket default rather than per-image sizing.

**font-display: block** -- While this prevents FOUT (flash of unstyled text), when the font finally loads after the block period, it can cause layout shift if the fallback font had different metrics.

**No explicit width/height on all images** -- Could not confirm dimension attributes on all image elements.

**Note:** This is a static HTML analysis. Actual Core Web Vitals measurements require Google PageSpeed Insights, CrUX data, or Lighthouse testing. These findings indicate RISK LEVEL, not measured performance.

**Score rationale (40/100):** Multiple high-risk LCP indicators (massive inline CSS, font-display:block, no preload hints, video hero), medium INP and CLS risks. The page weight from inline CSS alone is a significant performance concern.

---

### Mobile Optimization

**Status:** Partially Optimized

**Positive signals:**
- `<meta name="viewport" content="width=device-width, initial-scale=1">` present and correctly configured
- Avada/Fusion Builder uses responsive column layouts (50%/100% width variations detected)
- CSS flexbox and grid patterns present (`.fusion-menu display:flex`)
- Media queries present in compiled stylesheets
- Responsive srcset attributes on product images (confirmed via REST API)

**Concerns:**
- Massive page weight from inline CSS affects mobile load times on slower connections
- Multiple icon font families loaded (8+ custom fonts) increase download size
- No evidence of mobile-specific optimizations (e.g., different image sizes for mobile)
- Base font size not confirmed (Avada default may be adequate)
- Touch target sizing not verifiable from HTML analysis alone

**Score rationale (70/100):** Viewport tag and responsive framework are properly configured. Avada is inherently responsive. However, the page weight and font loading issues are more impactful on mobile devices.

---

### URL Structure

**Target URL:** `https://hpreiss.de/`

**Assessment:** Good with minor issues

**Positive patterns:**
- Clean, readable URLs: `/produkte/`, `/kontakt/`, `/karriere/`, `/referenzen/`
- Descriptive German-language slugs: `/wasser-wissen/`, `/produkte-filtern/`, `/produkte-filtern-gewerbe/`
- Consistent trailing slashes
- Lowercase throughout
- Hyphens for word separation
- HTTPS enforced
- Reasonable depth (mostly 1-2 levels)

**Issues found:**
1. **Inconsistent slug style** -- `/uberuns/` (no hyphens, missing umlaut) vs. `/wasser-wissen/` (properly hyphenated). Should be `/ueber-uns/` or `/unternehmen/`.
2. **Underscore in URL** -- `/artesia24_premium/` uses an underscore instead of a hyphen. Google treats underscores differently from hyphens.
3. **URL with underscore and mixed naming** -- `/wasser-check_steffen-kirchner/` mixes hyphens and underscores.
4. **Duplicate product pages** -- Both `/aragonator/` and `/aragonator-2/` exist, as do `/helio/` and `/helio-2/`. This suggests content versioning issues.
5. **Missing /faq/ page** -- The `/faq/` URL redirects to `/wasser-wissen/` rather than having a dedicated FAQ page, despite 69 FAQ items existing as individual posts.
6. **Test page exposed** -- `/test-fluentforms/` is a test page visible in the sitemap.

**Score rationale (75/100):** Generally clean URL structure with good hierarchy, but underscore usage, duplicate product slugs, and exposed test pages are issues.

---

### Structured Data (JSON-LD) Assessment

The site uses Rank Math's auto-generated JSON-LD structured data. Present on all checked pages:

**Schema types found:**
- `LocalBusiness` + `Organization` (combined type)
- `WebSite` with `SearchAction`
- `WebPage` with datePublished/dateModified
- `Article` with author, keywords, dates
- `Person` (author information)
- `ImageObject` (logo)

**Critical Issues:**

1. **inLanguage: "en-US" on ALL schema** -- Every schema block declares English as the content language. Must be changed to "de-DE" for this German-language site.

2. **Missing FAQPage schema** -- Despite having 69 FAQ items as Avada FAQ posts, there is no FAQPage structured data aggregating these Q&A pairs. This is a significant missed opportunity for rich results.

3. **Incomplete LocalBusiness schema** -- Missing critical fields:
   - `address` / `PostalAddress` (company address is on contact/impressum pages but not in schema)
   - `telephone` (+49 9846 9 77 93 0 exists on contact page but not in schema)
   - `geo` / `GeoCoordinates`
   - `priceRange`
   - `sameAs` (social media profiles)
   - `areaServed`

4. **Article schema on non-article pages** -- The homepage and product pages have Article schema, which is semantically incorrect. These should be WebPage only. Article schema should be reserved for blog posts.

5. **Missing BreadcrumbList schema** -- No breadcrumb structured data on any page.

6. **Missing Product schema** -- Product pages have no Product structured data (no name, description, brand, offers).

---

### Internationalization

**Status:** Not applicable (single-language site)

- No hreflang tags present -- appropriate for a German-only website
- The `/int/` directory is blocked in robots.txt, suggesting historical or planned international content
- **Critical issue:** The inLanguage in JSON-LD is set to "en-US" instead of "de-DE", which IS an internationalization problem even for a single-language site

---

### Additional Technical Checks

#### Duplicate Content Signals
- **Duplicate product pages:** `/aragonator/` and `/aragonator-2/`, `/helio/` and `/helio-2/` -- potential duplicate content if both contain similar products
- **Canonical tags present** via Rank Math (mitigates risk)
- **www vs non-www:** Not tested, but WordPress typically handles this via settings

#### Redirect Chains
- `/faq/` redirects to `/wasser-wissen/` (confirmed)
- `/unternehmen/` appears to redirect to homepage (confirmed -- not a separate page)
- `/service/` appears to redirect to `/wasser-wissen/` (confirmed)
- These redirects suggest the site context provided URLs that don't match the actual site structure

#### WordPress REST API Exposure
- Full REST API publicly accessible at `/wp-json/`
- Exposes 51 pages, 6 posts, 69 FAQ items
- Reveals complete technology stack via namespace listing
- **Recommendation:** Restrict REST API access to authenticated users or limit exposed endpoints

#### Resource Hints
- No `<link rel="preconnect">` detected
- No `<link rel="dns-prefetch">` detected
- No `<link rel="preload">` detected
- **Missing all performance-oriented resource hints**

#### Stale Content in Sitemap
- Legacy `/sitemap.xml` contains 201 URLs from 2018, many of which may be 404 or outdated:
  - Event pages from 2018-2019 (trade shows, seminars)
  - Author archive pages
  - Portfolio items
  - Old product URLs that may have changed

**Score rationale (55/100):** Several additional issues compound: duplicate product pages, unnecessary redirects from expected URLs, exposed REST API, no resource hints, and significant stale sitemap content.

---

### AI Crawler Access Summary

| Factor | Status | Detail |
|---|---|---|
| robots.txt AI blocks | NONE | All AI crawlers have full access |
| llms.txt | MISSING | No /llms.txt or /.well-known/llms.txt |
| Content SSR | YES | Core content server-rendered via WordPress/Avada |
| Content accessibility | MEDIUM | Content is in HTML but buried after ~200KB of inline CSS |
| Structured data quality | POOR | Wrong language (en-US), missing key schema types |
| FAQ accessibility | POOR | 69 FAQ items exist as individual posts, no aggregated FAQ page with FAQPage schema |
| Page text content | GOOD | Homepage ~1,200 words, product/educational pages have substantial content |

---

### Priority Actions

1. **[CRITICAL] Fix inLanguage in ALL JSON-LD schema** -- Change from "en-US" to "de-DE" across the entire site. This affects how search engines and AI systems categorize the content language. This is likely a Rank Math setting: Settings > General > Edit "Schema Templates" or the default language configuration. Every page's Organization, WebSite, WebPage, and Article schema currently declares the wrong language.

2. **[CRITICAL] Remove or redirect stale `/sitemap.xml`** -- Delete the legacy sitemap with 201 outdated URLs from 2018 and add a `Sitemap: https://hpreiss.de/sitemap_index.xml` directive to robots.txt pointing to the current Rank Math-generated sitemap index. The stale sitemap is actively misleading crawlers.

3. **[CRITICAL] Add sitemap reference to robots.txt** -- Add the line: `Sitemap: https://hpreiss.de/sitemap_index.xml` to the end of robots.txt. This is the primary mechanism for crawler discovery of the sitemap.

4. **[HIGH] Complete LocalBusiness schema** -- Add address (PostalAddress), telephone, geo coordinates, priceRange, and sameAs (social profiles) to the Organization/LocalBusiness schema. The data exists on the contact and impressum pages (Wasserallee 1-3, 91472 Ipsheim; +49 9846 9 77 93 0; HRA 12056; DE175501663) but is not in the structured data.

5. **[HIGH] Implement FAQPage schema** -- Create a consolidated FAQ page that pulls from the 69 Avada FAQ items and add FAQPage structured data with Question/Answer pairs. This enables rich results in Google and makes FAQ content easily parseable by AI systems.

6. **[HIGH] Reduce inline CSS payload** -- The ~200KB+ of inline CSS in the `<head>` is excessive. Consider:
   - Moving non-critical CSS to external stylesheets with `media="print"` + onload swap pattern
   - Removing unused icon font families (wedding, fitness, Marketing-Bold, Ecommerce-Square are unlikely to be used on a water filtration site)
   - Using Avada's Dynamic CSS option to generate external CSS files

7. **[HIGH] Fix font-display values** -- Change all icon fonts from `font-display: block` to `font-display: swap` (or `font-display: optional` for non-essential icons). Current setting causes invisible text for up to 3 seconds during font loading.

8. **[HIGH] Add resource preload hints** -- Add `<link rel="preload">` for critical fonts (Lato), hero images, and above-the-fold resources. Add `<link rel="preconnect">` for external font/resource domains.

9. **[HIGH] Restrict WordPress REST API** -- The fully exposed API at `/wp-json/` reveals the complete technology stack, user IDs, form configurations, and all content. Install a REST API restriction plugin or add code to `functions.php` to limit public access to authenticated users only.

10. **[MEDIUM] Create llms.txt file** -- Add an `/llms.txt` file describing the business, products, and key content for AI systems. This is a growing standard for AI crawler guidance.

11. **[MEDIUM] Fix meta descriptions** -- Several pages have inadequate descriptions:
    - Wasser & Wissen: "Jetzt Wassercheck starten" (23 chars) -- needs a proper 150-160 char description
    - Impressum: "Impressum" (9 chars) -- add actual description
    - Homepage: ~115 chars -- extend to use full 160-character space

12. **[MEDIUM] Add Twitter Card meta tags** -- No pages have twitter:card, twitter:title, twitter:description, or twitter:image tags. Add these for proper social sharing previews.

13. **[MEDIUM] Fix URL inconsistencies** -- Rename `/uberuns/` to a properly formatted slug (e.g., `/ueber-uns/`), fix `/artesia24_premium/` underscore to hyphen, resolve duplicate pages (`/aragonator/` vs `/aragonator-2/`, `/helio/` vs `/helio-2/`).

14. **[MEDIUM] Remove Article schema from non-article pages** -- Homepage and product pages should not have Article structured data. Configure Rank Math to use WebPage schema for pages and Article only for blog posts.

15. **[MEDIUM] Add BreadcrumbList schema** -- Implement breadcrumb structured data on all pages to improve SERP presentation and site hierarchy signals.

16. **[LOW] Add security headers** -- Configure the web server or a WordPress security plugin to add: Strict-Transport-Security, Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, and Permissions-Policy headers.

17. **[LOW] Remove test page from sitemap** -- Ensure `/test-fluentforms/` is either deleted, noindexed, or excluded from the Rank Math sitemap.

18. **[LOW] Clean up robots.txt** -- Remove redundant individual PDF disallow rules (the wildcard pattern covers them), fix potential umlaut encoding issue in the path, and add the sitemap reference.

---

### Technical Audit Data Sources

- Homepage HTML analysis via WebFetch
- robots.txt at https://hpreiss.de/robots.txt
- Legacy sitemap at https://hpreiss.de/sitemap.xml (201 URLs, 2018)
- Rank Math sitemap index at https://hpreiss.de/sitemap_index.xml (4 child sitemaps)
- Rank Math page sitemap at https://hpreiss.de/page-sitemap.xml (47 pages)
- Rank Math FAQ sitemap at https://hpreiss.de/avada_faq-sitemap.xml (69 FAQ items)
- WordPress REST API at https://hpreiss.de/wp-json/wp/v2/pages (51 pages)
- Individual page analysis: homepage, products, wasser-wissen, kontakt, impressum, datenschutz
- REST API content verification for SSR assessment
