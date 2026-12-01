# M04 — Location & distance pricing
From: Shelly's Kitchen (radius-banded delivery fees, pre-order drops).

## Build
- Postcode lookup via postcodes.io (free, no key) → lat/lng; haversine distance from base postcode.
- Bands config: `[{maxMiles:3, feePence:0},{maxMiles:6, feePence:300},{maxMiles:10, feePence:500}]`; beyond the last band = "outside our area" with a contact link.
- Recompute the fee on the server at checkout; never trust the client's number.
- Food/product drops: `drops` table (opens_at, closes_at UTC, portions_total); stock reservation held during checkout, released on expiry (same hold pattern as M02).
- Call-out trades (electricians, mobile hair): same bands become the call-out fee.

## Gotchas
- Cache postcode lookups; validate UK postcode format first.
- Show the fee before payment, with the band explained.
