# Project memory

## Product intent & audience

- **Shadowmarket** — Vite + React consumer marketplace with India context (GSTIN, Indian couriers: Delhivery, Blue Dart, DTDC, India Post, Shiprocket); production-ready and fully featured.
- Core entities: products, orders, disputes, brand tokens (+ settings), wallet transactions, seller profiles.
- Multi-role: buyers, sellers, brands, admins, and a Superadmin with elevated powers (seller verification approvals).
- Consumer-facing surfaces: full-screen product detail pages, Amazon-style My Purchases, buyer bag (cart), and a **Live Waves / tiered cashback bounty system** (tier ladder per product, time-bound waves).

## Brand personality & voice

- "Shadowmarket" implies a sleek, edgy/underground marketplace aesthetic; no explicit voice defined beyond the `.bolt/prompt` directive for beautiful, non-cookie-cutter designs.

## Visual design & UX direction

- JSX + Tailwind CSS; icons from `lucide-react` only; no other UI/theme/icon packages.
- **Product detail (mobile-app-like full page):** sticky top bar (back, storefront title, share/bag); full-width square image stage with thumbnails; brand row with "Official Brand" / "Authorized Store" badge; star rating + reviews; price card with escrow callout (cashback + whole-rupee 1.25x store credit); size/color pills with stock indicator; 3-point Escrow Protection strip; verified-buyer reviews.
- **Action bar:** outlined "Add to Bag" (flips to "Added ✓" ~1.5s) + primary emerald "Buy Now • Escrow" on one line; product page renders its own toast with clickable "View Bag" (shared toast system lacks click-action support).
- **Header bag button:** bag icon + visible "Bag" label + bright green live count badge — labels required on primary actions, not bare icons.
- **My Purchases:** one-line expandable "(i)" info bar; horizontal 4-step tracker (Ordered → Shipped → Delivered → Bounty Unlocked); Track Live ↗ / copy-AWB / Confirm Delivery / Report Issue actions. Wave badge shown only when order explicitly references a wave started before the order — no inferred upgrades.
- **Shopping Bag:** per-item cashback pill, tier ladder, "Max Tier Unlocked!" status, Order Summary "Total Cash Back Bounty" (cashback × qty) all live-sync from current wave data; image placeholder for missing thumbnails.
- Established patterns: multi-step publish wizard; dashboard cards with status banners ("under review", "listings hidden until approved"); verification queue with type badges; one-tap copy-AWB; D2C vs Authorized Store toggles.
- Graceful empty/error states; buyer UI is mobile-app-style (full-screen pages, tap-first) rather than modal-heavy.

## Decisions, constraints & rationale

- **Hard preservation rules (explicit):** NEVER run Bolt database migrations, NEVER modify `src/lib/supabase.ts` or `.env`, NEVER connect a new Bolt database. App connects to external production Supabase via env vars `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` (URL must not include `/rest/v1/`).
- **Backend security & financial logic live in Supabase Postgres:**
  - RLS hardened across all 16 public tables.
  - Wallet store credit conversion via `supabase.rpc('boost_bounty_to_brand_tokens', { p_brand_name, p_amount })` with whole-rupee 1.25x math — never client-side inserts to `brand_tokens`/`wallet_transactions`.
- **Cashback bounty resolution:** one shared helper reads both English and DB-style field names, resolves price from live product (fallback chain: price → retail → sale → base → MRP), applies a never-fall ratchet, returns whole rupees. Single source used by feed cards, Live Waves strip, product callout, and tier tiles — fixes ₹0 cashback bug from blank wave price fields.
- **Bag checkout** attaches the live wave + correct bounty to each order at checkout; bag display reads live wave data, not cached tiers.
- **2-track seller verification** on `profiles` (`seller_type`, `gstin`, `verification_status`, etc.): brand_owner (D2C) vs authorized_store; listings hidden until Superadmin approves.
- **Store-scoped credits for resellers:** 1.25x store credit issued under storefront name so boosts apply catalog-wide.
- **Courier logic** in `src/utils/courierTracking.ts`: per-courier AWB validation and tracking URL building; degrades gracefully; opens in new tab.
- Schema treated as fixed; production build passes. Strict type check has **5 pre-existing errors** (brand dashboard + courier utility) — untouched files, not regressions.

## Open questions & assumptions

- Full scope of `brand_tokens` vs `brand_token_settings` distinction still unclear.
- Roles beyond admin/brand/seller/Superadmin assumed; buyer auth model unconfirmed.
- Live flows untested in browser: real Delhivery AWB dispatch test and one verification submission pending.
- Whether "View Bag" route / bag page verified end-to-end; add-to-bag persistence model (local state vs DB) not documented.
- Whether the 5 pre-existing type errors should be fixed in a dedicated pass.
- Responsive breakpoints, palette, typography specifics still to be defined per design requests.