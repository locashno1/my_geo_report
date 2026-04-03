## Schema & Structured Data

**Schema Score: 28/100** [Poor]

**Audit Date:** 2026-04-02
**Target:** https://hpreiss.de/
**Business:** H.Preiss International -- German water filtration, activation & harmonization company
**Platform:** WordPress (Avada/Fusion theme)
**Schema Generation:** Avada theme built-in or custom implementation (no dedicated SEO plugin like Yoast/RankMath detected)

---

### Detected Structured Data

**Total Schema Blocks Found:** 1 JSON-LD block per page (using @graph array with multiple entities)
**Format(s) Used:** JSON-LD exclusively
**Schema Types Present Across All Pages:** LocalBusiness+Organization, WebSite, WebPage, Article, Person, ImageObject

| # | Type | Format | Valid | Rich Result Eligible | Pages Found On |
|---|---|---|---|---|---|
| 1 | LocalBusiness + Organization | JSON-LD | Partial | Partial -- missing required properties | All pages (site-wide) |
| 2 | WebSite + SearchAction | JSON-LD | Yes | Yes (sitelinks search box) | Homepage only |
| 3 | WebPage | JSON-LD | Yes | N/A | All pages |
| 4 | Article | JSON-LD | Partial | No -- missing `image` on most pages | All pages |
| 5 | Person | JSON-LD | Partial | No -- incomplete | Content pages |
| 6 | ImageObject | JSON-LD | Yes | N/A | Select pages |

**Schema Types NOT Found (Critical Gaps):**
- Product (MISSING on all product pages)
- Offer / AggregateOffer (MISSING)
- FAQPage / Question+Answer (MISSING on FAQ/knowledge pages)
- BreadcrumbList (MISSING site-wide)
- Service (MISSING on service page)
- Review / AggregateRating (MISSING)
- speakable (MISSING)

---

### Validation Results

#### Schema Block 1: LocalBusiness + Organization (Site-Wide)

**Status:** Errors Found -- Multiple critical properties missing

| Property | Status | Value/Issue |
|---|---|---|
| @type | OK | `["LocalBusiness", "Organization"]` |
| @id | OK | `https://hpreiss.de/#organization` |
| name | OK | `"H.Preiss International"` |
| url | OK | `https://hpreiss.de` |
| email | OK | `info@hpreiss.de` |
| logo | OK | ImageObject with URL properly set |
| openingHours | WARNING | Format `"Monday,Tuesday,Wednesday,Thursday,Friday,Saturday,Sunday 09:00-17:00"` -- comma-separated days in single string is non-standard; should use `OpeningHoursSpecification` for clarity |
| description | MISSING | No `description` property -- critical for AI entity understanding |
| sameAs | MISSING | No social/platform links at all -- **most critical GEO gap** |
| address | MISSING | No `PostalAddress` -- required for LocalBusiness rich results |
| telephone | MISSING | No phone number |
| geo | MISSING | No `GeoCoordinates` -- important for local search |
| contactPoint | MISSING | No `ContactPoint` object |
| foundingDate | MISSING | No founding date |
| founder | MISSING | No founder information |
| areaServed | MISSING | No service area defined |
| priceRange | MISSING | No price range indicator |
| image | WARNING | References `#logo` only -- should include a photo of the business/premises |
| inLanguage | ERROR | Set to `"en-US"` but site is German (de-DE) |

**Rich Result Eligibility:** NOT eligible for LocalBusiness rich results due to missing `address`.

#### Schema Block 2: WebSite + SearchAction (Homepage)

**Status:** Valid with minor issues

| Property | Status | Value/Issue |
|---|---|---|
| @type | OK | `WebSite` |
| @id | OK | `https://hpreiss.de/#website` |
| url | OK | `https://hpreiss.de` |
| name | OK | `"H.Preiss International"` |
| alternateName | OK | `"H.Preiss International - Wasserfilter & Wasseraufbereitung"` |
| publisher | OK | References `#organization` |
| potentialAction | OK | SearchAction with proper target template |
| query-input | OK | `"required name=search_term_string"` |
| inLanguage | ERROR | `"en-US"` -- should be `"de-DE"` |

**Rich Result Eligibility:** Yes -- qualifies for sitelinks search box. Only present on homepage; correctly scoped.

