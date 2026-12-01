# M05 — Notifications & comms
From: Ronin Bar (Brevo), Shelly's Locs (WhatsApp templates), ItsRiddla (Kit), BYND Studio (web push).

## Build
- Transactional email via Lovable's built-in app emails on the client's sending subdomain (e.g. notify.theirdomain.com): booking confirmation (+ .ics), receipt, reminder, cancellation, owner new-booking alert. Idempotency key per event.
- WhatsApp: no API needed — `https://wa.me/44XXXXXXXXXX?text=` links with prefilled, URL-encoded messages for one-tap confirm/contact.
- Web push (optional): VAPID keys as secrets, service worker, subscription table; owner gets lock-screen alerts.
- Mailing list: signup with consent checkbox → Brevo or Kit via their API (client's key as secret). Welcome automation and campaigns live in that tool. Segments as tags.
- Contact / custom enquiry forms: zod-validated server function, stored in a table, owner emailed. Honeypot field against spam.

## Gotchas
- Save first, email second: an email failure must never lose the enquiry or booking.
- Reminders: scheduled route, send once (store sent_at).
