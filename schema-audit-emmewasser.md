## Schema & Structured Data Audit -- emmewasser.ch

**Schema Score: 29/100** -- Poor

---

### Detected Structured Data

**Total Unique Schema Blocks Found Across 7 Pages:** 14
**Format(s) Used:** JSON-LD (exclusively)
**Microdata/RDFa:** None detected

| # | Page | Type | Format | Valid | Rich Result Eligible |
|---|------|------|--------|-------|---------------------|
| 1 | Homepage | BreadcrumbList | JSON-LD | Yes | Yes |
| 2 | Homepage | WebSite + SearchAction | JSON-LD | Yes (minor issues) | Yes |
| 3 | Homepage | Organization | JSON-LD | Yes (incomplete) | Partial |
| 4 | Product (PureBliss) | ProductGroup + Product variants | JSON-LD | Yes (errors) | Partial |
| 5 | Product (PureBliss) | BreadcrumbList | JSON-LD | Yes | Yes |
| 6 | Product (SlimFlow) | ProductGroup + Product variants | JSON-LD | Yes (errors) | Partial |
| 7 | Product (SlimFlow) | BreadcrumbList | JSON-LD | Yes | Yes |
| 8 | Blog Article | Article | JSON-LD | Yes (incomplete) | Partial |
| 9 | Blog Article | BreadcrumbList | JSON-LD | Yes (minor issue) | Yes |
| 10 | Collection (Osmoseanlagen) | BreadcrumbList | JSON-LD | Yes | Yes |
| 11 | About Page | BreadcrumbList | JSON-LD | Yes | Yes |
| 12 | FAQ Page | BreadcrumbList | JSON-LD | Yes | Yes |
| 13 | Blog Listing | BreadcrumbList | JSON-LD | Yes | Yes |

---

### Validation Results

#### Schema Block 1: BreadcrumbList (Homepage)

**Status:** Valid

| Property | Status | Value/Issue |
|----------|--------|-------------|
| @context | OK | `https://schema.org` |
| @type | OK | `BreadcrumbList` |
| itemListElement | OK | 1 item (Home only) |
| position | OK | 1 |
| name | OK | "Home" |
| item | OK | `https://emmewasser.ch` |

**Note:** A single-item breadcrumb on the homepage is technically valid but provides minimal value. This is standard Shopify behavior.

---

#### Schema Block 2: WebSite + SearchAction (Homepage)

**Status:** Valid with minor issues

| Property | Status | Value/Issue |
|----------|--------|-------------|
| @context | OK | `https://schema.org` |
| @type | OK | `WebSite` |
| name | OK | "EMMEWASSER" |
| url | OK | `https://emmewasser.ch` |
| potentialAction.@type | OK | `SearchAction` |
| potentialAction.target | OK | `https://emmewasser.ch/search?q={search_term_string}` |
| potentialAction.query-input | OK | `required name=search_term_string` |
| @id | Missing | No `@id` for cross-referencing with Organization |
| description | Missing | Not present |
| publisher | Missing | Should link to Organization via `@id` |
| inLanguage | Missing | Should be `de-CH` |

**Rich Result Eligibility:** Yes -- qualifies for Sitelinks Search Box. Missing `@id` and `publisher` linkage are not blockers but reduce entity graph quality.

---

#### Schema Block 3: Organization (Homepage)

**Status:** Valid but significantly incomplete for GEO

| Property | Status | Value/Issue |
|----------|--------|-------------|
| @context | OK | `https://schema.org` |
| @type | OK | `Organization` |
| name | OK | "EMMEWASSER" |
| url | OK | `https://emmewasser.ch` |
| logo | OK (degraded) | URL string only, not ImageObject. Missing `width`/`height` |
| description | OK | Present, German language |
| slogan | OK | "Just Pure Water" (valid Schema.org property) |
| sameAs | Partial | 3 links: Instagram, TikTok, YouTube |
| @id | **Missing** | No `@id` for cross-referencing from other schemas |
| contactPoint | **Missing** | No customer service contact |
| address | **Missing** | No physical address (PostalAddress) |
| foundingDate | **Missing** | Not specified |
| founder | **Missing** | Not specified |
| telephone | **Missing** | Not specified |
| email | **Missing** | Not specified |
| areaServed | **Missing** | Not specified |
| knowsAbout | **Missing** | Not specified |
| numberOfEmployees | **Missing** | Not specified |
| legalName | **Missing** | Not specified |