#### Schema Block 3: WebPage (All Pages)

**Status:** Valid

| Property | Status | Value/Issue |
|---|---|---|
| @type | OK | `WebPage` |
| @id | OK | Unique per page |
| url | OK | Correct page URL |
| name | OK | Page title |
| datePublished | OK | ISO 8601 format |
| dateModified | OK | ISO 8601 format |
| isPartOf | OK | References `#website` |
| about | OK (homepage) | References `#organization` on homepage |
| primaryImageOfPage | OK (some pages) | References ImageObject |
| inLanguage | ERROR | `"en-US"` on all pages -- should be `"de-DE"` |
| description | MISSING | No page description on WebPage objects |

**Note:** On the /news/ page, the WebPage URL incorrectly points to `https://hpreiss.de/newsletteranmeldung-aktualsieren/` instead of `/news/`. This appears to be a routing or CMS configuration error.

#### Schema Block 4: Article (All Pages)

**Status:** Errors Found -- Inappropriate use on non-article pages

| Property | Status | Value/Issue |
|---|---|---|
| @type | WARNING | `Article` used on ALL pages including homepage, product pages, contact, service -- should only be on actual articles/blog posts |
| headline | OK | Present on all instances |
| datePublished | OK | ISO 8601 format |
| dateModified | OK | ISO 8601 format |
| author | PARTIAL | Referenced by @id to Person, but Person schema is incomplete |
| publisher | OK | References `#organization` |
| description | PARTIAL | Present but sometimes poor quality (e.g., `"Jetzt Wassercheck starten"` -- just a CTA, not a description) |
| image | MISSING | Not present on most Article instances or references an SVG icon instead of a real article image |
| mainEntityOfPage | OK | References WebPage |
| articleSection | MISSING | No topic categorization |
| wordCount | MISSING | No word count |
| inLanguage | ERROR | `"en-US"` -- should be `"de-DE"` |
| keywords | OK | Present on some pages with relevant terms |

**Rich Result Eligibility:** NOT eligible -- missing required `image` property (must be a representative image, not an SVG icon). Author entity incomplete.

#### Schema Block 5: Person (Content Pages)

**Status:** Errors Found -- Critically incomplete for E-E-A-T

| Property | Status | Value/Issue |
|---|---|---|
| @type | OK | `Person` |
| @id | OK | Unique author URL |
| name | PARTIAL | Some authors use first name only (`"Daniel"`) -- should be full name |
| url | OK | Links to author archive page |
| image | OK | Gravatar image |
| worksFor | OK | References `#organization` |
| sameAs | MISSING | No links to author's LinkedIn, Twitter, or other profiles |
| jobTitle | MISSING | No role/title specified |
| description | MISSING | No author bio |
| knowsAbout | MISSING | No expertise areas listed |

**Identified Authors:**
- `Daniel` (homepage) -- first name only, no credentials
- `Sybille Preiss` (product/knowledge pages) -- full name but no credentials
- `Tamas` (blog page) -- first name only, no credentials

---

### GEO-Critical Schema Assessment

| Schema | Status | GEO Impact | Notes |
|---|---|---|---|
| Organization + sameAs | Partial -- present but no sameAs | **Critical** | Organization exists but has zero cross-platform entity links. AI models cannot verify or link this entity to any external knowledge base. |
| Person (author) | Partial -- present but incomplete | **High** | Authors identified but lack sameAs, jobTitle, knowsAbout. AI models cannot verify author expertise or credentials. |
| Article + dateModified | Present with issues | **High** | Article used on all page types (incorrect). dateModified present. Description quality varies. Image property missing. |
| Product | **MISSING** | **Critical** | Product pages have NO Product schema at all. Zero product data in structured format for AI models. |
| FAQPage | **MISSING** | **High** | FAQ/knowledge content has no FAQPage schema. Questions and answers are not machine-readable. |
| BreadcrumbList | **MISSING** | **Medium** | No navigation hierarchy in structured data. AI models cannot understand site structure. |
| speakable | **MISSING** | **Medium** | No content sections marked for AI assistant readability. |
| WebSite + SearchAction | Present and valid | **Low** | Properly configured on homepage. |
| Service | **MISSING** | **Medium** | Service page has no Service schema. Services not machine-readable. |

