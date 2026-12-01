# M07 — Accounts & CRM
From: BYND Studio (profiles, credits, memberships), Shelly's Locs (owner client notes).

## Build
- Sign-in with email/password + Google. `profiles` table (id → auth user, name, phone, marketing_opt_in). Roles in a separate `user_roles` table with a `has_role()` security-definer function — never on profiles.
- Account page: upcoming/past bookings, orders, tickets, downloads; edit details; delete account (actually deletes).
- Guest checkout links to an account later by matching verified email.
- Memberships/credits: `credit_ledger` (user_id, delta, reason, ref) — balance is the sum; spend inside the booking transaction. Subscriptions via Stripe Billing, status stored from webhooks.
- Owner CRM: customer list with search, visit history, private notes (owner-only RLS).
