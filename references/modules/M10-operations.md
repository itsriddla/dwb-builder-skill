# M10 — Operations & admin
From: BYND Studio (cleaning dispatch, roles), Shelly's Kitchen (owner dashboard, one-click refunds), Shelly's Locs (owner diary).

## Build
- `/admin` behind sign-in + `has_role(uid,'admin')`; staff role for limited views (e.g. scanner, today's bookings).
- Dashboard: today/this week bookings, new enquiries, orders to ship, revenue this month (from payments table).
- Booking admin: day/week view, move, cancel (+ refund via Stripe API), mark arrived/no-show.
- Content admin: simple editor for text/images/prices stored in a `site_content` table so the owner changes copy without a rebuild.
- Reviews: moderated review form (honeypot, owner approves before showing). Google reviews: curated badge linking to their Google profile, or Places API cache if they provide a key — never fake reviews.
- Dispatch links (`/job/$token`): hashed one-time link for cleaners/contractors with expiry.
- Connected ecosystem (Full World): one account and one admin across bookings, shop, events and content.

## Bespoke (quoted, never assumed)
Smart locks (Seam), Stripe Connect payouts, royalty splits, anything not in M01–M10.
