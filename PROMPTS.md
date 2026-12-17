# Engineering Prompts & Milestone Log

A sanitized, chronological summary of the key prompts and engineering milestones used to take **TERRACOTTA ATELIER** from initial setup to a hardened full-stack production deployment.

---

## Phase 1 — Backend Schema, Seeding & Express API

1. **Prisma Schema & Environment Setup**
   - *Prompt focus:* Define `Product`, `ProductVariant`, `Booking`, `Order`, and `OrderItem` models in `prisma/schema.prisma`, configure `.env` placeholders, and bootstrap `server/index.ts`.
   - *Outcome:* Relational schema connecting catalog items, size/color stock counts, occasion date reservations, and order line items.

2. **Full 33-Piece Catalog Seeding**
   - *Prompt focus:* Update `prisma/seed.ts` to import all 33 products directly from `src/data/catalog.ts` (`INITIAL_PRODUCTS`) and upsert every item, GSM spec, rental pricing tier, Hero Rack flag, and size variant cleanly in Node.js (`npx tsx prisma/seed.ts`).
   - *Outcome:* Single source of truth between frontend catalog data and database seed records without Vite asset import errors in Node.

---

## Phase 2 — Full-Stack Frontend Integration

3. **API Service Layer & Component Wiring**
   - *Prompt focus:* Create `src/services/api.ts` and wire:
     - `App.tsx` catalog hydration via `fetchProductsFromBackend(INITIAL_PRODUCTS)` with static fallback
     - `ProductDetailModal.tsx` live rental calendar blocking via `checkProductAvailability`
     - `CheckoutModal.tsx` order submission via `submitAtelierOrder`
     - `AtelierStudioView.tsx` PIN-gated Admin Studio (`2026`), live order/booking ledger, and `toggleHeroRackItem`

4. **Unlimited Brass Showroom Rail**
   - *Prompt focus:* Remove the 6-hanger capacity cap across `storeLogic.ts`, `App.tsx`, `AtelierStudioView.tsx`, and `HeroShowroomRack.tsx` so any number of garments can hang and loop smoothly on the 3D rail.

---

## Phase 3 — Production Assets, Neon Migration & Payments

5. **Vercel Asset Bundling & ErrorBoundary**
   - *Prompt focus:* Resolve all catalog images using Vite-bundled asset imports (`import.meta.glob`) rather than raw `/src/assets/images/...` strings, configure `.npmrc` (`legacy-peer-deps=true`) and `vercel.json`, and wrap `<App />` in a resilient React `ErrorBoundary`.

6. **Neon PostgreSQL Migration**
   - *Prompt focus:* Follow `https://neon.com/get-started/prompt.md` using the Neon CLI (`neon init`), switch `prisma/schema.prisma` to `postgresql`, push the schema (`npx prisma db push`), and seed all catalog products into Neon.

7. **Razorpay Checkout, 7% GST Sync & Resend Emails**
   - *Prompt focus:* Add Razorpay Checkout.js, implement `verifyRazorpayPayment`, standardize GST to flat `7%` (`0.07`) across cart, checkout, and backend, and add `server/email.ts` using Resend to send `#F5F1EA` / `#B85038` HTML receipts on `PAID` and `COD` orders.

---

## Phase 4 — Performance, Bug-Hunt & Security Audit

8. **Comprehensive Audit & Hardening**
   - *Prompt focus:* Audit image loading (`eager` above the fold, `lazy` below), `localStorage` sanitization, rental overlap edge cases, authoritative server-side pricing, `crypto.timingSafeEqual` for Razorpay HMAC & Admin PIN, CORS allowlist, security headers, rate limiting, and `zod` input validation.
   - *Outcome:* Fixed `ta-18` missing image filename, moved order pricing/GST/stock/booking into an atomic server-side Prisma `$transaction`, fixed premature `PAID` status on unverified Razorpay orders, and verified all 15 unit tests and `tsc --noEmit`.