---

### sameAs Entity Linking

**Current sameAs links found:** 0

This is the single most critical gap in the entire schema implementation. Without sameAs, AI models have no way to connect "H.Preiss International" on this website to any external knowledge source.

| Platform | Linked | URL |
|---|---|---|
| Wikipedia | No | Not linked |
| Wikidata | No | Not linked |
| LinkedIn | No | Not linked |
| YouTube | No | Not linked |
| Crunchbase | No | Not linked |
| Twitter/X | No | Not linked |
| Facebook | No | Not linked |
| Instagram | No | Not linked |
| GitHub | No | Not linked |

**Assessment:** Entity linking is completely absent. This is a zero-score area. AI models encountering "H.Preiss International" cannot verify the entity exists on any other platform. No social media links were found anywhere on the website either, suggesting the company may have limited external presence, but any existing profiles should be linked via sameAs.

---

### Deprecated/Restricted Schemas

| Schema | Status | Recommendation |
|---|---|---|
| None found | N/A | No deprecated or restricted schemas are present on the site |

The site does not use HowTo or FAQPage schemas, so there are no deprecation issues. However, this also means missed opportunities (FAQPage could still provide semantic value for AI models even without rich result eligibility).

---

### JavaScript Rendering Risk

**Schema Delivery Method:** Server-rendered (Low risk)

The JSON-LD blocks are present in the raw HTML `<head>` section, generated server-side by the WordPress/Avada theme. This is the correct approach:
- Google will process the schemas immediately without waiting for JavaScript rendering.
- AI crawlers (GPTBot, ClaudeBot, PerplexityBot) will see all structured data since they typically do not execute JavaScript.
- No JS-injection risk detected for schema markup.

**However:** The FAQ content on the /wasser-wissen/ page may be rendered via Avada toggles/accordions which could use JavaScript for display. Even if the HTML is server-rendered, the absence of FAQPage schema means this content is not structured for machine reading regardless.

---

### Critical Errors Summary

1. **inLanguage set to "en-US" on ALL schemas** -- The site is German (de-DE). This incorrect language declaration appears on every single schema entity across all pages. This directly misleads AI models about the content language.

2. **Article schema used on non-article pages** -- Homepage, product pages, contact page, and service pages all use Article schema. These are not articles. This dilutes the semantic value and confuses AI models about page purpose.

3. **No Product schema on product pages** -- The product pages (artesia24, aquattro24, bluespring24, hydropro24) contain zero Product, Offer, or pricing structured data. This is a fundamental e-commerce schema failure.

4. **No sameAs anywhere** -- Complete absence of cross-platform entity linking.

5. **No address in LocalBusiness** -- A LocalBusiness without an address cannot generate local rich results and provides incomplete entity data.

6. **WebPage URL mismatch on /news/ page** -- The WebPage @id and url point to `/newsletteranmeldung-aktualsieren/` instead of `/news/`, indicating a CMS configuration error.

---

### Schema Score Breakdown

| Component | Points Available | Points Earned | Notes |
|---|---|---|---|
| Organization/LocalBusiness | 20 | 8 | Present (10 pts possible), but no sameAs to any platform (0/10 for sameAs) -- partial credit for presence with missing required properties |
| Article/content schema | 15 | 6 | Present (8 pts) minus deductions for misuse on non-article pages, missing image, poor descriptions |
| Person schema for author | 15 | 4 | Present (8 pts possible) but missing sameAs, jobTitle, knowsAbout -- only basic name and worksFor |
| sameAs completeness | 15 | 0 | Zero platforms linked |
| speakable property | 10 | 0 | Not present |
| BreadcrumbList | 5 | 0 | Not present |
| WebSite + SearchAction | 5 | 5 | Present and properly configured on homepage |
| No deprecated schemas | 5 | 5 | Clean -- no deprecated schemas found |
| JSON-LD format | 5 | 5 | All schemas use JSON-LD exclusively (correct) |
| Validation (no errors) | 5 | 0 | Multiple errors: wrong inLanguage, Article misuse, missing required properties |
| **TOTAL** | **100** | **28** | |

---

### Recommended JSON-LD Templates

