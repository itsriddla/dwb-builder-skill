# M06 — Events, tickets & access
From: Ronin Bar (tiered ticketing, QR passes, staff door scanner), BYND Studio (smart-lock codes — bespoke).

## Data
`events` (title, starts_at, ends_at, capacity, cover image, published), `ticket_tiers` (event_id, name, price_pence, quantity, sales_end_at), `tickets` (tier_id, order_id, holder_name, holder_email, code unique, checked_in_at).

## Build
- Seat/capacity check with a Postgres advisory lock (or `select … for update` on the tier) inside checkout creation so you never oversell.
- Webhook issues tickets: random 16+ char code, QR image generated client-side from the code, emailed with "Add to Google Calendar" link and Apple Wallet-style pass page `/ticket/$code`.
- Staff scanner `/scan` (staff role only): camera QR reader, server function marks `checked_in_at` atomically; second scan shows "Already scanned at 21:04" in red. Works on a phone in the dark: big type, high contrast.
- Promo codes reuse M03.

## Gotchas
- Sold-out state per tier; sales close at sales_end_at.
- Smart lock PIN codes (Seam) = bespoke, quoted.
