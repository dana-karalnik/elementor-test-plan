# Test Plan: Blocking Purchase of Elementor PRO for Ineligible Users

**Author:** Dana Karalnik  
**Date:** March 2026

---

## 1. Objective

Verify that Elementor PRO cannot be purchased by users who are ineligible (already have active subscription, blocked by product rules, or race conditions). Ensure correct system behavior and user experience in a distributed Store ecosystem.

---

## 2. System Context

**Services Involved:**

- **Frontend (FE)** – Pricing / Checkout UI  
- **Checkout / BFF** – Orchestrates services, maps business decisions to UI  
- **Eligibility Service** – Validates business rules  
- **Cart Service** – Manages cart items  
- **Subscription Service** – Source of truth for subscription status and order history  
- **Product Catalog** – SKU metadata  

**Main Risks:**

| Risk | Impact | Priority |
|------|--------|---------|
| Eligible user incorrectly blocked | Revenue loss | P0 |
| Ineligible user completes purchase | Double charge | P0 |
| Race condition during checkout | Bypass validation | P0 |
| Eligibility service fails open | Silent purchase corruption | P0 |
| Cart cleanup failure | Data inconsistency | P1 |
| Retry creates duplicate purchase | Data integrity issue | P1 |
| Incorrect error message | UX inconsistency | P2 |

---

## 3. Architecture Overview

```
User
  |
  v
Frontend (FE)
  |
  v
Checkout / BFF
  |
  +----> Eligibility Service
  |          |
  |          v
  |     Validate subscription
  |
  v
Subscription Service
  |
  v
Subscription Created
```

**Potential Failures:**

- Service timeouts  
- Partial failures  
- Inconsistent state  
- Retry / duplicate requests  

---

## 4. Test Strategy

**Layered Approach:**

| Layer | Purpose |
|-------|---------|
| Unit | Validate eligibility decision logic |
| Contract | Ensure services agree on API schemas |
| Integration | Validate orchestration between services |
| E2E | Validate critical user journeys, including UX |

---

## 5. E2E Test Scenarios (Playwright)

| Scenario | Precondition | Action | Expected Result |
|----------|-------------|--------|----------------|
| Eligible user completes purchase | No active PRO | Click “Buy PRO” | Checkout succeeds, cart updated, subscription created |
| Active PRO user blocked | Active PRO | Click “Buy PRO” | 409 Conflict, reasonCode=ALREADY_HAS_ACTIVE_PRO, cart item removed, message shown, CTA: Manage Subscription |
| Mid-session subscription activation | No active PRO at page load, PRO becomes active before checkout | Click “Buy PRO” | Checkout blocked, cart cleanup, correct message |
| Retry protection | Active PRO | Submit POST /checkout/start twice | Cart item created once, duplicate purchase prevented |
| Eligibility service fails | Service returns 500 | Click “Buy PRO” | Purchase blocked (fail-closed), cart cleaned up, error returned |

---

## 6. Integration Tests

**Checkout / BFF Orchestration:**

- **Active subscription block flow:**  
  - Mock Eligibility → ineligible  
  - Cart → add success  
  - Assertions: Cart created, eligibility check executed, cart item deleted, 409 response, correct payload  

- **Eligible flow mirror test:**  
  - Mock Eligibility → eligible  
  - Assertions: Cart cleanup NOT executed, checkout continues  

- **Fail-closed policy test:**  
  - Eligibility → 500  
  - Assertions: Checkout blocked, cart cleaned up, error returned  

- **Idempotency test:**  
  - Simulate repeated POST /checkout/start  
  - Assertions: Single cart item, no duplicate subscription  

---

## 7. Contract Testing

| Consumer | Provider | Validation |
|----------|---------|------------|
| BFF | Eligibility Service | response schema (eligible, reasonCode, meta) |
| BFF | Cart Service | cart creation & deletion response format |
| BFF | Subscription Service | subscription list structure |
| Frontend | BFF | error response shape |

**Notes:** reasonCode must be enum, required fields never null, payload matches FE expectations.

---

## 8. Test Data Strategy

- **Setup through APIs only**  
- **Unique user per test**  
- **Deterministic test states**  

| State | Setup |
|-------|-------|
| No subscriptions | Fresh user |
| Active PRO | Seed active subscription |
| Expired PRO | Seed expired subscription |
| Cancelled PRO | Seed cancelled subscription |

---

## 9. Distributed System Considerations

- **Fail-Closed:** Purchase blocked if eligibility cannot be determined  
- **Concurrency:** Parallel checkout attempts cannot both succeed  
- **Idempotency:** Retries must not create duplicates  
- **Final Validation:** Eligibility verified at payment, not only cart add  

---

## 10. Observability

- Alert on spike of 409 responses  
- Alert on cart cleanup failures  
- Log all block events: userId, cartId, sku, reasonCode, correlationId  

---

## 11. Flow Diagram (simplified)

```
User clicks "Buy PRO"
       |
       v
   Frontend FE
       |
       v
   Checkout/BFF
   |         \
   v          v
Eligibility   Cart Service
Check         (add item)
   |
   v
Subscription Service
   |
   v
Decision: eligible? → yes → proceed
                   → no → remove cart item, show message
```

