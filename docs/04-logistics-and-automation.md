# 04 — Dual Fulfillment, Logistics & WhatsApp Automation

## Smart Dual-Fulfillment Checkout Engine

Operating both **in-house technician fleets** (Riyadh & Eastern Province) and **third-party national couriers** (rest of Saudi Arabia) requires precise fulfillment logic across the storefront, backend pricing engine, payment gateways, and admin dashboard.

```mermaid
flowchart TD
    CITY["Customer Selects Delivery City"] --> CHECK{"City in Branch\nCoverage Zone?"}
    CHECK -->|Yes: Riyadh / Eastern Province| CHOICE["Manual Toggle Available"]
    CHOICE -->|Default| INST["Free Delivery + 24h Installation\n(fulfillment_type: branch, Fee: 0 SAR)"]
    CHOICE -->|Optional| SHIP1["Express Doorstep Shipping\n(fulfillment_type: torod)"]
    CHECK -->|No: Other KSA Cities| LOCK["Installation Auto-Disabled (Grayed)\nShipping Auto-Selected"]
    LOCK --> SHIP2["Express Shipping Mode:\n- Hide District & Delivery Slot\n- Require Short National Address (4L+4D)\n- Fee: Flat Rate or Free >= Threshold"]
```

### Key UX & Engineering Highlights
- **End-to-End Fulfillment Synchronization:** The selected `fulfillment_type` (`branch` vs `torod`) is synchronized across storefront totals, Laravel `OrderService` / `DeliveryTrait` pricing calculations, payment gateway payloads, invoices, and admin filters—preventing any discrepancy between charged and displayed shipping fees.
- **Saudi Short National Address (`4L+4D`) Enforcement:** In shipping mode, the checkout dynamically swaps the neighborhood field for a strictly validated Saudi Short National Address (`^[A-Z]{4}[0-9]{4}$`, e.g., `RRRD2929`) with automatic uppercase normalization and Arabic-to-Western numeral conversion (`٠-٩ → 0-9`), persisted alongside the city name for zero-ambiguity courier dispatch.
- **Mobile-First Conversion Layout:** On mobile viewports, the order summary card dynamically repositions directly above the primary checkout CTA, unnecessary sections (delivery time slots in shipping mode, redundant boxes) are hidden, and order notes remain compact and immediately accessible.

---

## Torod Logistics Hub Integration

Integrated directly with the **Torod Production Aggregator API** inside the Admin Dashboard (`TorodShippingView`):
- **Live Wallet & Operations Overview:** Real-time wallet balance inspection, active warehouse verification, and instant visibility into ready-to-ship orders.
- **End-to-End Dispatch Pipeline:** Single-click `createOrder → getCourierPartners → shipOrder` workflow supporting major Saudi carriers (`SMSA`, `Aramex`, `Naqel`, `RedBox`, `Aymakan`) with direct AWB waybill PDF retrieval and live tracking.
- **Dynamic Policy Control:** Admin UI toggles for active shipping cities, branch vs courier classification, flat shipping fee, and free-shipping threshold—all backed by cache-invalidated settings.

---

## Automated WhatsApp Order Confirmations

Integrated with **Hatif WhatsApp Business API** using Meta-approved `Utility` templates:

- **Three Unified Confirmation Triggers:**
  1. **Online Payment Confirmation** (`PaymentService::markOrderAsPaidStatus`).
  2. **Cash on Delivery Placement** (`Website\OrderController::store`).
  3. **Manual Admin Confirmation / Payment Edit** (`Dashboard\OrderController::updatePaymentDetails` & `confirmPayment`).
- **Zero-Latency Execution:** Dispatched via Laravel's `dispatch()->afterResponse()` so customer checkout and admin saves never wait on external messaging APIs.
- **Strict Idempotency:** Protected by an atomic 7-day `Cache::add("hatif_order_confirmed_sent_{$order->id}", ...)` lock—guaranteeing customers receive **exactly one** confirmation message even if multiple webhooks arrive or an admin updates order details later.
- **Dynamic Template Hydration:** Automatically resolves customer name, formatted Saudi phone (`9665XXXXXXXX`), order number, total amount, **actual payment method** (including updated methods after admin edits), and direct order tracking link.
