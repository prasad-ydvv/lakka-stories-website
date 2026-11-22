# LAKKA STORIES — Production Direct Checkout Integration Plan

Status: engineering preparation; NOT approved for production deployment.
Created: 2026-11-22
Base: current production storefront repository `prasad-ydvv/lakka-stories-website`, branch `main`.
Working branch: `production/direct-checkout-integration-2026-11-22`.

## 1. Objective

Connect the customer-facing storefront to a reviewed Razorpay + Shiprocket checkout while preserving the existing manual order-request flow as a fallback until the new flow passes all release gates.

This document is a release plan, not a deployment instruction. No production database, Edge Function, secret, DNS, Cloudflare Pages setting, Razorpay mode or customer checkout has been changed by creating this branch.

## 2. Verified production baseline (2026-11-22)

- Supabase project: `jdoxpxoyhppjglmdvnfq`, status ACTIVE_HEALTHY, region `ap-south-1`.
- Active production Edge Functions: `submit-order-request` v5, `track-order` v5, `create-checkout-order` v4, `verify-razorpay-payment` v4, `razorpay-webhook` v3.
- The current live `checkout.html` still invokes `submit-order-request`, displays “No payment now”, and does not collect payment.
- Production `create-checkout-order` v4 currently uses a fixed zero delivery charge; it does not consume a Shiprocket quote.
- Production Razorpay verification/webhook functions contain provider verification logic, but ACTIVE status does not establish that live credentials or live website approval are ready.
- Production has the existing `orders`, `order_items`, `products`, `owner_inventory`, `owner_stock_movements` and Razorpay foundation schema. It does not have `product_fulfilment_profiles`, `checkout_quotes`, `checkout_quote_items`, `checkout_payment_attempts`, `checkout_stock_reservations` or `checkout_shipping_quotes`.
- Production `owner_inventory` currently has zero rows. No tracked-stock mapping has been confirmed.
- Existing product records include `available`, `ask` and `made_to_order` catalogue states. Do not make all published products instantly purchasable.
- The production order schema currently supports `payment_method='prepaid'`; keep this compatible with current production checkout and historical data.

## 3. Candidate branch findings to resolve before reuse

The separate feature repository `lakkastories/lakka-stories-website`, PR #5, is a source reference only; do not merge it wholesale.

- PR #5 is OPEN, DRAFT and UNMERGED; 127 commits / 61 files changed.
- Latest candidate CI runs passed: domain tests run 44779416956 and local Supabase integration run 44779416885. These are local/mock tests, not live Razorpay/Shiprocket end-to-end evidence.
- The candidate quote handler requests Shiprocket for all destinations and does not implement free delivery for Telangana and Andhra Pradesh.
- Candidate quote and payment SQL currently support one product and quantity one per parcel only. Multi-item carts require owner-verified combined parcel presets; never infer or add dimensions.
- Candidate payment handlers are intentionally test-only and reject non-test Razorpay key IDs. They cannot be deployed unchanged for LIVE.
- Candidate payment migration changes the order payment method constraint to allow `razorpay` but omits the existing `prepaid` value. This must be reconciled and regression-tested before any migration.
- Candidate migration files are explicitly labelled local/review drafts and must not be applied directly to production.
- Static `checkout-payment-preview.html` is a simulation; it does not create provider orders or call production services.

## 4. Agreed customer and fulfilment rules

- Telangana and Andhra Pradesh: free delivery.
- Other PIN codes: live Shiprocket courier quote, only when Shiprocket confirms serviceability.
- No guessed/flat courier charge and no fallback quote when provider is unavailable.
- Quote calculation must not create a shipment, AWB, label or pickup.
- Ready-stock preparation: 1 working day.
- Made-to-order preparation: 4 working days.
- Customer-facing delivery estimate: 2–7 days as an estimate, not a guaranteed courier promise.
- Single-item parcel data must be measured on the actual packed item.
- Multi-item carts must use an explicitly owner-verified combined parcel preset; do not add dimensions or weights arithmetically.
- No product may enter online payment until its availability, physical stock or made-to-order capacity, fulfilment profile and packed parcel data are verified.
- Tax treatment remains disabled pending qualified review; do not infer GST registration or tax rates.

## 5. Implementation sequence