#### 1. Organization + LocalBusiness -- Enhanced with sameAs (REPLACE EXISTING)

This replaces the current incomplete Organization/LocalBusiness schema across all pages. All placeholder values marked with `[REPLACE: ...]` must be customized.

```json
{
  "@context": "https://schema.org",
  "@type": ["LocalBusiness", "Organization"],
  "@id": "https://hpreiss.de/#organization",
  "name": "H.Preiss International",
  "alternateName": "H.Preiss International - Wasserfilter & Wasseraufbereitung",
  "url": "https://hpreiss.de",
  "logo": {
    "@type": "ImageObject",
    "@id": "https://hpreiss.de/#logo",
    "url": "https://hpreiss.de/wp-content/uploads/Logo_HPreiss_2024_800x277_HP-Header.png",
    "contentUrl": "https://hpreiss.de/wp-content/uploads/Logo_HPreiss_2024_800x277_HP-Header.png",
    "width": 800,
    "height": 277,
    "caption": "H.Preiss International Logo"
  },
  "image": "https://hpreiss.de/wp-content/uploads/Logo_HPreiss_2024_800x277_HP-Header.png",
  "description": "H.Preiss International entwickelt und vertreibt Wasserfilter-Systeme mit Wasseraktivierung und Harmonisierung. Unsere Produkte filtern, beleben und energetisieren Trinkwasser fuer spuerbar mehr Wohlbefinden.",
  "email": "info@hpreiss.de",
  "telephone": "[REPLACE: +49 XXXX XXXXXXX]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[REPLACE: Strasse und Hausnummer]",
    "addressLocality": "[REPLACE: Stadt]",
    "postalCode": "[REPLACE: PLZ]",
    "addressRegion": "[REPLACE: Bundesland]",
    "addressCountry": "DE"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "[REPLACE: XX.XXXXXX]",
    "longitude": "[REPLACE: XX.XXXXXX]"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
      "opens": "09:00",
      "closes": "17:00"
    }
  ],
  "founder": {
    "@type": "Person",
    "name": "[REPLACE: Gruendername, z.B. Helmut Preiss]"
  },
  "foundingDate": "[REPLACE: YYYY]",
  "areaServed": {
    "@type": "Country",
    "name": "Germany"
  },
  "priceRange": "$$",
  "sameAs": [
    "[REPLACE: https://www.facebook.com/hpreiss.international]",
    "[REPLACE: https://www.instagram.com/hpreiss.international]",
    "[REPLACE: https://www.youtube.com/@hpreiss]",
    "[REPLACE: https://www.linkedin.com/company/hpreiss-international]",
    "[REPLACE: https://de.wikipedia.org/wiki/H.Preiss_International -- if exists]",
    "[REPLACE: https://www.wikidata.org/wiki/QXXXXXXX -- if exists]"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "contactType": "customer service",
    "telephone": "[REPLACE: +49 XXXX XXXXXXX]",
    "email": "info@hpreiss.de",
    "availableLanguage": ["German", "English"]
  },
  "knowsAbout": [
    "Wasserfilter",
    "Wasseraktivierung",
    "Wasserharmonisierung",
    "Umkehrosmose",
    "Trinkwasseraufbereitung",
    "Wasserstoffwasser"
  ]
}
```

**Implementation:** Replace the existing LocalBusiness+Organization block in the site-wide @graph array. Fill all `[REPLACE: ...]` fields with actual business data from the Impressum.

---

#### 2. Product Schema -- For Each Product Page