**sameAs Assessment:** Only 3 platforms linked (Instagram, TikTok, YouTube). Critically missing: LinkedIn, Wikipedia/Wikidata, Facebook, Google Business Profile. This severely limits AI entity resolution.

---

#### Schema Block 4: ProductGroup (PureBliss)

**Status:** Valid with errors and gaps

| Property | Status | Value/Issue |
|----------|--------|-------------|
| @context | **Warning** | Uses `http://schema.org/` instead of `https://schema.org` |
| @type | OK | `ProductGroup` |
| @id | OK | Relative path used (functional but not ideal) |
| name | OK | Present |
| description | OK | Rich description with features |
| url | OK | Full URL |
| productGroupID | OK | Shopify internal ID |
| category | OK | "Wasserfilter" |
| brand.name | **Error** | Set to "Mein Shop" (Shopify default placeholder, NOT the actual brand) |
| hasVariant | OK | 4 variants with Product type |
| image | OK (per variant) | Full CDN URLs per variant |
| offers.price | OK | "489.00" for all variants |
| offers.priceCurrency | OK | "CHF" |
| offers.availability | OK | `http://schema.org/InStock` |
| offers.url | OK | Variant-specific URLs |
| sku | Partial | Present on 2 of 4 variants, missing on 2 |
| gtin | OK | Present on variants |
| aggregateRating | **Missing** | No ratings despite Judge.me being installed |
| review | **Missing** | No reviews in schema |
| offers.priceValidUntil | **Missing** | Google recommends this for Product rich results |
| offers.itemCondition | **Missing** | Not specified |
| offers.seller | **Missing** | No seller Organization reference |
| offers.shippingDetails | **Missing** | No shipping information |
| offers.hasMerchantReturnPolicy | **Missing** | No return policy |
| manufacturer | **Missing** | Not specified |
| weight | **Missing** | Not specified |
| additionalProperty | **Missing** | No technical specs in schema |

**Critical Error:** `brand.name` is set to "Mein Shop" -- this is the Shopify default placeholder that was never updated. It should be "EMMEWASSER" or the actual product brand. This is actively harmful for brand entity recognition.

---

#### Schema Block 5: ProductGroup (SlimFlow 800)

**Status:** Valid with same errors as PureBliss

| Property | Status | Value/Issue |
|----------|--------|-------------|
| @context | **Warning** | Uses `http://schema.org/` instead of `https://schema.org` |
| @type | OK | `ProductGroup` |
| name | OK | Present |
| description | OK | Rich description |
| brand.name | **Error** | Set to "Mein Shop" (same placeholder error) |
| hasVariant | OK | 13 variants with Product type |
| mpn | OK | Present on most variants |
| sku | Partial | Present on most variants |
| aggregateRating | **Missing** | No ratings |
| review | **Missing** | No reviews |
| offers.priceValidUntil | **Missing** | Not specified |
| offers.itemCondition | **Missing** | Not specified |
| offers.seller | **Missing** | Not specified |
| offers.shippingDetails | **Missing** | Not specified |

**Same critical brand.name error as PureBliss.**

---

#### Schema Block 6: Article (Blog Post)

**Status:** Valid but incomplete for GEO

| Property | Status | Value/Issue |
|----------|--------|-------------|
| @context | **Warning** | Uses `http://schema.org/` instead of `https://schema.org` |
| @type | OK | `Article` |
| @id | OK | Relative path (functional) |
| headline | OK | Present |
| description | **Empty** | Set to `""` -- this is an error |
| image | OK | Full CDN URL with dimensions |
| datePublished | OK | ISO 8601 format `2025-02-11T15:04:17+01:00` |
| dateModified | OK | ISO 8601 format `2025-02-11T15:21:26+01:00` |
| author.@type | OK | `Person` (not a string -- good) |
| author.name | OK | "Lukas Koziel" |
| author.@id | **Missing** | No cross-reference ID |
| author.url | **Missing** | No link to author profile page |
| author.sameAs | **Missing** | No external profile links |
| author.jobTitle | **Missing** | No title/role |
| author.image | **Missing** | No author headshot |
| author.knowsAbout | **Missing** | No expertise topics |
| author.worksFor | **Missing** | No Organization link |
| publisher.@type | OK | `Organization` |
| publisher.name | OK | "EMMEWASSER" |
| publisher.logo | **Missing** | Publisher lacks logo (Google requires this) |
| publisher.@id | **Missing** | No cross-reference to Organization |
| mainEntityOfPage | OK | Present with WebPage type |
| articleBody | OK | Full text present |
| wordCount | **Missing** | Not specified |
| articleSection | **Missing** | Not specified |
| keywords | **Missing** | Not specified |
| speakable | **Missing** | Not specified |
| inLanguage | **Missing** | Not specified (should be `de-CH` or `de`) |