### A. Database compatibility first

1. Recover/compare the exact current production migration sources and deployed function baselines.
2. Preserve current `prepaid` payment-method compatibility and all existing manual order/tracking behavior.
3. Prepare additive private checkout tables and service-role-only RPCs for immutable quotes, quote items, payment attempts, shipping snapshots, stock holds, webhook inbox and refunds.
4. Verify RLS, grants, pinned search_path, SECURITY INVOKER/DEFINER decisions, manager authorization and indexes.
5. Test atomic stock holds, expiry, duplicate calls, rollback and concurrent last-unit attempts against an isolated database.
6. Verify backup and restore before any hosted schema mutation.

### B. Shipping quote

1. Validate origin, Turnstile hostname/action, PIN, customer input and cart on the server.
2. Reload product prices and availability from production database.
3. Load only active, owner-verified fulfilment profiles and package presets.
4. Apply free delivery to Telangana/AP; use Shiprocket for other destinations.
5. Persist a short-lived immutable quote bound to the cart, address, subtotal and exact shipping result.
6. Fail closed on invalid PIN, unavailable product, missing package profile, unsupported multi-item parcel, Shiprocket error or expired quote.

### C. Razorpay checkout

1. Use a versioned new payment-order endpoint rather than overwriting the active production endpoint during validation.
2. Create Razorpay order from the server-calculated, unexpired quote total only.
3. Preserve `prepaid` order schema compatibility and existing customer order/tracking records.
4. Verify browser signature and independently fetch payment state from Razorpay.
5. Confirm only provider-captured payments; process signed webhook events idempotently.
6. Release unpaid reservations exactly once; never release a paid/committed reservation.
7. Keep secrets exclusively in production Supabase secret storage; never place secrets in Git, frontend bundles, Notion or chat.

### D. Customer storefront

1. Implement a real mobile-first checkout UI in this production repository, with a feature flag initially OFF.
2. Show item prices, subtotal, free/quoted delivery, final payable, preparation lead time and 2–7 day estimated delivery wording before payment.
3. Use only server-returned quote and payment order identifiers.
4. Keep manual enquiry checkout available and visible as fallback until explicit release approval.
5. Provide clear pending, failure, retry, captured-needs-review and paid confirmation states.
6. Never display a success state solely from a browser callback.

## 6. Required test gates

- Price tampering, unavailable/unpublished product, malformed cart and duplicate cart lines.
- Telangana/AP free delivery; other-state live Shiprocket quote; invalid/unserviceable PIN; Shiprocket timeout/auth failure.
- Turnstile failure, origin rejection, changed address/cart/subtotal, expired quote and quote replay.
- Verified parcel profile, multi-item preset guard, missing inventory mapping and made-to-order lead time.
- Concurrent requests for last stock unit; reservation expiry, release, consume and replay.
- Razorpay Test Mode success, authorized-not-captured, failed, cancelled, retry, invalid signature, amount mismatch, provider lookup failure.
- Webhook raw-body signature, duplicate event, out-of-order event, refund and reconciliation.
- Existing manual order request, order tracking, admin order views and historical orders remain compatible.
- Mobile and desktop keyboard/form/network/retry regression.
- RLS/grants checks as anon, authenticated manager and service role; no secrets/PII in logs or browser responses.
- Real isolated HTTPS webhook delivery with Razorpay Test Mode before any LIVE plan.

## 7. Production release gates

Do not deploy or enable the feature until:
- Isolated staging tests pass on the exact release candidate.
- Physical stock and package measurements are owner-verified for each enabled product.
- Shiprocket API account, pickup PIN, serviceability and credentials are verified.
- Razorpay website LIVE approval and production credentials/webhook setup are confirmed.
- Cloudflare Turnstile production hostname and Pages custom domain/HTTPS are confirmed.
- Backup/restore and rollback plan are evidenced.
- No unresolved critical/high security findings remain.
- Owner reviews the final staging checkout and separately approves each production-impacting migration/deployment and any live payment smoke test.

## 8. Current state

- Working branch created from production storefront `main`.
- This commit adds planning documentation only.
- No storefront source code changed yet.
- No production Supabase migration/function/secret changed.
- No Cloudflare Pages/DNS change.
- No Razorpay LIVE mode or payment activity.
