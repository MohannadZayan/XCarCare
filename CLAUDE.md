# X Car Care & Detailing — Website Demo

Single-file Design Component: `XCarCare.dc.html`. Opens directly in a browser; no backend, database, or real booking system — this is a sales demo for the business owner.

## Project structure
- `XCarCare.dc.html` — the entire site (nav, hero, services, why-choose, gallery, before/after, reviews, about, location, final CTA, footer).
- `image-slot.js` — drag-and-drop image placeholder component used throughout for photos.
- `CLAUDE.md` — this file.

## Where business info lives (single source of truth)
Open `XCarCare.dc.html`, find `class Component extends DCLogic`, and edit the `data = { ... }` object near the top. It holds:
- `phoneDisplay` / `phoneIntl` — displayed phone and dial-able international format
- `whatsappNumber` — digits only, used to build all `wa.me` links (nav, hero, final CTA, footer)
- `location` — text shown in the Location section
- `mapsUrl` — the Google Maps link behind "Get Directions" (currently a maps *search* URL — replace with the real Google Maps place link once available)
- `services` — array of `{ title, desc }`, renders the Services grid
- `whyChoose` — array of `{ title, desc }`, renders the Why Choose section
- `reviews` — array of `{ stars, quote, name }`, renders the Reviews section

Changing the phone number, WhatsApp number, or address means editing exactly one value in this object — nothing else in the file needs to change.

## Updating contact info
Edit `phoneDisplay`, `phoneIntl`, `whatsappNumber`, `location`, and `mapsUrl` in the `data` object. All WhatsApp buttons/links across the page derive from `whatsappNumber` automatically via `renderVals()`.

## Adding/editing services
Add, remove, or edit objects in `data.services`. The grid (`sc-for` over `services`) re-renders automatically — no other markup changes needed.

## Updating reviews
Edit `data.reviews`. Each card is currently marked with a "DEMO PLACEHOLDER" badge (controlled by the `showDemoBadges` tweak/prop) because these are not real customer reviews. Once real Google reviews are available, replace the `quote`/`name` values and turn `showDemoBadges` off (via the Tweaks panel or by setting its default to `false` in the props JSON).

## Replacing images
Every photo is an `<image-slot>` placeholder — click or drag an image onto it in the editor to fill it; it persists across reloads. Current slots: `hero-bg`, `gal-1..5` (gallery), `ba-1-before/after`, `ba-2-before/after` (before/after), `about-photo`, `map-embed`. Each slot's `placeholder` text describes the shot needed (e.g. "Exterior finish, close-up").

## Design rules
- Dark, premium automotive palette: near-black backgrounds (`oklch` neutrals), warm gold accent (`accentColor` tweak, default `oklch(0.72 0.13 75)`).
- Typography: Marcellus (serif, headings/wordmark) + Manrope (sans, body/UI). Don't introduce more than these two families.
- No prices, no fabricated years-of-experience/awards/certifications, no fake real reviews — keep all claims generic and believable per the client brief.
- Sharp corners (2px radius), generous whitespace, single accent color used sparingly — avoid template/SaaS visual tropes.

## Technical rules
- This is a Design Component: all styling is inline (`style="..."`); there is no external stylesheet. Media queries live in the one `<style>` block in `<helmet>` for things inline styles can't do (breakpoints, `@keyframes`).
- `bookUrl` / `whatsappUrl` are built in `renderVals()` from `data.whatsappNumber` + the `bookingMessage` prop — don't hardcode `wa.me` links elsewhere.
- Tweakable via the Tweaks panel: `accentColor`, `bookingMessage` (WhatsApp prefill text for "Book" CTAs), `showDemoBadges`.
- Do not add a backend, form submission, authentication, or real booking/calendar integration — this file is a front-end-only sales demo.