**Critical GEO Issue:** The author "Lukas Koziel" is a bare name with no `url`, `sameAs`, `jobTitle`, or `worksFor`. AI models cannot verify author expertise or build an author entity. The empty `description` field is a validation error that could confuse parsers.

**Rich Result Eligibility:** Partial. Missing `publisher.logo` means Google may not generate Article rich results. The empty `description` may also cause issues.

---

#### Schema Block 7: BreadcrumbList (Blog Article)

**Status:** Valid with minor naming issue

| Property | Status | Value/Issue |
|----------|--------|-------------|
| itemListElement[2].name | **Issue** | Set to "Blog" instead of the actual article title |

The third breadcrumb item (the article itself) has `name: "Blog"` instead of the article headline. This is a Shopify theme bug -- it should display the article title.

---

#### Schemas NOT Found (Pages Checked)

| Page | Expected Schema | Found |
|------|----------------|-------|
| Collection (Osmoseanlagen) | CollectionPage or ItemList | Only BreadcrumbList |
| About Page (Uber uns) | AboutPage, Organization, Person | Only BreadcrumbList |
| FAQ Page (avada-faqs) | FAQPage with Question/Answer | Only BreadcrumbList |
| Blog Listing | Blog or CollectionPage | Only BreadcrumbList |
| All Product Pages | AggregateRating, Review | Missing despite Judge.me installed |

---

### GEO-Critical Schema Assessment

| Schema | Status | GEO Impact | Notes |
|--------|--------|------------|-------|
| Organization + sameAs | **Partial** | Critical | Present but missing @id, contactPoint, address, founder. Only 3 sameAs links (Instagram, TikTok, YouTube). No LinkedIn, Wikipedia, Wikidata, Facebook. |
| Person (author) | **Minimal** | High | Author as Person type is good, but name-only. No url, sameAs, jobTitle, knowsAbout, or worksFor. AI cannot verify expertise. |
| Article + dateModified | **Partial** | High | Article schema present with dates but empty description, no publisher logo, no speakable, no articleSection/keywords. |
| Product + AggregateRating | **Partial** | High | ProductGroup with variants is good, but brand.name is wrong ("Mein Shop"), no AggregateRating, no Review despite Judge.me integration. Missing shippingDetails and returnPolicy. |
| speakable | **Missing** | Medium | Not present on any page. No content marked for AI assistant consumption. |
| FAQPage | **Missing** | Medium | FAQ content loads dynamically via JS (Avada extension). No FAQPage schema at all. AI crawlers will see nothing. |
| BreadcrumbList | **Present** | Low | Consistently present across all pages. Generally valid. |
| WebSite + SearchAction | **Present** | Low | Present and functional. Missing @id and publisher linkage. |
| LocalBusiness | **Missing** | Medium | No LocalBusiness schema despite being a Swiss e-commerce business with likely physical presence. |
| VideoObject | **Missing** | Low | No video schema despite YouTube channel linked in sameAs. If product videos exist, they lack markup. |

---

### sameAs Entity Linking

**Current sameAs links found:** 3 (on Organization schema, homepage only)

| Platform | Linked | URL |
|----------|--------|-----|
| Wikipedia | No | Not linked |
| Wikidata | No | Not linked |
| LinkedIn | No | Not linked |
| YouTube | Yes | `https://www.youtube.com/channel/UCnNkgQEhj0MsIt0B86hSkRw` |
| Crunchbase | No | Not linked |
| Twitter/X | No | Not linked |
| Facebook | No | Not linked |
| Instagram | Yes | `https://www.instagram.com/emmewasser` |
| TikTok | Yes | `https://www.tiktok.com/@emmewasser` |
| GitHub | No | Not linked (not applicable) |
| Google Business Profile | No | Not linked |

**Assessment:** With only 3 sameAs links, AI entity resolution is severely limited. The critical authority signals (Wikipedia, Wikidata, LinkedIn) are entirely absent. The YouTube link uses an old-format channel URL rather than a vanity URL, which is functional but suboptimal.

