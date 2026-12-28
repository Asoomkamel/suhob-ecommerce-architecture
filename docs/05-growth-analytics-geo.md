# 05 — Growth Telemetry, Dual CAPI & GEO (AI Search Readiness)

## Full-Funnel Ad Telemetry & Server-Side CAPI

Modern browser privacy restrictions (ITP, ad blockers, in-app WebViews) degrade client-side pixel attribution by 20–40%. To maintain accurate ROAS across paid acquisition channels, the platform runs a **hybrid Client + Server-Side Conversions API (CAPI)** architecture:

```mermaid
flowchart LR
    USER["Customer Journey\n(View → Cart → Checkout → Purchase)"] --> CLIENT["Client Pixels (5 Platforms)\nGA4 · Google Ads · Meta · Snap · X"]
    USER --> UTM["UTM & Click-ID Capture\n(gclid, fbclid, fbc/fbp, utm_*)"]
    UTM --> API["Laravel Order & Payment Engine"]
    API -.->|afterResponse + Event ID| MCAPI["Meta Conversions API (CAPI)"]
    API -.->|afterResponse + Event ID| SCAPI["Snapchat CAPI"]
    API -.->|afterResponse| AIWH["AI Marketing Agent Webhook"]
```

### Engineering Highlights
- **5 Active Client Pixels:** Synchronized event tracking for **Google Ads** (with Enhanced Conversions `user_data` and SPA `page_view` tracking), **GA4**, **Meta Pixel**, **Snapchat Pixel**, and **X (Twitter) Pixel**.
- **Clean `dataLayer` Hygiene:** Eliminated legacy GTM object conflicts so `gtag('event', ...)` dispatches cleanly across both initial SSR loads and client-side SPA navigations.
- **Dual Server-Side CAPI (`Meta` + `Snapchat`):** Purchase events are transmitted server-to-server with hashed customer identifiers and deduplication keys (`event_id`), ensuring reliable attribution even when mobile WebViews close immediately after bank 3DS redirects.
- **First-Touch & Campaign Attribution:** Captures `utm_source`, `utm_medium`, `utm_campaign`, and `utm_content` on orders and surfaces visual acquisition badges directly in the Admin Dashboard.

---

## SEO & Generative Engine Optimization (GEO / AI Search)

Beyond traditional search engines, modern buyers increasingly ask AI assistants (**ChatGPT Search, Gemini, Perplexity**) for local product recommendations. The storefront was engineered for both **classic SEO** and **AI Entity Discovery (GEO)**:

- **Catalog-Wide Structured Data (`useEntitySchema.ts`):**
  - Automatically injects unified **JSON-LD Schema.org** graphs across all product and category pages:
    - `HomeAndConstructionBusiness` / `LocalBusiness` (establishing regional authority in Riyadh & Eastern Province).
    - `Organization` (brand disambiguation & official entity linking).
    - `Product` (pricing, SAR currency, availability, brand, SKU).
    - `CollectionPage` & `BreadcrumbList` (clear site hierarchy).
    - `FAQPage` (dynamically hydrated from per-product FAQs so AI engines can extract direct Q&A citations).
- **Search Engine & Merchant Pipelines:**
  - Multi-part dynamic `sitemap.xml` (5 sub-sitemaps) submitted and verified in both **Google Search Console** and **Bing Webmaster Tools** (which directly powers ChatGPT Search).
  - Live `Google Merchant Center` XML feed generated via Nitro server routes.
  - Crawler-friendly edge configuration allowing legitimate search & AI indexing bots (`Googlebot`, `Bingbot`, `OAI-SearchBot`) with `HTTP 200` SSR HTML responses.