Add this to each product detail page (artesia24, aquattro24, bluespring24, hydropro24). Customize per product.

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "@id": "https://hpreiss.de/produkte/artesia24/#product",
  "name": "artesia24 premium",
  "description": "Wasserfilter-System mit Membran-Technologie (Umkehrosmose) und integrierter Wasseraktivierung durch aquaSpin-Technologie. Filtert Schadstoffe, Kalk und Verunreinigungen und belebt das Wasser fuer Premium-Trinkwasserqualitaet.",
  "image": [
    "https://hpreiss.de/wp-content/uploads/Artesia.jpg"
  ],
  "brand": {
    "@type": "Brand",
    "name": "H.Preiss International"
  },
  "manufacturer": {
    "@id": "https://hpreiss.de/#organization"
  },
  "category": "Wasserfilter & Wasseraufbereitung",
  "sku": "[REPLACE: Artikelnummer]",
  "offers": {
    "@type": "Offer",
    "url": "https://hpreiss.de/produkte/artesia24/",
    "priceCurrency": "EUR",
    "price": "[REPLACE: Preis als Zahl, z.B. 1299.00]",
    "priceValidUntil": "[REPLACE: 2026-12-31]",
    "availability": "https://schema.org/InStock",
    "seller": {
      "@id": "https://hpreiss.de/#organization"
    }
  },
  "additionalProperty": [
    {
      "@type": "PropertyValue",
      "name": "Filtertechnologie",
      "value": "Membran-Technologie (Umkehrosmose)"
    },
    {
      "@type": "PropertyValue",
      "name": "Wasseraktivierung",
      "value": "aquaSpin-Technologie"
    }
  ],
  "isRelatedTo": [
    {
      "@type": "Product",
      "name": "aquattro24",
      "url": "https://hpreiss.de/produkte/aquattro24/"
    }
  ]
}
```

**Implementation:** Add as a separate `<script type="application/ld+json">` block on each product page, OR include in the existing @graph array. Customize `name`, `description`, `image`, `sku`, `price`, and `additionalProperty` for each product (artesia24, aquattro24, bluespring24, hydropro24).

---

#### 3. BreadcrumbList -- For All Interior Pages

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Startseite",
      "item": "https://hpreiss.de/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Produkte",
      "item": "https://hpreiss.de/produkte/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "artesia24 premium",
      "item": "https://hpreiss.de/produkte/artesia24/"
    }
  ]
}
```

**Implementation:** Add to each interior page with the breadcrumb trail matching the actual navigation hierarchy. Adjust `name` and `item` values per page. Example trails:
- Products listing: Startseite > Produkte
- Product detail: Startseite > Produkte > [Product Name]
- FAQ: Startseite > Wasser & Wissen
- Kontakt: Startseite > Kontakt
- Service: Startseite > Service
- Blog: Startseite > Blog
- Unternehmen: Startseite > Unternehmen

---

#### 4. FAQPage -- For the Wasser & Wissen / FAQ Page

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "@id": "https://hpreiss.de/wasser-wissen/#faqpage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[REPLACE: Haeufig gestellte Frage 1, z.B. Wie funktioniert die Umkehrosmose-Filtration?]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[REPLACE: Vollstaendige Antwort auf die Frage. Sollte informativ, korrekt und in sich abgeschlossen sein.]"
      }
    },
    {
      "@type": "Question",
      "name": "[REPLACE: Haeufig gestellte Frage 2, z.B. Was ist Wasseraktivierung?]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[REPLACE: Antwort auf Frage 2]"
      }
    },
    {
      "@type": "Question",
      "name": "[REPLACE: Haeufig gestellte Frage 3]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[REPLACE: Antwort auf Frage 3]"
      }
    }
  ]
}
```

**Implementation:** Add to the /wasser-wissen/ page. Copy each actual FAQ question and its full answer text into the `name` and `text` fields. Note: Since August 2023, FAQPage rich results are restricted to government/health authority sites, but the schema still provides semantic value for AI models parsing Q&A content.

---

#### 5. Person Schema -- Enhanced for Authors (E-E-A-T)

Replace the existing Person schemas with enriched versions.

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://hpreiss.de/author/sybille/#person",
  "name": "Sybille Preiss",
  "url": "https://hpreiss.de/author/sybille/",
  "image": {
    "@type": "ImageObject",
    "url": "[REPLACE: URL zu professionellem Portraetfoto]",
    "caption": "Sybille Preiss"
  },
  "jobTitle": "[REPLACE: z.B. Geschaeftsfuehrerin, Wasserexpertin]",
  "description": "[REPLACE: Kurze Bio, z.B. Sybille Preiss ist Mitgruenderin von H.Preiss International und Expertin fuer Wasseraufbereitung und Wasseraktivierung mit ueber X Jahren Erfahrung.]",
  "worksFor": {
    "@id": "https://hpreiss.de/#organization"
  },
  "sameAs": [
    "[REPLACE: https://www.linkedin.com/in/sybille-preiss]",
    "[REPLACE: https://www.xing.com/profile/sybille-preiss]"
  ],
  "knowsAbout": [
    "Wasserfilter",
    "Wasseraktivierung",
    "Umkehrosmose",
    "Trinkwasserqualitaet",
    "Wasserharmonisierung"
  ]
}
```