---

### Deprecated/Restricted Schemas

| Schema | Status | Recommendation |
|--------|--------|----------------|
| None found | N/A | No deprecated schemas detected on the site |

**Assessment:** The site does not use any deprecated or removed schemas (HowTo, SpecialAnnouncement, etc.). This is a clean baseline -- 5 points awarded.

---

### JavaScript Rendering Risk

**Schema Delivery Method:** Server-rendered (Shopify Liquid templates)

**Assessment:** All detected JSON-LD schemas are embedded directly in the server-rendered HTML. This is correct and means all schemas are visible to both Googlebot and AI crawlers (GPTBot, ClaudeBot, PerplexityBot) without JavaScript execution.

**CRITICAL EXCEPTION -- FAQ Page:** The FAQ page at `/pages/avada-faqs` uses the Avada FAQs Shopify extension which loads ALL content via JavaScript (`avada-page-faqs.min.js`). The static HTML contains only the BreadcrumbList schema and an empty page shell. This means:
- AI crawlers will see ZERO FAQ content
- Even if FAQPage schema were added, it would need to be in the static HTML, not injected by the Avada widget
- Google may also fail to index FAQ content if JS execution is delayed or incomplete

**Judge.me Reviews:** The Judge.me review widget loads review data and any associated schema via JavaScript. This means AggregateRating and Review markup (if Judge.me generates it) would be invisible to AI crawlers. Judge.me needs to be configured to inject schema server-side, or the Shopify theme needs to output review schema in the initial HTML.

---

### Schema Score Breakdown

| Component | Points Available | Points Awarded | Rationale |
|-----------|-----------------|----------------|-----------|
| Organization/LocalBusiness | 20 | 8 | Organization present (10) but sameAs has only 3 platforms, not 3+ authority platforms like LinkedIn/Wikipedia (-2). Missing @id, contactPoint, address, founder. |
| Article/content schema | 15 | 8 | Article present (8). Author is Person type but lacks sameAs and depth (not 12). Has dateModified but empty description and missing publisher.logo (not 15). |
| Person schema for author | 15 | 3 | Person type used (partial credit) but only name present. No url, sameAs, jobTitle, knowsAbout, worksFor. Essentially a named string object. |
| sameAs completeness | 15 | 3 | 3 platforms linked but none are authority platforms (Wikipedia, Wikidata, LinkedIn). Instagram, TikTok, and YouTube are social signals but weak for entity verification. |
| speakable property | 10 | 0 | Not present on any page. |
| BreadcrumbList | 5 | 5 | Present and valid across all pages. |
| WebSite + SearchAction | 5 | 4 | Present and functional. Missing @id and publisher linkage. (-1) |
| No deprecated schemas | 5 | 5 | Clean -- no deprecated schemas found. |
| JSON-LD format | 5 | 4 | All schemas use JSON-LD (good). Some blocks use `http://schema.org/` instead of `https://schema.org` (-1). |
| Validation (no errors) | 5 | -1 | brand.name "Mein Shop" error on all products, empty description on Article, missing SKUs on some variants, breadcrumb naming issue. Net: -1 due to the brand.name error being actively harmful. |

**Total: 29/100 -- Poor**

---

### Recommended JSON-LD Templates

#### 1. Enhanced Organization Schema -- Homepage

