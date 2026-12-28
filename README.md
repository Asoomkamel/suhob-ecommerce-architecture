# Suhob E-Commerce Platform — System Architecture & Engineering Case Study

![Architecture](https://img.shields.io/badge/Architecture-Headless%20%7C%20SSR%20%2B%20API%20%2B%20SPA-0ea5e9?style=flat-square)
![Storefront](https://img.shields.io/badge/Storefront-Nuxt%203%20SSR-00dc82?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Laravel%2010%20%7C%20PHP%208.3-ff2d20?style=flat-square)
![Dashboard](https://img.shields.io/badge/Admin%20SPA-Vue%203%20%7C%20Vite%207-42b883?style=flat-square)
![Database](https://img.shields.io/badge/Database-MySQL%208.0-4479a1?style=flat-square)
![Payments](https://img.shields.io/badge/Payments-6%2B%20Gateways%20%26%20BNPL-1e3a8a?style=flat-square)
![Status](https://img.shields.io/badge/Production-Live%20(Saudi%20Arabia)-059669?style=flat-square)
[![Architect](https://img.shields.io/badge/Architect-Mutasim%20Makin%20Alkamil-0f172a?style=flat-square)](https://mutasim-s-murex.vercel.app/)

> **Public Engineering Showcase & Architectural Case Study — by [Eng. Mutasim Makin Alkamil (معتصم مكين الكامل)](https://mutasim-s-murex.vercel.app/)**  
> This repository documents the **system architecture, FinTech integrations, performance engineering benchmarks, logistics automation, and growth/GEO telemetry** behind the production **Suhob Water (`suhob.sa`)** e-commerce platform in Saudi Arabia.  
> *Note: Proprietary source code, credentials, infrastructure IPs, and commercial assets are intentionally omitted to respect intellectual property and security best practices.*

---

## Executive Summary

**Suhob (`suhob.sa`)** is a production, high-conversion headless e-commerce platform serving the Saudi water purification & home appliance market. The platform orchestrates:

- **Decoupled 3-Tier Web Stack:** Nuxt 3 SSR storefront, Laravel 10 REST API backend, and a high-speed Vue 3 + Vite 7 Admin SPA.
- **6+ Payment & BNPL Integrations:** Cards/Apple Pay (`MyFatoorah`), `Tabby`, `Tamara`, `Madfu`, `Emkan BNPL v1.6`, `MISpay v1.2 (AES-256-GCM)`, and `COD` — hardened with server-side verification, row-level locking, signed callbacks, and a zero-trust dedicated egress relay.
- **Dual-Mode Smart Fulfillment:** Seamless checkout orchestration between **24-hour free in-house technician installation** (Riyadh & Eastern Province) and **nationwide express courier shipping** (`Torod Hub` aggregator) with strict Saudi Short National Address (`4L+4D`) validation.
- **Measured Performance Engineering:** Up to **99% latency reduction** across mission-critical admin endpoints (`27.2s → 229ms` cold / `0.9ms` warm; `11.3s → 116ms` on orders listing) through SQL indexing, eliminating N+1 queries, non-blocking post-response dispatching, and client-side SWR caching.
- **Real-Time WhatsApp Automation:** Non-blocking, idempotent order confirmation delivery via Meta-approved WhatsApp Utility templates across online payments, COD, and manual admin confirmations.
- **Full-Funnel Telemetry & AI-Search Readiness (GEO):** 5 synchronized ad-platform pixels + dual server-side Conversions APIs (Meta & Snapchat CAPI), automated catalog-wide JSON-LD entity schemas, and Google/Bing search indexing pipelines.
- **Enterprise ERP Interoperability:** Authenticated REST catalog synchronization with an internal `.NET 10` ERP system.

---

## High-Level System Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        SF["Storefront (Nuxt 3 SSR + Nitro)"]
        ADM["Admin Dashboard (Vue 3 + Vite 7 SPA)"]
    end

    subgraph Core["Application & API Layer (Laravel 10 / PHP 8.3)"]
        API["REST API & Webhook Receivers"]
        PAY["Payment Orchestrator (6+ Gateways)"]
        FUL["Dual Fulfillment Engine (Branch vs Courier)"]
        MSG["Async Post-Response Dispatcher"]
        ERPAPI["ERP Sync API (Token-Auth)"]
    end

    subgraph Data["Data & Cache Layer"]
        DB[("MySQL 8.0 (Indexed Read/Write)")]
        CACHE[("Application Cache + 7-Day Idempotency Locks")]
    end

    subgraph External["External Ecosystems"]
        GW["Payment Gateways (MyFatoorah, Tabby, Tamara, Madfu, MISpay)"]
        RELAY["Locked Caddy Reverse Relay (IP-Allowlisted Egress)"]
        EMKAN["Emkan BNPL v1.6 Gateway"]
        TOROD["Torod Logistics Hub (AWB & Tracking)"]
        WA["WhatsApp Business API (Utility Templates & OTP)"]
        CAPI["Ad Telemetry (Meta CAPI, Snap CAPI, GA4, Ads, X)"]
        ERP[".NET 10 Internal ERP"]
    end

    SF <-->|SSR & Hydration JSON| API
    ADM <-->|Bearer Auth + SWR| API
    API <--> DB
    API <--> CACHE

    API --> PAY
    PAY <--> GW
    PAY -->|mTLS / Shared Secret| RELAY
    RELAY <--> EMKAN

    API --> FUL
    FUL <--> TOROD

    API --> MSG
    MSG -.->|afterResponse| WA
    MSG -.->|afterResponse| CAPI

    ERP <-->|Catalog Sync| ERPAPI
```

---

## Verified Production Impact & Benchmarks

| Engineering Domain | Bottleneck / Challenge | Solution Implemented | Verified Result |
| :--- | :--- | :--- | :--- |
| **Dashboard KPI Analytics** | `JSON_EXTRACT` full-table scan + 4 separate date scans on visits table | Indexed `address_region_id` column + merged range scan + 300s cache | **`27,263 ms` → `229.7 ms`** (cold) / **`0.9 ms`** (warm) |
| **Orders List API** | Synchronous external gateway polling on page load + N+1 receipt accessor | `dispatch()->afterResponse()` background sync + eager loading + slim list appends | **`11,366 ms` → `116.1 ms`** (`35.8 ms` SQL) |
| **Regions & Cities Endpoint** | Uncached nested Eloquent payload (`740 KB`) loaded on every visit | 1-hour server cache + slim column projection + `sessionStorage` client cache | **`2,096 ms` → `28 ms`** (warm) / **`0 ms`** client hit |
| **Notification Polling** | Heavy eager-loaded order relations polled every few seconds | `Order::without(['items','media'])->select(...)` + 45s visibility-aware polling | **`2,946 ms` (32 queries) → `86.7 ms` (11 queries)** |
| **Visit Stats Widget** | Full historical payload (`12.8 KB`) recalculated per dashboard open | `?lite=1` projection + 300s cache + 5-min SWR `sessionStorage` | **`7,170 ms` → `5.3 ms`** (warm) / **`0.4 KB`** payload |
| **Payment Reconciliation** | Customers paying via alternative BNPL phone numbers caused manual disputes | Automated gateway payer-phone extraction (`afterResponse`) + mismatch alert badge | Instant visibility of payer vs account phone in Admin UI |
| **WhatsApp Confirmations** | Synchronous API calls risk slowing checkout; retries risk duplicate messages | `afterResponse()` dispatch + 7-day `Cache::add` atomic idempotency lock | **0 ms** checkout overhead + zero duplicate sends |

---

## Technical Deep-Dive Documentation

Explore the architectural decisions, security controls, and engineering trade-offs in detail:

1. **[01 — System Architecture & Topology](docs/01-system-architecture.md)**  
   Decoupled Nuxt 3 SSR + Laravel 10 + Vue 3 SPA design, database indexing strategy, Arabic/LTR PDF invoice generation (`mPDF`), and `.NET 10 ERP` catalog synchronization.
2. **[02 — FinTech Payments & Security Hardening](docs/02-fintech-payments-security.md)**  
   Multi-gateway orchestration (6+ providers), HMAC-signed return URLs, `lockForUpdate` idempotency, AES-256-GCM token decryption, gateway payer-phone mismatch detection, and a zero-trust Caddy reverse relay for strict IP-allowlisted banking APIs.
3. **[03 — Performance Engineering Case Study](docs/03-performance-engineering.md)**  
   Profiling methodology, SQL query optimization, eliminating N+1 patterns, non-blocking post-response execution, and multi-layer SWR caching.
4. **[04 — Dual Fulfillment, Logistics & WhatsApp Automation](docs/04-logistics-and-automation.md)**  
   Branch installation vs Torod courier hub routing, Saudi Short National Address (`4L+4D`) enforcement, admin manual payment reconciliation, and automated WhatsApp Utility notifications.
5. **[05 — Growth Telemetry, Dual CAPI & GEO (AI Search)](docs/05-growth-analytics-geo.md)**  
   5-pixel client telemetry + server-side Meta/Snapchat CAPI deduplication, SPA `dataLayer` hygiene, and catalog-wide JSON-LD Entity/GEO schemas for Google, Bing, and LLM search engines.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Storefront** | Nuxt 3.15 (SSR / Nitro), Vue 3, TypeScript, Vuetify, JSON-LD Schema.org |
| **Backend API** | Laravel 10, PHP 8.3, MySQL 8.0, Sanctum Auth, Spatie RBAC, mPDF, PHPUnit |
| **Admin Dashboard** | Vue 3.5, Vite 7, Pinia, Axios, SWR `sessionStorage` Caching |
| **Payments & FinTech** | MyFatoorah, Tabby, Tamara, Madfu, Emkan BNPL v1.6, MISpay v1.2 (AES-256-GCM) |
| **Logistics & Comms** | Torod Aggregator API (AWB/Tracking), WhatsApp Business API (Hatif), Msegat SMS |
| **Infra & Edge** | Caddy v2 Reverse Relay, Cloudflare DNS/SSL, cPanel Passenger Node.js & PHP-FPM |
| **Analytics & SEO** | GA4, Google Ads, Meta Pixel & CAPI, Snapchat Pixel & CAPI, X Pixel, Bing & Google Webmaster |

---

## نبذة مختصرة بالعربية | Arabic Executive Summary

يمثّل هذا المستودع العام **ملفاً هندسياً ودراسة حالة معمارية** أعدّها ونفّذها **المهندس معتصم مكين الكامل (Mutasim Makin Alkamil)** لمنصة التجارة الإلكترونية الإنتاجية **سُحب (`suhob.sa`)** في المملكة العربية السعودية، ويستعرض الخبرة العملية في تصميم وتشغيل الأنظمة التجارية المتكاملة عالية الأداء:

- **معمارية منفصلة حديثة (Headless):** واجهة متجر `Nuxt 3 SSR`، خادم خلفي `Laravel 10`، ولوحة تحكم `Vue 3 + Vite 7`، مع مزامنة كتالوج لنظام `.NET 10 ERP`.
- **هندسة المدفوعات والأمان المالي:** ربط وتحصين **6+ بوابات دفع وتقسيط** مع التحقق الخادمي، منع التكرار، كشف اختلاف رقم الدافع، وجسر توجيه آمن ومقفول (`Caddy Reverse Relay`) للبوابات البنكية المقيدة بالـ IP.
- **هندسة الأداء بالأرقام:** خفض زمن استجابة إحصائيات لوحة التحكم من `27.2 ثانية` إلى `229 مللي ثانية` (`0.9 ms` بالكاش)، وقائمة الطلبات من `11.3 ثانية` إلى `116 مللي ثانية`.
- **اللوجستيات والأتمتة:** تنفيذ مزدوج ذكي (تركيب مجاني خلال 24 ساعة مقابل شحن طرود)، تحقق قياسي للعنوان الوطني السعودي المختصر (`4 أحرف + 4 أرقام`)، وإرسال تلقائي لرسائل تأكيد الطلب عبر واتساب بدون إبطاء.
- **النمو والظهور في محركات البحث والذكاء الاصطناعي (`SEO & GEO`):** 5 بكسلات إعلانية + `Dual CAPI` + هيكلة بيانات `JSON-LD` شاملة للكتالوج.

---

## Related Enterprise Architecture Series (by Mutasim Makin Alkamil)

This case study is part of a unified 3-repository enterprise digital ecosystem architected by **Mutasim Makin Alkamil (معتصم مكين الكامل)** in Riyadh, Saudi Arabia:

| Repository | Architectural Scope | Core Stack |
| :--- | :--- | :--- |
| **[Suhob E-Commerce Architecture](https://github.com/Asoomkamel/suhob-ecommerce-architecture)** *(This Repo)* | Headless Saudi E-Commerce, 6+ FinTech/BNPL Gateways, Performance Engineering & SEO/GEO | `Nuxt 3 SSR`, `Laravel 10`, `Vue 3`, `MySQL 8`, `Caddy` |
| **[Field Service & Multi-Branch ERP](https://github.com/Asoomkamel/field-service-erp-)** | 4-App Enterprise ERP, 57-Phase Zero-Downtime Migrations & Offline-First Technician Mobile App | `.NET 10`, `PostgreSQL 18`, `React 18`, `React Native`, `SignalR` |
| **[Enterprise AI & Omnichannel ERP Automation](https://github.com/Asoomkamel/enterprise-ai-erp-omnichannel-architecture)** | Autonomous WhatsApp/Voice AI Agent, MCP Server, Hybrid LLM & OWASP LLM Top 10 Guardrails | `MCP`, `Hybrid LLM`, `Node.js`, `WhatsApp Cloud API` |
| **[Official Engineering Portfolio](https://mutasim-s-murex.vercel.app/)** | Complete Profile, Robotics (MARS/ROS 2), Drones, AI/RAG, Embedded Systems & Demo Videos | `Next.js`, `SEO/GEO`, `llms.txt` |

---

## Author & Portfolio Contact | المؤلف والتواصل

Architected & Engineered by **Eng. Mutasim Makin Alkamil (المهندس معتصم مكين الكامل)** — *Computer & Control Engineer · Full-Stack, E-Commerce, ERP & AI Systems Architect (Riyadh, Saudi Arabia)*

- **Official Portfolio:** [mutasim-s-murex.vercel.app](https://mutasim-s-murex.vercel.app/)
- **LinkedIn:** [linkedin.com/in/mutasim-al-kamil-40a299318](https://www.linkedin.com/in/mutasim-al-kamil-40a299318)
- **GitHub:** [github.com/Asoomkamel](https://github.com/Asoomkamel) (`@Asoomkamel`)
- **Email:** [mutasimalkamil@gmail.com](mailto:mutasimalkamil@gmail.com)
- **WhatsApp:** [+966 59 915 1905](https://wa.me/966599151905)
- **Focus Areas:** Headless E-Commerce Architecture (`Laravel` · `Nuxt 3` · `Vue 3` · `MySQL`) · FinTech & Payment Integrations · Technical SEO & GEO (AI Search Optimization) · Enterprise ERP · Application Security
