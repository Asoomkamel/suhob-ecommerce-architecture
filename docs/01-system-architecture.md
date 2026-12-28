# 01 — System Architecture & Platform Topology

## Architectural Philosophy

The **Suhob** e-commerce platform was architected as a **decoupled, API-first headless system** rather than a monolithic storefront. This separation allows the customer-facing storefront, internal operations dashboard, mobile/ERP integrations, and asynchronous webhook pipelines to scale, deploy, and evolve independently.

```mermaid
flowchart LR
    subgraph Public["Public Edge"]
        CDN["Cloudflare DNS / TLS"]
    end

    subgraph Apps["Application Tier"]
        NUXT["Nuxt 3 SSR Storefront\n(Nitro Server + SEO/GEO)"]
        VUE["Vue 3 + Vite 7 Admin SPA\n(RBAC + SWR Cache)"]
        LARAVEL["Laravel 10 Core API\n(PHP 8.3)"]
    end

    subgraph Integrations["Integration Tier"]
        ERP[".NET 10 Internal ERP\n(Catalog & Inventory)"]
        PDF["mPDF Arabic/LTR\nInvoice Engine"]
        CRON["Scheduled Workers\n(Gateway Reconciliation)"]
    end

    CDN --> NUXT
    CDN --> VUE
    CDN --> LARAVEL
    NUXT <-->|REST JSON| LARAVEL
    VUE <-->|Sanctum Bearer| LARAVEL
    LARAVEL <-->|Bearer Token API| ERP
    LARAVEL --> PDF
    CRON --> LARAVEL
```

---

## Core Architectural Pillars

### 1. Storefront (`Nuxt 3.15 SSR + Nitro`)
- **Server-Side Rendering (SSR):** Guarantees fast First Contentful Paint (FCP) and complete HTML crawlability for Google, Bing, and AI search crawlers (`OAI-SearchBot`, `Googlebot`).
- **Nitro Server Middleware:** Handles `301` canonical domain redirects, dynamic multi-part `sitemap.xml` generation (5 sub-sitemaps), and a live `Google Merchant Center` XML product feed directly at the server edge.
- **Clean Hydration & Navigation:** Eliminated blocking initial preloaders and optimized SPA route transitions for zero-jank navigation on mobile devices.

### 2. Core Backend API (`Laravel 10 + PHP 8.3 + MySQL 8.0`)
- **Domain-Segmented Controllers:** Clean separation across `Website/` (public checkout, callbacks, catalogs), `Dashboard/` (RBAC-protected admin operations), and `Api/` (machine-to-machine ERP & internal sales telemetry).
- **Dedicated Service Layer:** Business logic for each external provider (`MyFatoorah`, `Tabby`, `Tamara`, `Madfu`, `Emkan`, `MISpay`, `Torod`, `Hatif WhatsApp`, `Meta CAPI`, `Snapchat CAPI`) is encapsulated in isolated, unit-testable service classes.
- **Arabic/LTR PDF Invoicing:** Dual-template rendering (web preview + `mPDF` binary PDF with embedded `Amiri` and `Times` TTF fonts) for crisp bilingual Arabic/English tax invoices.

### 3. Admin Operations SPA (`Vue 3.5 + Vite 7 + Pinia`)
- **Role-Based Access Control (RBAC):** Granular permission checks backed by `Spatie Laravel Permission` middleware, ensuring operational roles only access authorized endpoints and actions.
- **Operator Productivity:** One-click clipboard copy across order IDs, timestamps, customer contacts, addresses, and full formatted order summaries, alongside inline payment-detail editing and PDF invoice downloads.

### 4. Enterprise `.NET 10 ERP` Catalog Synchronization
- Exposes dedicated, token-authenticated REST endpoints (`/api/erp/catalog`) allowing the internal `.NET 10` ERP system to synchronize product catalogs, SKUs, and pricing without direct database coupling.

### 5. Security & Governance Baseline
- **Strict Environment Isolation:** All third-party credentials, webhook secrets, and relay tokens live exclusively in environment configuration — zero hardcoded production secrets.
- **Automated Verification:** Critical payment state machines and gateway rules are covered by automated `PHPUnit` suites (`EmkanServiceV16Test`, etc.) executed prior to every production release.
- **Continuous Living Documentation:** Every production change is tracked across structured engineering changelogs, API references, and integration specifications.