Replace the existing Organization schema on the homepage with this comprehensive version.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://emmewasser.ch/#organization",
  "name": "EMMEWASSER",
  "legalName": "[REPLACE: Legal company name, e.g. EMMEWASSER GmbH]",
  "url": "https://emmewasser.ch",
  "logo": {
    "@type": "ImageObject",
    "url": "https://emmewasser.ch/cdn/shop/files/image-removebg-preview.png?v=1710814637&width=521",
    "width": 521,
    "height": "[REPLACE: Logo height in pixels]"
  },
  "image": "https://emmewasser.ch/cdn/shop/files/image-removebg-preview.png?v=1710814637&width=521",
  "description": "EMMEWASSER ist ein Schweizer Unternehmen spezialisiert auf Wasserfiltersysteme, Umkehrosmoseanlagen und Trinkwasseraufbereitung fuer Privathaushalte.",
  "slogan": "Just Pure Water",
  "foundingDate": "[REPLACE: YYYY-MM-DD, e.g. 2023-01-01]",
  "founder": {
    "@type": "Person",
    "name": "[REPLACE: Founder name, e.g. Lukas Koziel]",
    "url": "https://emmewasser.ch/pages/uber-uns",
    "sameAs": [
      "[REPLACE: Founder LinkedIn URL]"
    ]
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "[REPLACE: Phone number, e.g. +41 XX XXX XX XX]",
    "contactType": "customer service",
    "email": "[REPLACE: Email, e.g. info@emmewasser.ch]",
    "availableLanguage": ["German", "English"]
  },
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[REPLACE: Street address]",
    "addressLocality": "[REPLACE: City, e.g. Burgdorf]",
    "addressRegion": "[REPLACE: Canton, e.g. BE]",
    "postalCode": "[REPLACE: PLZ, e.g. 3400]",
    "addressCountry": "CH"
  },
  "areaServed": {
    "@type": "Country",
    "name": "Switzerland"
  },
  "sameAs": [
    "https://www.instagram.com/emmewasser",
    "https://www.tiktok.com/@emmewasser",
    "https://www.youtube.com/channel/UCnNkgQEhj0MsIt0B86hSkRw",
    "[REPLACE: LinkedIn company page URL, e.g. https://www.linkedin.com/company/emmewasser]",
    "[REPLACE: Facebook page URL, e.g. https://www.facebook.com/emmewasser]",
    "[REPLACE: Google Business Profile URL]"
  ],
  "knowsAbout": [
    "Umkehrosmose",
    "Wasserfilter",
    "Trinkwasseraufbereitung",
    "Aktivkohlefilter",
    "Wasserqualitaet",
    "PFAS Wasserfilterung",
    "Osmoseanlagen"
  ],
  "numberOfEmployees": {
    "@type": "QuantitativeValue",
    "value": "[REPLACE: Number of employees]"
  }
}
```

**Implementation:** Replace the existing Organization `<script type="application/ld+json">` block in the Shopify theme's `theme.liquid` or homepage template. The `@id` field is critical -- it allows other schemas (Article publisher, Product seller) to reference this Organization.

---

#### 2. Enhanced Article Schema with Author Person -- Blog Posts

Replace the existing Article schema in the blog post template.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "@id": "https://emmewasser.ch/blogs/blog/[ARTICLE-SLUG]#article",
  "headline": "[REPLACE: Article title]",
  "description": "[REPLACE: 150-160 character article summary -- CRITICAL: must not be empty]",
  "url": "https://emmewasser.ch/blogs/blog/[ARTICLE-SLUG]",
  "image": {
    "@type": "ImageObject",
    "url": "[REPLACE: Featured image URL]",
    "width": 1200,
    "height": 630
  },
  "datePublished": "[REPLACE: ISO 8601 date]",
  "dateModified": "[REPLACE: ISO 8601 date]",
  "author": {
    "@type": "Person",
    "@id": "https://emmewasser.ch/#lukas-koziel",
    "name": "Lukas Koziel",
    "url": "https://emmewasser.ch/pages/uber-uns",
    "image": "[REPLACE: Author headshot URL]",
    "jobTitle": "[REPLACE: e.g. Gruender & Wasserexperte]",
    "description": "[REPLACE: 1-2 sentence author bio]",
    "knowsAbout": [
      "Umkehrosmose",
      "Wasserfilter",
      "Trinkwasserqualitaet",
      "Wasseraufbereitung"
    ],
    "worksFor": {
      "@type": "Organization",
      "@id": "https://emmewasser.ch/#organization",
      "name": "EMMEWASSER"
    },
    "sameAs": [
      "[REPLACE: Lukas Koziel LinkedIn URL]",
      "[REPLACE: Lukas Koziel personal website or other profile, if applicable]"
    ]
  },
  "publisher": {
    "@type": "Organization",
    "@id": "https://emmewasser.ch/#organization",
    "name": "EMMEWASSER",
    "logo": {
      "@type": "ImageObject",
      "url": "https://emmewasser.ch/cdn/shop/files/image-removebg-preview.png?v=1710814637&width=521"
    }
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://emmewasser.ch/blogs/blog/[ARTICLE-SLUG]"
  },
  "wordCount": "[REPLACE: Article word count as integer]",
  "articleSection": "[REPLACE: Category, e.g. Wasseraufbereitung]",
  "keywords": "[REPLACE: Comma-separated keywords]",
  "inLanguage": "de-CH",
  "speakable": {
    "@type": "SpeakableSpecification",
    "cssSelector": [".article__content h2", ".article__content > p:first-of-type"]
  },
  "isAccessibleForFree": true
}
```

