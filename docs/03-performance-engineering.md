# 03 — Performance Engineering Case Study

## Methodology

Every optimization was driven by **evidence-based profiling**—measuring cold and warm response times, SQL query counts, payload sizes, and browser network waterfalls against live production workloads before writing a single line of code.

---

## Key Bottlenecks Identified & Resolved

### 1. Dashboard Analytics Endpoint (`27,263 ms → 229.7 ms` Cold / `0.9 ms` Warm)
- **Root Cause:**
  - Regional order aggregations executed `JSON_EXTRACT(address, '$.region_id')` across the full `orders` table, preventing MySQL from using any B-Tree index (`~17 seconds` alone).
  - Four separate `PageVisit::whereDate()` calls forced repeated table scans.
  - Runtime `Schema::hasColumn()` introspection ran on every request.
- **Engineering Fix:**
  - Migrated regional aggregation to an indexed `address_region_id` column (**`17,000 ms → 5.3 ms`**).
  - Consolidated 4 `whereDate()` scans into a single indexed range scan (**`1.9 ms`**).
  - Removed runtime schema checks and implemented 300-second server caching.

### 2. Orders Management Listing (`11,366 ms → 116.1 ms`)
- **Root Cause:**
  - Loading the orders table synchronously invoked external payment gateway sync methods (`syncPendingMadfuOrders`, `syncPendingMyFatoorahOrders`), blocking the HTTP response whenever upstream gateways were slow.
  - Missing eager loads for `deliveryMethod` and `coupon` plus an automatic `receipt` media accessor triggered N+1 queries on every row.
- **Engineering Fix:**
  - Offloaded pending-order gateway synchronization to **`dispatch()->afterResponse()`**, completely decoupling admin UI latency from external API response times.
  - Added slim eager loading (`deliveryMethod:id,name`, `coupon:id,code`) and stripped the heavy `receipt` accessor from list responses (`setAppends(['translated_status'])`).
  - Reduced SQL execution time to **`35.8 ms`** and total endpoint response time to **`116.1 ms`** (**~98x faster**).

### 3. Regions & Cities Reference Data (`2,096 ms / 740 KB → 28 ms / 329 KB`)
- **Root Cause:** Every visit to the Orders screen fetched an uncached, deeply nested `regions -> cities` payload (`740 KB` raw JSON).
- **Engineering Fix:**
  - Applied 1-hour server-side caching (`Cache::remember`) with slim column selection (cutting payload size by **55%**).
  - Paired with a 1-hour browser `sessionStorage` cache so repeat visits resolve in **`0 ms`** with zero network calls.

### 4. Header Notification Polling (`2,946 ms / 32 queries → 86.7 ms / 11 queries`)
- **Root Cause:** The admin header polled `/dashboard/orders/notifications` at a tight interval, loading default `Order` relationships (`items` and Spatie `media`) for every notification row—even when the browser tab was inactive.
- **Engineering Fix:**
  - Applied `Order::without(['items', 'media'])->select(...)` on the backend (**34x faster**).
  - Tuned polling to 45-second intervals and paused polling automatically when `document.hidden === true`.

### 5. Visit Statistics & Client-Side SWR Architecture (`7,170 ms → 5.3 ms`)
- Introduced a `?lite=1` projection reducing response size from `12.8 KB` to `0.4 KB`, backed by 300-second server cache and a 5-minute **Stale-While-Revalidate (SWR)** `sessionStorage` layer on the Vue 3 dashboard so the UI renders instantaneously while refreshing silently in the background.

---

## Performance Transformation Summary

```mermaid
xychart-beta
    title "API Response Time Reduction (Milliseconds - Lower is Better)"
    x-axis ["Dashboard KPIs", "Orders List", "Visit Stats", "Notifications", "Regions API"]
    y-axis "Latency (ms)" 0 --> 28000
    bar [27263, 11366, 7170, 2946, 2096]
    bar [230, 116, 5, 87, 28]
```

*(First series: Before Optimization · Second series: After Optimization)*
