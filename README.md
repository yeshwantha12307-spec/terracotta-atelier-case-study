# TERRACOTTA ATELIER — Engineering Case Study

Architectural Indian couture & contemporary tailoring e-commerce and occasion-rental platform built with React 19, Vite 8, Express, Prisma ORM, Neon PostgreSQL, Razorpay, and Resend.

- **Live Storefront (Vercel):** https://terracottaatelier.vercel.app
- **Live Backend API (Render):** https://terracotta-atelier.onrender.com
- **Main Application Repo:** https://github.com/yeshwantha12307-spec/terracotta_atelier

---

## System Architecture

![TERRACOTTA ATELIER Architecture](assets/architecture.svg)

---

## Case Study Documents

- [How We Made It (`HOW_WE_MADE.md`)](HOW_WE_MADE.md) — End-to-end engineering narrative covering UI/UX craft, database migration to Neon PostgreSQL, payment & email integration, and security/performance hardening.
- [Engineering Prompts Log (`PROMPTS.md`)](PROMPTS.md) — Chronological build, integration, and audit prompts used across the project lifecycle.
- [Core Pseudocode (`PSEUDOCODE.md`)](PSEUDOCODE.md) — Algorithmic blueprints for the 3D showroom marquee, rental overlap checks, authoritative server pricing (7% GST), Razorpay HMAC verification, and Resend dispatch.

---

## Visual Walkthrough (Live Deployment Captures)

### 1. Hero 3D Brass Showroom Rack & Floating Alabaster Navbar
![Hero Showroom Rack](screenshots/01-hero-showroom-rack.png)

### 2. Editorial Lookbook Bento Grid
![Lookbook Bento Grid](screenshots/02-lookbook-bento-grid.png)

### 3. Couture Archive Grid & Sticky Occasion Filters
![Atelier Catalog Grid](screenshots/03-atelier-catalog-grid.png)

### 4. Interactive 2.5x Textile Weave Macro Loupe
![Textile Weave Loupe](screenshots/04-textile-weave-loupe.png)

### 5. Product Detail & Occasion Date Booking Modal
![Product Detail and Booking Modal](screenshots/05-product-booking-modal.png)

### 6. Responsive Mobile Showroom (`390×844`)
![Mobile Showroom](screenshots/06-mobile-showroom.png)

---

## Key Engineering Highlights

- **Zero-Jump 3D Brass Showroom Rail:** Frame-rate-independent `requestAnimationFrame` horizontal marquee with modular offset wrapping (`wrapTrackOffset`), unlimited hanger curation, and GPU-composited `translate3d` / `rotateY` transforms respecting `prefers-reduced-motion`.
- **Dual-Mode Catalog (Purchase + Date-Based Rentals):** Real-time availability checks (`GET /api/bookings/availability/:productId`) block reserved dates on the calendar and enforce server-side overlap checks inside an atomic Prisma `$transaction`.
- **Authoritative Server Pricing & 7% GST:** `POST /api/orders` resolves product IDs/SKUs/slugs from Neon PostgreSQL, recomputes subtotals, `ATELIER10` discounts, flat 7% GST, deposits, and courier fees server-side, and creates Razorpay orders using the verified server total.
- **Constant-Time Security & Transactional Receipts:** `POST /api/payments/verify` checks HMAC-SHA256 signatures with `crypto.timingSafeEqual` before flipping `paymentStatus` to `PAID` and dispatching inline-styled HTML receipts via Resend.
- **Static Fallback Resilience:** Every asset in `src/data/catalog.ts` resolves via Vite `import.meta.glob` in production builds while falling back to plain path strings in Node.js (`npx tsx prisma/seed.ts`), and the frontend gracefully falls back to local catalog/receipt state if the backend API is unreachable.