**Implementation:** Replace existing Person blocks in the @graph array. Create one enriched Person schema per author (Sybille Preiss, Daniel [full last name needed], Tamas [full last name needed]).

---

#### 6. Article Schema -- Corrected (For Blog/Article Pages ONLY)

Replace the current Article schema that incorrectly appears on all pages. This should ONLY be used on actual blog posts and news articles.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "@id": "https://hpreiss.de/blog/[REPLACE: post-slug]/#article",
  "headline": "[REPLACE: Artikelueberschrift - max 110 Zeichen]",
  "description": "[REPLACE: Zusammenfassung des Artikels in 1-2 Saetzen]",
  "image": {
    "@type": "ImageObject",
    "url": "[REPLACE: URL zum Beitragsbild]",
    "width": 1200,
    "height": 630
  },
  "datePublished": "[REPLACE: 2026-01-15T10:00:00+01:00]",
  "dateModified": "[REPLACE: 2026-03-01T14:30:00+01:00]",
  "author": {
    "@id": "https://hpreiss.de/author/sybille/#person"
  },
  "publisher": {
    "@id": "https://hpreiss.de/#organization"
  },
  "mainEntityOfPage": {
    "@id": "https://hpreiss.de/blog/[REPLACE: post-slug]/#webpage"
  },
  "articleSection": "[REPLACE: z.B. Wasserfilter, Gesundheit, Produktneuheiten]",
  "wordCount": "[REPLACE: Wortanzahl als Zahl]",
  "inLanguage": "de-DE",
  "keywords": "[REPLACE: Kommagetrennte Schluesselwoerter]",
  "speakable": {
    "@type": "SpeakableSpecification",
    "cssSelector": [
      "article h1",
      "article .entry-summary",
      "article > p:first-of-type"
    ]
  }
}
```

**Implementation:** Use ONLY on actual blog/news article pages. Remove Article schema from homepage, product pages, contact page, and service page. On non-article pages, the WebPage schema is sufficient.

---

#### 7. speakable Property -- For Content Pages

Add to Article and WebPage schemas on content-rich pages.

```json
{
  "speakable": {
    "@type": "SpeakableSpecification",
    "cssSelector": [
      ".entry-title",
      ".entry-content > p:first-of-type",
      ".fusion-text p:first-of-type"
    ]
  }
}
```

**Implementation:** Add the `speakable` property to Article schemas on blog posts and to WebPage schemas on key content pages (products, company, FAQ). The CSS selectors should target the main heading and first paragraph of content -- adjust selectors to match the Avada theme's actual CSS classes.

---

#### 8. ItemList -- For the Products Listing Page

```json
{
  "@context": "https://schema.org",
  "@type": "ItemList",
  "@id": "https://hpreiss.de/produkte/#productlist",
  "name": "H.Preiss Wasserfilter- und Regenerationssysteme",
  "description": "Uebersicht aller H.Preiss Produkte fuer Wasserfiltration, Wasseraktivierung und Harmonisierung",
  "numberOfItems": 4,
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "artesia24 premium",
      "url": "https://hpreiss.de/produkte/artesia24/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "aquattro24",
      "url": "https://hpreiss.de/produkte/aquattro24/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "bluespring24",
      "url": "https://hpreiss.de/produkte/bluespring24/"
    },
    {
      "@type": "ListItem",
      "position": 4,
      "name": "hydropro24",
      "url": "https://hpreiss.de/produkte/hydropro24/"
    }
  ]
}
```

**Implementation:** Add to the /produkte/ listing page to provide a machine-readable product catalog structure.

---

#### 9. Service Schema -- For the Service Page

```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "@id": "https://hpreiss.de/service/#service",
  "name": "H.Preiss Wasserfilter Service & Wartung",
  "description": "[REPLACE: Beschreibung der angebotenen Serviceleistungen, z.B. Installation, Wartung, Filterwechsel, Beratung]",
  "provider": {
    "@id": "https://hpreiss.de/#organization"
  },
  "serviceType": "[REPLACE: z.B. Wartung und Installation von Wasserfiltersystemen]",
  "areaServed": {
    "@type": "Country",
    "name": "Germany"
  },
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "Serviceleistungen",
    "itemListElement": [
      {
        "@type": "Offer",
        "itemOffered": {
          "@type": "Service",
          "name": "[REPLACE: z.B. Installation]",
          "description": "[REPLACE: Servicebeschreibung]"
        }
      },
      {
        "@type": "Offer",
        "itemOffered": {
          "@type": "Service",
          "name": "[REPLACE: z.B. Wartung & Filterwechsel]",
          "description": "[REPLACE: Servicebeschreibung]"
        }
      }
    ]
  }
}
```

**Implementation:** Add to the /service/ page. Fill in actual service offerings.

---

### Priority Actions

1. **[CRITICAL] Fix inLanguage on ALL schemas** -- Change `"en-US"` to `"de-DE"` across every schema entity on every page. This is a site-wide error that misrepresents the content language to all AI models and search engines. This is likely a single configuration setting in the Avada theme or SEO plugin.

2. **[CRITICAL] Add sameAs to Organization schema** -- Add an array of URLs linking to all official H.Preiss International profiles on external platforms (Facebook, Instagram, YouTube, LinkedIn, Xing, etc.). If no profiles exist, creating them should be a business priority. This is the single highest-impact GEO action.

3. **[CRITICAL] Add Product schema to all product pages** -- Each product detail page (artesia24, aquattro24, bluespring24, hydropro24) needs a Product schema with name, description, image, brand, and Offer (with price, currency, availability). Without this, product information is invisible to AI models and Google Shopping.

4. **[CRITICAL] Add complete address to LocalBusiness schema** -- Extract the full postal address from the Impressum and add it as a PostalAddress to the LocalBusiness entity. Without this, the business cannot appear in local search results or be geolocated by AI models.

5. **[HIGH] Remove Article schema from non-article pages** -- Stop using Article schema on homepage, product pages, contact page, service page, and other non-article content. Use only WebPage for these. Keep Article only on actual blog posts and news articles. The current misuse dilutes semantic accuracy.

6. **[HIGH] Add BreadcrumbList to all interior pages** -- Implement BreadcrumbList schema reflecting the site navigation hierarchy on every page except the homepage. This helps AI models understand site structure and enables breadcrumb rich results.

7. **[HIGH] Enrich Person schemas for all authors** -- Add full names (not just first names), jobTitle, description/bio, sameAs (LinkedIn, Xing profiles), and knowsAbout to all author Person entities. This is essential for E-E-A-T signals.

8. **[HIGH] Add FAQPage schema to knowledge/FAQ content** -- If the /wasser-wissen/ or /faq/ page contains question-and-answer content, mark it up with FAQPage schema. While rich results are restricted, the semantic structure helps AI models extract and cite Q&A content.

9. **[MEDIUM] Add speakable property to content pages** -- Add SpeakableSpecification to Article and key WebPage schemas targeting headings and lead paragraphs. This signals AI assistants which content sections are suitable for voice responses.

10. **[MEDIUM] Add ItemList schema to products listing page** -- The /produkte/ page should have an ItemList schema enumerating all products with links to detail pages.

11. **[MEDIUM] Add Service schema to service page** -- The /service/ page needs a Service schema describing available services (installation, maintenance, consulting, etc.).

12. **[MEDIUM] Fix Article description quality** -- Replace poor descriptions like `"Jetzt Wassercheck starten"` (a CTA button text) with actual content summaries. Ensure every Article has a meaningful 1-2 sentence description.

13. **[LOW] Add telephone number to Organization** -- Include a phone number in the LocalBusiness/Organization schema and ContactPoint.

14. **[LOW] Fix /news/ page WebPage URL mismatch** -- The /news/ page schema references `/newsletteranmeldung-aktualsieren/` instead of `/news/`. Investigate and correct the CMS routing configuration.

15. **[LOW] Standardize openingHours format** -- Replace the comma-separated day string with proper `OpeningHoursSpecification` objects for better machine readability.
