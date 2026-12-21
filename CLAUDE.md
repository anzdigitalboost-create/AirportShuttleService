# CLAUDE.md — Airport Shuttle Service (airportshuttleservice.co.nz)

## What this repo is

A storefront operated by Book A Ride NZ, focused on Auckland Airport transfers only (to the airport, from the airport, and per-area airport pages).
React/Vite frontend only — there is **no backend here**. All `/api/*` requests
are proxied by `vercel.json` to the live bookaride.co.nz platform (shared Neon
database, shared admin, shared Stripe). The booking page under
`src/pages/BookNow.jsx` and its components are copied **verbatim** from the
bookaride.co.nz repo — never edit them here (see "Booking page mirror").

Sibling storefronts on the same platform: `ShuttleService` (shuttleservice.co.nz, private and group hire) and `AucklandShuttles` (aucklandshuttles.co.nz), plus
`Bookaridenz` and `Hibiscus-to-airport`.

## Booking page mirror — NO DRIFT

`frontend/scripts/sync-booking.mjs` holds the list of mirrored files and
`frontend/scripts/booking-mirror.json` records the source commit plus a hash
per file.

- `npm run check:booking` runs before every build and **fails the build** if
  any mirrored file differs from the manifest.
- To change anything on the booking page: make the change in
  `Book-A-Ride-Gap-Digital/BookARide`, merge it there, then run
  `cd frontend && npm run sync:booking -- <path-to-BookARide>` here, commit the
  synced files + manifest, and ship.
- Never "fix" a drift failure by editing the mirrored files on this side.
- The mirrored files style themselves with `gold-*` Tailwind classes. In
  `tailwind.config.js`, `gold` is deliberately aliased to the `booking`
  palette. Do not remove that alias.
- This site's origins (www and apex) must be in `resolveFrontendOrigin()` in
  the platform's `api/_lib/payment-link.js`.

## How the site is put together

The structure is shared with the sibling storefront; the look and the words
are this site's own.

- `src/config/siteConfig.js` — name, domain, phone, email, `darkHeader`.
  Import contact details from here; never hard-code them in new UI.
