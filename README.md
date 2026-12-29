# ETS airport transfer booking page

A one-page, ready-to-host booking page for **Exclusive Transfer Services (ETS)** — the
airportexit.guide Windhoek guide's newest listed operator. It does what their main site
does not: it turns the published 2026 rate card into an instant fixed-price quote and a
one-tap booking request.

Live preview (temporary, GitHub Pages): https://askean.github.io/ets-airport-transfers/

Files:

- `index.html` — the entire page (self-contained CSS + JS, no build step, only Google Fonts externally).
- `outreach-email.md` — draft pitch to ETS.
- `README.md` — this file.

## What the page does

- Interactive quote builder driven by the **published ETS 2026 rate card** (all 29 routes:
  airport & Windhoek, lodges & towns, long distance), with the correct per-person vs
  per-transfer basis and the guest tiers from their tables (`N$ 590 pp` solo on
  HKIA ↔ Windhoek down to `N$ 220 pp` for 11+; long-distance per transfer).
- Runs in the browser; no server, no database, no API keys.
- "Book on WhatsApp" opens `wa.me/264811229844` with a pre-filled message: route,
  direction, guest count, quoted price, and blank fields for date, flight number and name.
- "Email a request" does the same as a `mailto:bookings@etstransfers.com` with a subject.
- Full rate-card tables (3 tabs) and the 2026 booking policies, taken from
  https://etstransfers.com/rates (valid 1 Feb 2026 – 31 Jan 2027).

## How the booking attribution works (the bit that earns the commission later)

Three layers, all already in the page:

1. **Message reference (works for ETS with zero setup).** Every WhatsApp/email message the
   page generates opens with:
   `booking request from your Airport Transfers page (ref: ets-airport-landing / <source>)`
   ETS staff can count these in their WhatsApp/booking inbox, by hand or with a saved
   reply search. `<source>` is the `utm_source` of the visit (see 3).
   Change the ref by editing `ETS_CONFIG.ref` in `index.html`.
2. **Page analytics.** Set `ETS_CONFIG.ga4` to a GA4 measurement ID (`G-XXXXXXXXXX`) to
   load gtag. The page then fires:
   - `generate_quote` — route, guests, basis, price_nzd, utm_source (once per route+guests pair)
   - `book_click` — method (`whatsapp` | `email`), route, guests, price_nzd, utm_source
   - `call_click` — header phone link click
   These events are also kept in memory at `window.__etsEvents` for testing.
3. **UTM-tagged link from airportexit.guide.** When you link the page from the Windhoek
   guide, use e.g.
   `https://<landing-domain>/?utm_source=airportexit.guide&utm_medium=guide&utm_campaign=wdh_ets`
   The `utm_source` is copied into the message ref, so ETS sees which traffic produced the
   booking, and GA4 records it on the page side.

**Suggested commission trigger (keep it simple and in writing):** the page and the ref
are free. Once ETS can show **25 confirmed (paid) bookings** whose message carries
`ref: ets-airport-landing`, propose a flat referral fee per completed transfer or a small
percentage of the first transfer's rate — settled monthly against their booking list.
Until then neither side owes anything. Get the trigger number and the fee in a one-page
agreement before switching the link on if you want it enforceable.

## Deploying

Static — upload `index.html` to any host, or drop it on an ETS subdomain
(`book.etstransfers.com`) / path (`etstransfers.com/airport-transfers/`). Roughly 40 KB,
no dependencies except Google Fonts (the page still works without them).

When you deploy:

1. Put a real GA4 ID in `ETS_CONFIG.ga4` if you want page-side stats (or leave empty and
   count via the message ref only).
2. Serve over HTTPS.
3. Add the UTM-tagged link to `guides/windhoek.json` in the airportexit-guide repo (add it
   as an `<a>` inside the ETS option's `detail`, alongside the existing etstransfers.com
   link) once the page is live on its final URL.

## Keeping the rates true

The rate data lives in two places inside `index.html` and must be edited together:
the `ROUTES` array (drives the quote builder) and the three rate tables (the visible rate
card). Rates are the 2026 card, valid to **31 January 2027** — after that, refresh both
from the current ETS rate card (they also publish a 2027 card at
https://etstransfers.com/rates-2027).

Contacts used on the page, taken from etstransfers.com itself:

- WhatsApp / phone: +264 81 122 9844
- Email: bookings@etstransfers.com
- Address: 20 Palladium Street, Prosperita, Windhoek, Namibia, 9000
