# M03 — Payments, deposits & splits
From: Shelly's Locs (£15 deposit + finalize), BYND Studio (promo codes, pay links, guest checkout), Ronin Bar (idempotent webhook).

## Build
- Use Lovable's built-in Stripe payments setup on the client's account; test mode until handover.
- Server function creates the Checkout Session with amounts computed on the server from DB prices (never trust client prices). Metadata: booking/order id.
- Webhook route `/api/public/payments/webhook`: verify signature, store event id in `stripe_events` (unique) to make it idempotent, then on `checkout.session.completed` atomically confirm the booking/order. If the slot was lost meanwhile, refund automatically and email the customer.
- Deposits: per-service `deposit_pence`; remainder paid on the day (shown on confirmation).
- Promo codes: `promo_codes` table (code, percent_off or amount_off_pence, max_uses, used_count, expires_at); evaluate and increment server-side inside the same transaction.
- Pay links (`/pay/$token`): hashed one-time token, expiry, amount set by owner.
- Records: owner payments view from webhook data, CSV export.

## Gotchas
- Never confirm from the success URL. Handle `checkout.session.expired` to release holds.
- Refund policy text must match BUILD-BRIEF exactly.
- Stripe Connect payout splits = bespoke, quoted.
