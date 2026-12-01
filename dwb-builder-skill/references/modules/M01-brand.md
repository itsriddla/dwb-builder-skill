# M01 — Brand & presentation
From: Shelly's Locs, BYND Studio, ItsRiddla. Every site has this.

## Build
- Tokens first: colours as CSS variables, heading/body fonts loaded once, radius and spacing scale. No raw hex in components.
- Pages driven by data arrays (services, FAQ, gallery, portfolio) in one content file so the owner can edit later or M10 content admin can take over.
- Homepage: hero (one clear action), value line, proof strip (real case photos, real reviews only), services, about, location/hours, CTA, footer.
- Navigation: sticky header, mobile menu sheet, every link reachable by keyboard.
- Gallery: responsive grid + lightbox, lazy-loaded, fixed aspect ratios so the page doesn't jump. Swipe works on touch.
- EPK / portfolio (creators): bio, press photos, embeds, downloadable press kit.
- SEO: per-route title + description + og tags, sitemap.xml, robots.txt, LocalBusiness JSON-LD with address, hours, phone.
- Analytics: GA4 tag only if they supply an ID.
- Domain: connect in Lovable project settings; DNS on Cloudflare; the client owns the registrar account.
- Extra page: new route with its own head() and sitemap entry.

## Gotchas
- Fonts: max 2 families. Check licence for any brand font.
- Hero images: compress, set width/height, preload the hero only.
- Photo/video by Kash is a quoted add-on (85% to Kash): leave clearly labelled placeholders until delivered.