**Implementation:** Update the blog article Liquid template (`article.liquid` or `main-article.liquid` in the Shopify theme). The Shopify Liquid variables `{{ article.title }}`, `{{ article.published_at | date: "%Y-%m-%dT%H:%M:%S%z" }}`, etc. can dynamically populate these fields. The `description` field MUST be populated -- the current empty string is an error.

---

#### 3. Enhanced Product Schema -- Product Pages

This should be added alongside or merged with the existing ProductGroup schema. The key additions are AggregateRating, Review, seller, shippingDetails, and correct brand name.

```json
{
  "@context": "https://schema.org",
  "@type": "ProductGroup",
  "@id": "https://emmewasser.ch/products/[PRODUCT-SLUG]#product",
  "name": "[REPLACE: Product name]",
  "description": "[REPLACE: Product description]",
  "url": "https://emmewasser.ch/products/[PRODUCT-SLUG]",
  "productGroupID": "[REPLACE: Shopify product ID]",
  "category": "Wasserfilter",
  "brand": {
    "@type": "Brand",
    "name": "EMMEWASSER"
  },
  "manufacturer": {
    "@type": "Organization",
    "@id": "https://emmewasser.ch/#organization",
    "name": "EMMEWASSER"
  },
  "image": [
    "[REPLACE: Primary product image URL]",
    "[REPLACE: Additional product image URL]"
  ],
  "hasVariant": [
    {
      "@type": "Product",
      "@id": "https://emmewasser.ch/products/[PRODUCT-SLUG]?variant=[VARIANT-ID]#variant",
      "name": "[REPLACE: Variant name]",
      "sku": "[REPLACE: Variant SKU]",
      "gtin": "[REPLACE: GTIN/EAN if available]",
      "image": "[REPLACE: Variant image URL]",
      "offers": {
        "@type": "Offer",
        "@id": "https://emmewasser.ch/products/[PRODUCT-SLUG]?variant=[VARIANT-ID]#offer",
        "url": "https://emmewasser.ch/products/[PRODUCT-SLUG]?variant=[VARIANT-ID]",
        "price": "[REPLACE: Price]",
        "priceCurrency": "CHF",
        "priceValidUntil": "[REPLACE: YYYY-12-31]",
        "availability": "https://schema.org/InStock",
        "itemCondition": "https://schema.org/NewCondition",
        "seller": {
          "@type": "Organization",
          "@id": "https://emmewasser.ch/#organization",
          "name": "EMMEWASSER"
        },
        "shippingDetails": {
          "@type": "OfferShippingDetails",
          "shippingRate": {
            "@type": "MonetaryAmount",
            "value": "[REPLACE: Shipping cost or 0 for free]",
            "currency": "CHF"
          },
          "deliveryTime": {
            "@type": "ShippingDeliveryTime",
            "handlingTime": {
              "@type": "QuantitativeValue",
              "minValue": 0,
              "maxValue": 2,
              "unitCode": "DAY"
            },
            "transitTime": {
              "@type": "QuantitativeValue",
              "minValue": 1,
              "maxValue": 5,
              "unitCode": "DAY"
            }
          },
          "shippingDestination": {
            "@type": "DefinedRegion",
            "addressCountry": "CH"
          }
        },
        "hasMerchantReturnPolicy": {
          "@type": "MerchantReturnPolicy",
          "applicableCountry": "CH",
          "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
          "merchantReturnDays": "[REPLACE: Number of days, e.g. 14]",
          "returnMethod": "https://schema.org/ReturnByMail",
          "returnFees": "[REPLACE: https://schema.org/FreeReturn or https://schema.org/ReturnShippingFees]"
        }
      }
    }
  ],
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "[REPLACE: Average rating, e.g. 4.8]",
    "reviewCount": "[REPLACE: Number of reviews]",
    "bestRating": "5",
    "worstRating": "1"
  },
  "review": [
    {
      "@type": "Review",
      "author": {
        "@type": "Person",
        "name": "[REPLACE: Reviewer name]"
      },
      "datePublished": "[REPLACE: YYYY-MM-DD]",
      "reviewRating": {
        "@type": "Rating",
        "ratingValue": "[REPLACE: Rating 1-5]",
        "bestRating": "5"
      },
      "reviewBody": "[REPLACE: Review text]"
    }
  ]
}
```

