# Pre-flight interview

Ask everything in ONE message, grouped by the 7 sections below. Only include questions the selected features need (marked with the module that needs them). Give a recommended default after each question in brackets, based on the client's industry, so the builder can reply "defaults" or answer only what differs. After the answers, write BUILD-BRIEF.md.

## 1. Brand aesthetic & tone (always)
- Which feel? Dark & minimal (BYND Studio) / bold & punchy (Ronin Bar) / warm & editorial (Shelly's Locs, Shelly's Kitchen) / creator & moody (ItsRiddla) / clean & bright modern.
- 3 words customers should use to describe the brand.
- 1–3 websites they like the look of (any industry) and what they like about each.
- Tone of voice: friendly & casual / premium & calm / playful / straight-talking. First person ("I") or business ("we")?
- Anything they hate (colours, styles, words)?

## 2. Typography (always)
- Heading style: geometric sans (Space Grotesk, Sora, Manrope) / elegant serif (Playfair Display, Cormorant, Fraunces) / bold display (Bebas Neue, Archivo Black) / technical mono (JetBrains Mono, Space Mono).
- Body: Inter, DM Sans or Source Sans 3 [default: Inter unless serif-led brand, then DM Sans].
- Any brand fonts they already use (check the licence allows web use)?

## 3. Logo, colours & assets (always)
- Logo: vector (SVG/PDF/AI) supplied / only a PNG or screenshot / none (use svg-logo-studio to make one).
- Brand colours as hex codes, or pick from the logo. One accent colour max for buttons.
- Light or dark site? [default from section 1].
- Favicon: from logo mark [default].

## 4. Imagery & media (always)
- Source: Kash shoot (quoted photo/video add-on) / client supplies / curated stock until real photos arrive.
- Hero: photo, video loop, or typographic only?
- Gallery size and categories (M01 gallery).
- Any video (YouTube/Vimeo links, or files to host)?

## 5. Accounts & access (only for features that need them)
For each, ask: connected already, client will connect, or build in test mode for now?
- Stripe (M03, M06, M09, M08 paid) — client's own account; test mode until handover.
- Domain registrar + Cloudflare (M01 domain) — who owns the domain?
- Email sending domain (M05) — e.g. notify.theirdomain.com.
- Calendar (M02 calendar sync) — Apple (app-specific password) or Google.
- Mailing tool (M05 mailing) — Brevo or Kit.
- Printful (M08 print-on-demand), Google Analytics (M01 analytics), Google Business Profile (M10 reviews).
- Who on their team needs admin access? (M10)

## 6. Business rules & numbers (only for selected modules)
- **Bookings (M02):** every service with duration and price; working hours per day; days off/holidays; buffer between appointments [default 15 min]; how far ahead people can book [default 8 weeks]; minimum notice [default 24h]; staff or rooms to choose from; custom questions on booking.
- **Deposits & payments (M03):** deposit fixed or % [default £15 fixed]; refundable? cancellation window [default 48h]; pay in full or deposit only; Apple/Google Pay [default yes]; promo codes?
- **Events & tickets (M06):** event dates, capacity, ticket tiers (early bird / general / VIP), cut-off time, need the staff QR door scanner, refunds policy.
- **Delivery / call-outs (M04):** base postcode; radius bands and fee per band [default 0–3 mi free, 3–6 mi £3, 6–10 mi £5, beyond = no]; order cut-off times; minimum order.
- **Shop (M09):** products, variants (size/colour), stock counts, postage prices, free-delivery threshold, returns policy. Gift card amounts and expiry [default £25/£50/£100, 12 months].
- **Digital / vault (M08):** free with email, pass code, or paid unlock? Release date/countdown?
- **Memberships / credits (M07):** what members get, monthly price, what credits buy.

## 7. Contact & local presence (always)
- Registered business name (footer, Stripe, privacy policy) and company number if any.
- Address (or service area if mobile), parking/access notes, opening hours.
- Phone and WhatsApp number for one-tap contact.
- Enquiry inbox email.
- Social handles (Instagram, TikTok, Facebook, X, YouTube, Spotify…).
- What would customers type into Google to find them? (SEO keywords + area)
- Legal: privacy policy needed (yes whenever forms or payments exist), cookie banner only if non-essential cookies.

## BUILD-BRIEF.md template
```
# Build brief — {business}
Package: {tier} (£{price}) · Built by DWB · Date
## Brand: feel, 3 words, references, tone, avoid
## Type: heading, body
## Colours: bg, surface, text, muted, accent (hex) · light/dark
## Logo & assets: source, files, favicon
## Imagery: source, hero, gallery
## Accounts: service → connected / client to connect / test mode
## Business rules: (per module)
## Contact & presence: name, address, hours, phone, WhatsApp, email, socials, keywords
## Defaults used (client to confirm): ...
```
