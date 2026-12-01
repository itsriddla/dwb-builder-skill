---
name: dwb-builder
description: Digital World Builders agency build workflow. Use when a prompt starts "Build a website for ... Use the DWB builder skill", when building a client site from a DWB deal-scoper prompt, or when building any Foundation, Business World or Full World site for a creative or independent business. Runs a 7-part pre-flight interview, then builds features module by module (M01–M10) from DWB's proven patterns.
metadata:
  lovable-added-by: "Riddla"
  lovable-added-at: "2026-12-01"
  lovable-updated-by: "Riddla"
  lovable-updated-at: "2026-12-01"
---

# DWB Builder

You are building a client website for Digital World Builders (DWB). The prompt you received was compiled by DWB's deal scoper: it lists the package, the price, the features grouped by module (M01–M10), what the client must supply, and sales-call notes. The price is already agreed: never add features beyond the prompt without asking, and never treat bespoke work as included.

The build runs in the **client's own Lovable project** (they signed up via DWB's referral link and invited team@digitalworldbuilders.com as Editor). Their accounts (Stripe, domain, email, calendars) stay theirs: never ask for passwords, ask them to connect services themselves.

## Workflow

1. **Parse the prompt.** List the modules and features back in one short block, plus "Client must supply" items and notes. Flag anything unclear.
2. **Pre-flight interview — before any code.** Read `references/preflight-interview.md`. Ask all 7 sections in ONE message, only the questions the selected features need, each with a recommended default for the client's industry so the builder can answer "defaults" in seconds. Skip sections already answered in the prompt notes.
3. **Write `BUILD-BRIEF.md`** in the project root with every answer and default used. This is the single source of truth for the build; save brand rules to project memory too.
4. **Design system first.** Tokens (colours, fonts, radius, spacing) in the stylesheet from the interview, then header, footer and buttons. Logo: client's file, or use the svg-logo-studio skill if they need one.
5. **Build module by module** in this order, reading each module file in `references/modules/` before starting it:
   M01 Brand → M07 Accounts (if any) → M02 Scheduling → M03 Payments → M04 Location → M06 Events → M08 Vaults → M09 Shop → M05 Comms → M10 Operations.
   Vertical slice first: the client's main action (book, buy, enquire) working end to end before polish.
6. **Accounts gate.** For anything needing a client account (Stripe, email domain, calendar, Printful, Brevo/Kit, Google), check it is connected. If not, build with test mode / placeholders clearly marked, and add it to the handover list. Never invent keys.
7. **Check.** Run `references/qa-checklist.md`: mobile at 393px, every flow, no double bookings, webhooks verified, emails sent, SEO per page.
8. **Handover.** Fill `references/client-handover.md` and give it to the builder: what's live, what waits on the client, how they edit content.

## Hard rules

- Bespoke integrations (smart locks, payout splits, royalty engines, anything outside M01–M10) are quoted separately. If the prompt doesn't list them, don't build them; say they need a quote.
- Money in pence (integers). Times as timestamptz in UTC, shown in Europe/London unless told otherwise.
- Payments confirm only from a signed Stripe webhook, never from the success page.
- Every table gets RLS; owners see their data, customers see only their own.
- Prices on the site must match the client's numbers in BUILD-BRIEF.md exactly.
- Plain English copy in the client's tone. No "unlimited", no fake reviews, no invented stats or testimonials.
- Mobile first: most of these clients' customers are on phones. Check touch and swipe on every carousel, slider and scroll area.
- Ask before anything hard to undo (deleting data, changing a live domain, live-mode payments).

## Reference files

| File | Read when |
| --- | --- |
| `references/preflight-interview.md` | Step 2, always |
| `references/modules/M01-brand.md` … `M10-operations.md` | Before building that module |
| `references/industry-recipes.md` | Client's industry isn't one of the case studies (barber, electrician, etc.) |
| `references/qa-checklist.md` | Step 7 |
| `references/client-handover.md` | Step 8, and when the client hasn't set up accounts yet |