**Implementation:** Modify the product Liquid template. The brand name MUST be changed from "Mein Shop" to "EMMEWASSER". For `aggregateRating` and `review`, either configure Judge.me to output server-side JSON-LD, or use Shopify metafields to store rating data and render it in the Liquid template. The `shippingDetails` and `hasMerchantReturnPolicy` are strongly recommended by Google for Product rich results in 2025+.

---

#### 4. FAQPage Schema -- FAQ Page

Since the Avada FAQ extension renders content via JavaScript, this schema must be added separately in the page template's static HTML. The FAQ content needs to be duplicated in structured data.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[REPLACE: First FAQ question, e.g. Was ist Umkehrosmose?]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[REPLACE: Full answer text]"
      }
    },
    {
      "@type": "Question",
      "name": "[REPLACE: Second FAQ question]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[REPLACE: Full answer text]"
      }
    },
    {
      "@type": "Question",
      "name": "[REPLACE: Third FAQ question]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[REPLACE: Full answer text]"
      }
    }
  ]
}
```

**Implementation:** Add to the FAQ page template (`page.avada-faqs.liquid` or the relevant Shopify section). **Important context:** Since August 2023, FAQPage rich results are restricted to well-known government and health authority sites. EMMEWASSER will NOT get FAQ rich results from Google. However, FAQPage schema still provides semantic value for AI models (ChatGPT, Perplexity, Claude) which use structured data to understand Q&A content. The schema is recommended for GEO even without rich result benefit.

**Critical note:** Since the Avada extension loads FAQ content via JavaScript, AI crawlers currently see NO FAQ content at all -- neither in the HTML body nor in schema. This schema addition would at least make the Q&A pairs visible in structured data even if the visual content remains JS-dependent.

---

#### 5. Person Schema for Author (Standalone) -- About Page or Global

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://emmewasser.ch/#lukas-koziel",
  "name": "Lukas Koziel",
  "url": "https://emmewasser.ch/pages/uber-uns",
  "image": "[REPLACE: Professional headshot URL]",
  "jobTitle": "[REPLACE: e.g. Gruender & Geschaeftsfuehrer]",
  "description": "[REPLACE: 2-3 sentence bio about Lukas Koziel and his expertise in water filtration]",
  "knowsAbout": [
    "Umkehrosmose",
    "Wasserfilterung",
    "Trinkwasserqualitaet",
    "Aktivkohlefilter",
    "PFAS Entfernung",
    "Wasseraufbereitung"
  ],
  "worksFor": {
    "@type": "Organization",
    "@id": "https://emmewasser.ch/#organization",
    "name": "EMMEWASSER"
  },
  "sameAs": [
    "[REPLACE: LinkedIn personal profile URL]",
    "[REPLACE: Any other professional profile URLs]"
  ],
  "alumniOf": {
    "@type": "EducationalOrganization",
    "name": "[REPLACE: University or educational background, if applicable]"
  }
}
```

**Implementation:** Add to the About page (`page.uber-uns.liquid`) and reference the `@id` from Article schemas. This creates a unified author entity that AI models can use to verify expertise (E-E-A-T signal).

---

#### 6. Enhanced WebSite Schema -- Homepage