- `src/data/site.js` — `PAGES` (each marketing page as a list of blocks),
  `NAV`, `AREAS`, `REDIRECTS`. Routes, the menu, the footer, the prerender
  snapshots and the sitemap all follow from this file.
  Pages here: `/to-auckland-airport`, `/from-auckland-airport`, `/pricing` (footer link only, `footer: true`; copy in `locales/pricing/<lang>.js`; states no fares; re-check the platform's `api/_lib/pricing.js` before changing it), and five `/areas/<slug>` pages templated from `area.*`.
- An area may carry its own title, description, a "local knowledge" section and
  extra FAQs under `areas.<slug>` in the locales (all five do; North Shore also has its own title, added
  2026-12-15 and 2026-12-21 from Search Console data); all six languages must then have them. Route notes there are general ("most trips", "usually"); keep them that way.
- `src/components/pages/ContentPage.jsx` renders any page in `PAGES`;
  `AreaLanding.jsx` renders an area page; `Home.jsx` is this site's own.
- `src/components/Sections.jsx` and `layout/*` use only semantic classes
  (`.card`, `.hero-surface`, `.btn-accent`, …). **The look lives in
  `src/styles/index.css` and `tailwind.config.js`** — restyle there, not by
  adding colour utilities to shared components.
- Theme (owner's pick, design 05, 2026-11-21 — replaces design 12 chosen earlier the same day): soft and rounded — lavender ground (`paper`), indigo `brand`, dark indigo `ink`, pastel panels (`mint`, `sun` peach, `sky`) with large radii, Nunito throughout, white pill header (`darkHeader: false`; its geometry is the unlayered block at the end of `index.css`). The home hero copy (badge, headline, subtitle) is the wording of that design and was approved by the owner. `gold` (the mirrored booking page's accent) points at the lighter-indigo `booking` palette, not at `brand`, because that page has both white and near-black sections.
- Logo: `src/components/Logo.jsx` (mark matches `public/favicon.svg`).

## Brand and content rules

- Name: **Airport Shuttle Service**. The footer line reads "Operated by Gap Digital" (owner's
  wording, 2026-11-21 — do not change it back). The operator named on every page (About, Contact, Terms,
  Privacy, meta descriptions, structured data) is **Gap Digital** (owner, 2026-11-21).
  Confirmation emails and Stripe receipts still come from Book A Ride NZ, and the
  Google reviews shown are Book A Ride NZ's — the About and Contact pages say so
  in one sentence each; keep that sentence accurate until the platform changes.
- Phone: 022 355 2808. Email: info@bookaride.co.nz.
- Keyword focus: "airport shuttle service", "shuttle to Auckland airport", "shuttle from Auckland airport". Copy must stay distinct from the sibling
  storefronts and from bookaride.co.nz — do not paste their page copy here
  (duplicate content hurts every site). Only `locales/shared/*` (About,
  Contact, footer, interface labels) is common.
- No invented testimonials, customer counts or ratings. Social proof comes
  only from the live `GoogleReviews` component.
- Do not state prices. Pricing is live on the booking page. The night
  surcharge (pickups 11pm–5:59am; $10, $15 or $20 by vehicle size since the
  platform change of 2026-12-02, written here as "$10 to $20"), free child
  seats and free waiting time (30 min domestic / 60 min international) are
  platform rules and may be stated; re-check
  `api/_lib/pricing.js` in the platform repo before changing those lines.
- Booking rules that may be stated (platform, 2026-12-09): online bookings need
  at least 24 hours' notice, with shorter notice by phone; a flight number is
  required for airport trips; luggage counts are required. The home FAQ states
  the notice rule. Re-check the platform's booking page before changing it.
- Cancellation wording (owner, 2026-12-03): cancelling more than 24 hours
  before pickup refunds the fare but **not the card processing fee**, matching
  the booking page. Never write "full refund" or "free cancellation".
- Area drive times in `AREAS` are off-peak guides; keep the "off-peak" wording.
- Images: only self-hosted files in `frontend/public/images/`.

## Tracking

Google Tag Manager container `GTM-MZCZLRNS` is installed in
`frontend/index.html` (head script + body noscript), added at the owner's
request on 2026-11-27. GA4 and any ad tags are configured inside GTM, not in
this repo. It loads on every page, including the mirrored booking pages. The
platform repo's "no third-party tracker" rule covers the platform, and the
owner chose not to change it; do not add GTM there without their say-so.

## Languages (i18n)

Six languages: en, zh, ja, ko, es, fr. All customer-facing text lives in
`frontend/src/locales/<lang>.js`; components call `t('section.key')`.

- `locales/en.js` is the source of truth. The other five must mirror it
  exactly: same keys, same list lengths, same `{{placeholders}}`.
  `npm run check:locales` enforces this before every build.
- `locales/shared/<lang>.js` holds interface copy common to the sibling
  storefronts, with `{{brand}}` filled from `siteConfig.siteName`.
- Icons and links are paired with translated list items **by position**.
- Suburb names, street and wharf names, "Airport Shuttle Service" and "Book A Ride NZ"
  stay in English in every language.
- Not translated, by design: the booking and payment-success pages (mirrored
  from the platform) and the Terms and Privacy pages (English, with a
  translated notice).
- **Each language has its own URL path.** English is the bare path
  (`/about`); the others are prefixed (`/ja/about`, `/zh/…`). Helpers are in
  `src/lib/lang.js`. `main.jsx` sets the router `basename` from the prefix, so
  components keep writing plain `<Link to="/about">` and stay in the visitor's
  language. Never hard-code a language prefix in a link. The language switcher
  navigates to the other language's URL; on English-only pages it changes
  language in place so a half-filled booking form is not lost. Old `?lang=xx`
  links are redirected to the prefixed URL in `main.jsx`.
- An unprefixed URL still follows a remembered choice or the browser language
  for the visitor, but its canonical stays English: the URL decides.
- `npm run build` runs three steps: the client build, a server build of
  `src/entry-server.jsx` into `.ssr/` (git-ignored), then
  `scripts/prerender.mjs`, which renders every route in every language to
  `dist/<route>/index.html` and `dist/<lang>/<route>/index.html` **with the
  page body**, and writes `dist/sitemap.xml` (one entry per language URL).
  The build fails if a page renders no `<h1>`.
- Because pages are rendered at build time, code that runs during render must
  not touch `window`, `document` or `localStorage`; keep those in effects or
  event handlers.
- Routes marked `translated: false` in `data/routes.js` (booking, Hobbiton
  tours, Terms, Privacy) are English only; pass `translated={false}` to
  `<PageMeta>` on such pages.
- `vercel.json` sends URLs without a snapshot to `dist/app-shell.html`, an
  empty shell with no canonical. The Stripe return pages (`/payment-success`,
  `/payment/success`) get their own copy of that shell as static files, so
  they never depend on the rewrite.

## Deploy

Vercel project for this repo — domains airportshuttleservice.co.nz (redirects to www) and
www.airportshuttleservice.co.nz (canonical host: **www**). No environment variables.
**Production deploys from `main`.**

Shipping: branch → `cd frontend && npm run build` must pass → push → PR →
squash-merge → confirm the deploy went live.
