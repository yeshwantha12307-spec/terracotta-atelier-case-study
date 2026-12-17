# How We Made TERRACOTTA ATELIER

## 1. Visual Identity & Storefront Craft

The design system draws from Jaipur sunlit plaster ateliers and handloom textile studios:
- **Color Palette:** Alabaster Parchment (`#F5F1EA`), Warm Linen (`#EBE5DA`), Kiln Terracotta (`#B85038`), Deep Charcoal (`#181818`), and Burnished Brass (`#C5A059`).
- **3D Showroom Brass Rail (`HeroShowroomRack.tsx`):** Garments with transparent alpha cutouts (`isCutout === true`) hang on a cylindrical brushed-brass rod anchored by walnut brackets. A `requestAnimationFrame` loop glides the rail at `92 px/s`, wrapping seamlessly across duplicate item sets via `wrapTrackOffset` while pausing on hover, touch drag, or open modals.
- **2.5x Textile Weave Loupe (`TextileLoupeSection.tsx`):** Lets buyers inspect high-resolution weave macros (Murshidabad raw silk zardozi, Banarasi katan, Kanchipuram korvai, Deccan linen) with synchronized cursor magnification.
- **Editorial Lookbook & Archive Grid (`LookbookBentoGrid.tsx`, `CatalogSection.tsx`):** Asymmetric bento storytelling paired with a sticky pill filter bar for occasions (`Bridal`, `Festive`, `Sangeet`, `Menswear`, `Rental Ready`) and quick 3-day date availability filtering.

---

## 2. Database Architecture & Neon PostgreSQL Migration

Initially prototyped against local SQLite for zero-setup iteration, the persistence layer was migrated to **Neon PostgreSQL** via Prisma ORM:
- **`Product` & `ProductVariant`:** Stores pricing (direct buy, 3-day rental, 7-day rental, refundable deposit), craft specs (GSM, origin, stitch density, composition), hero rack ordering, and per-size stock counts.
- **`Booking`:** Locks inclusive `[startDate, endDate]` rental ranges per `productId` and `size`, preventing overlapping reservations.
- **`Order` & `OrderItem`:** Captures itemized purchases and rentals, shipping details, bespoke measurements, promo discounts, 7% GST, and payment state.
- **Unified Seed (`prisma/seed.ts`):** Imports `INITIAL_PRODUCTS` directly from `src/data/catalog.ts`. Using `typeof import.meta.glob === 'function'` in `catalog.ts` allows Vite to bundle hashed `.jpg` assets in the browser while letting `tsx` resolve clean path strings in Node.js.

---

## 3. Checkout, Razorpay & Resend Integration

1. **Client (`CheckoutModal.tsx` & `src/services/api.ts`):**
   - Validates delivery address fields and guards against empty-cart submission.
   - Submits the cart items and promo code (`ATELIER10`) to `POST /api/orders`.
   - If the backend is unreachable (network `TypeError`), falls back gracefully to a local confirmation receipt so static previews remain interactive.
2. **Payment Verification (`POST /api/payments/verify`):**
   - When `razorpayOrderId` is returned, `Checkout.js` opens the `#B85038`-themed Razorpay modal with the server-calculated `totalAmount * 100` paise.
   - Upon completion, `verifyRazorpayPayment` posts `razorpay_order_id`, `razorpay_payment_id`, `razorpay_signature`, and `orderId` to the server, which checks the HMAC-SHA256 digest via `crypto.timingSafeEqual` before marking the order `PAID`.
3. **Transactional Receipts (`server/email.ts`):**
   - Asynchronously sends an inline-styled HTML receipt via Resend (`onboarding@resend.dev` default or `RESEND_FROM_EMAIL`), guarded safely if `RESEND_API_KEY` is absent so email issues never fail checkout.

---

## 4. Performance, Bug-Hunt & Security Audit

Key improvements landed during the final engineering audit:
- **Authoritative Server-Side Pricing:** Replaced client-trusted totals with server-computed prices, rental tier math, `ATELIER10` promo validation, 7% GST, shipping threshold (`₹15,000`), and atomic `prisma.$transaction` stock/booking writes.
- **Payment Status Integrity:** Fixed online orders being marked `PAID` before Razorpay callback verification; online orders now initialize as `PENDING` and only flip to `PAID` on verified HMAC match.
- **Edge & Abuse Protection:** Added strict CORS origin allowlisting, security headers (`X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `HSTS`), `zod` payload validation, `100kb` JSON limit, and per-IP rate limiters on order, verify, and admin endpoints.
- **Client Resilience & Performance:** Added lazy image loading below the fold, `localStorage` runtime validators for cart/rack/bookings/wishlist, `Navbar` timer cleanup, `Cache-Control` headers on `/api/products`, and fixed the broken `ta-18` image filename (`hanger_emerald_sherwani_1797458504407.jpg`).