Replace the existing WebSite schema.

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "@id": "https://emmewasser.ch/#website",
  "name": "EMMEWASSER",
  "url": "https://emmewasser.ch",
  "description": "Schweizer Online-Shop fuer Wasserfilter, Umkehrosmoseanlagen und Zubehoer. Reines Trinkwasser fuer Ihr Zuhause.",
  "publisher": {
    "@type": "Organization",
    "@id": "https://emmewasser.ch/#organization"
  },
  "potentialAction": {
    "@type": "SearchAction",
    "target": {
      "@type": "EntryPoint",
      "urlTemplate": "https://emmewasser.ch/search?q={search_term_string}"
    },
    "query-input": "required name=search_term_string"
  },
  "inLanguage": "de-CH"
}
```

**Implementation:** Replace the existing WebSite JSON-LD in `theme.liquid`. Key additions: `@id` for cross-referencing, `publisher` linking to Organization, `description`, `inLanguage`, and the `target` property upgraded to use `EntryPoint` type with `urlTemplate` (Google's recommended format).

---

#### 7. CollectionPage/ItemList Schema -- Collection Pages

Currently missing entirely. Add to collection page templates.

```json
{
  "@context": "https://schema.org",
  "@type": "CollectionPage",
  "name": "[REPLACE: Collection name, e.g. Osmoseanlagen]",
  "description": "[REPLACE: Collection description]",
  "url": "https://emmewasser.ch/collections/[COLLECTION-HANDLE]",
  "mainEntity": {
    "@type": "ItemList",
    "itemListElement": [
      {
        "@type": "ListItem",
        "position": 1,
        "url": "[REPLACE: First product URL]",
        "name": "[REPLACE: First product name]"
      },
      {
        "@type": "ListItem",
        "position": 2,
        "url": "[REPLACE: Second product URL]",
        "name": "[REPLACE: Second product name]"
      }
    ]
  }
}
```

**Implementation:** Add to the collection Liquid template. Use Shopify's `{% for product in collection.products %}` loop to dynamically generate `ListItem` entries. This helps search engines and AI models understand product relationships within categories.

---

### Priority Actions

1. **[CRITICAL] Fix brand.name "Mein Shop" on all Product schemas.** This is actively harmful -- every product on the site tells search engines and AI the brand is "Mein Shop" instead of "EMMEWASSER". This is a Shopify admin setting: go to Settings > Store details and update the store name, or modify the product JSON-LD template in the theme to hardcode "EMMEWASSER" as the brand name. **Immediate impact on brand entity recognition.**

2. **[CRITICAL] Upgrade Organization schema with comprehensive sameAs and @id.** The current 3-link sameAs (Instagram, TikTok, YouTube) is insufficient for AI entity resolution. Add LinkedIn company page, Facebook page, and Google Business Profile at minimum. Create a LinkedIn company page if one does not exist. Add `@id: "https://emmewasser.ch/#organization"` to enable cross-referencing from Article and Product schemas. Add `contactPoint`, `address`, and `founder` properties.

3. **[CRITICAL] Fix empty Article description field.** The `description: ""` on blog articles is a validation error. Update the blog article Liquid template to populate this from the article excerpt or first paragraph: `{{ article.excerpt_or_content | strip_html | truncate: 160 }}`.

4. **[HIGH] Enrich Author Person schema on blog articles.** Add `url`, `sameAs` (LinkedIn), `jobTitle`, `knowsAbout`, `worksFor`, and `image` to the author object in Article schema. Deploy a standalone Person schema on the About page with a matching `@id`. This is a primary E-E-A-T signal for both Google and AI models.

5. **[HIGH] Add AggregateRating and Review to Product schemas.** Configure Judge.me to output server-side JSON-LD, or extract review data into Shopify metafields and render it in the product template's JSON-LD. Currently, review data is JavaScript-only, making it invisible to AI crawlers and potentially delayed for Google.

6. **[HIGH] Add publisher.logo to Article schema.** Google requires publisher logo for Article rich results. Add the EMMEWASSER logo ImageObject to the publisher property. Link publisher to Organization via `@id`.

7. **[HIGH] Add FAQPage schema to FAQ page in static HTML.** Even though FAQ rich results are restricted, the schema provides semantic value for AI models. Critically, the current FAQ page is completely empty for non-JS crawlers. Duplicate FAQ content into JSON-LD in the page template.

8. **[MEDIUM] Add speakable property to Article schemas.** Target article headings and introductory paragraphs with `cssSelector`. This signals to AI assistants which content sections are suitable for voice readout and citation.

9. **[MEDIUM] Add shippingDetails and hasMerchantReturnPolicy to Product offers.** Google increasingly requires these for full Product rich result eligibility. Switzerland-specific shipping and return policies should be structured.

10. **[MEDIUM] Add CollectionPage/ItemList schema to collection pages.** Currently collection pages only have BreadcrumbList. Adding structured product listings improves AI understanding of product catalog structure.

11. **[MEDIUM] Standardize @context to https across all schemas.** Product and Article schemas use `http://schema.org/` while BreadcrumbList and others use `https://schema.org`. Standardize to `https://schema.org` everywhere.

12. **[LOW] Fix BreadcrumbList naming on blog articles.** The third breadcrumb item uses "Blog" instead of the article title. Update the Liquid template to use `{{ article.title }}`.

13. **[LOW] Add inLanguage: "de-CH" to all schemas.** No schemas declare the content language. This helps AI models serve content to the correct language audience.

14. **[LOW] Consider adding VideoObject schema.** If product pages or blog posts contain embedded videos (YouTube links exist in sameAs), add VideoObject schema to make video content discoverable.
