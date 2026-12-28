# 02 — FinTech Payments & Security Hardening

## Multi-Gateway Payment Architecture

E-commerce conversion in Saudi Arabia depends heavily on offering trusted local debit (`Mada`), Apple Pay, and **Buy Now, Pay Later (BNPL)** installment options. The platform orchestrates **6+ independent payment providers** behind a unified `PaymentService` abstraction:

| Provider | Payment Type | Key Engineering Highlights |
| :--- | :--- | :--- |
| **MyFatoorah** | Mada, Visa, Mastercard, Apple Pay | Real-time callback verification + immediate payer metadata extraction |
| **Tabby** | 4-Installment BNPL | Webhook + `getPayment` post-response payer phone enrichment |
| **Tamara** | Split-in-4 BNPL | Webhook + `getOrderDetails` post-response payer phone enrichment |
| **Madfu** | Flexible BNPL | Non-blocking background sync (`afterResponse`) + scheduled reconciliation CLI |
| **Emkan BNPL (v1.6)** | Shariah-Compliant BNPL (`400 – 20,000 SAR`) | Strict v1.6 compliance, dynamic limits, admin cancel/refund APIs, locked ERP egress relay |
| **MISpay (v1.2)** | 0% Interest BNPL (`≥ 145 SAR`) | Cached JWT auth + local `AES-256-GCM` (`PBKDF2-HMAC-SHA256`) payload decryption |
| **Cash on Delivery** | Offline / Hybrid | Instant dashboard toggle + automatic WhatsApp order confirmation |

---

## Defense-in-Depth Security Controls

### 1. Server-Side Payment Verification & Row-Level Idempotency
Client-side redirects are **never trusted** as proof of payment. Every payment confirmation follows a strict server-verified state machine:

```mermaid
sequenceDiagram
    participant Customer
    participant Gateway as Payment Gateway
    participant API as Core Laravel API
    participant DB as MySQL (Row Lock)
    participant WA as WhatsApp (afterResponse)

    Customer->>Gateway: Completes Checkout
    Gateway->>API: Webhook / Callback Notification
    API->>Gateway: Independent Server-to-Server Status Query
    Gateway-->>API: Confirmed Status (e.g. COMPLETED / PAID)
    API->>DB: SELECT ... FOR UPDATE (lockForUpdate)
    Note over API,DB: Prevents race conditions & blocks<br/>downgrading already-paid orders
    API->>DB: Commit PAID Status + Metadata
    API-->>Customer: Redirect to HMAC-Signed /payment-success?ts=...&sig=...
    API--)WA: Non-blocking Order Confirmation (7-day lock)
```

- **No Downgrades:** Once an order reaches `PAID`, late `EXPIRED` or `CANCELED` webhooks are rejected safely.
- **HMAC-Signed Success URLs:** Storefront `/payment-success` pages verify a short-lived server-generated signature (`ts` + `sig`) before displaying confirmation and firing conversion pixels.
- **Expired Link Hygiene:** Temporary gateway checkout URLs are automatically hidden from paid/completed orders in the admin UI, remaining copyable only for unpaid `waitingForPayment` orders.

### 2. Zero-Trust Reverse Relay for Strict IP-Allowlisted Banking APIs
**Challenge:** Shared hosting environments lack a dedicated static outbound IP, whereas regulated financial gateways enforce strict IP allowlisting at their WAF/API Gateway layer.

**Solution:** Architected a lightweight, zero-trust **Caddy v2 HTTPS Reverse Relay** hosted on the organization's dedicated static-IP server:
- **Dual-Layer Access Control:** Requests are rejected with `403 Forbidden` unless **both** conditions match:
  1. `remote_ip` strictly matches the storefront API server IP.
  2. `X-Emkan-Relay-Secret` header matches a 256-bit cryptographically random shared secret.
- **Header Sanitization:** The relay strips the internal secret and forwarding headers before proxying over TLS (`verify => true`) to the financial gateway.
- **Zero Impact on Co-Hosted Services:** Isolated under a dedicated `handle_path` block with automated config validation (`caddy validate`) and zero-downtime reload.

### 3. Automated Gateway Payer-Phone Mismatch Detection
**Real-World Problem:** Customers frequently register on the store with one mobile number, then authenticate at a BNPL gateway (e.g., Tamara or Tabby) with a different family member's or secondary phone number—creating confusion for fulfillment and customer support teams.

**Solution:**
- Upon payment confirmation, `PaymentService` extracts the gateway's actual payer phone (`payer_phone`) and name via `dispatch()->afterResponse()` and persists them in `orders.payment_metadata`.
- The Admin UI normalizes both numbers (stripping country codes/leading zeros) and surfaces a calm, high-clarity **«Payer Phone Used at Gateway»** badge with one-click copy and direct WhatsApp link **only when the payer phone differs from the account phone**.

### 4. Admin Payment Reconciliation Workflow
When a customer switches payment methods offline (e.g., an unpaid Tabby order later paid via a Tamara link), authorized admins can update `payment_status`, `payment_method_id`, and `transaction_id` directly from the Order Details modal—automatically confirming the order and dispatching the WhatsApp confirmation reflecting the **newly selected payment method**.
