# Lash L'Atelier — Wallink Systems build

> Read this first. It is the whole context a fresh session needs: who the
> client is, what's built, what's next, and every decision made so far and why.
> The Wallink studio standards live in the Wallink-Systems repo
> (`CLAUDE.md`, `docs/WALLINK_PRINCIPLES.md`, `docs/WALLINK_STACK.md`); this
> build follows them. Creative direction for this client: `docs/CREATIVE_DIRECTION.md`.

---

## The client

| | |
|---|---|
| **Business** | Lash L'Atelier *(lah-tell-yay)* — "A Parisian Inspired Aesthetics Studio" |
| **Trade** | Lash extensions, brows, facials, red light therapy (licensed estheticians) |
| **Owner** | Lisa (Owner & Founder) — surname not supplied |
| **Where** | 26 Campbell Street, Avella, PA 15312 (Washington County) — the city was first set as Hickory; corrected to Avella by Oziel, 11 Oct 2026 (15312 is Avella's ZIP) |
| **Phone** | (412) 313-7987 — changed from (724) 467-3479 (Oziel, Dec 2026); `siteConfig.phone` feeds every Call button, the footer, JSON-LD, emails and llms.txt |
| **Domain** | **lashlatelier.com — connected 28 Sept 2026.** Client's own GoDaddy account (renews 12 Feb 2027). **DNS is on Cloudflare** (nameservers `malcolm`/`melody.ns.cloudflare.com`, zone in Oziel's Cloudflare account for now — add Lisa or move it to her account): `A @ 216.150.1.1` and `CNAME www 0fe2a1fbbb6986c5.vercel-dns-016.com` are **Proxied** (orange); everything else is **DNS only**. SSL Full (strict), Always Use HTTPS. The other records are the client's **Microsoft 365 email** — keep them grey, never proxy or delete MX/TXT/SRV/autodiscover etc. ⚠️ SPF is `v=spf1 include:secureserver.net -all` (GoDaddy only) — likely should be `include:spf.protection.outlook.com`; confirm with the client first. |
| **Status** | **Paid client.** Phase 1 (public site) live on lashlatelier.com (from `main`); phase 2 (booking + admin) built and switched **OFF** — client doesn't want it live yet |

**What this business actually needs from a website:** to turn a phone visitor
into a phone call. Almost everyone arrives on a phone (social, Google Maps, a
friend's text); they need to understand the lash styles, see honest prices,
trust the studio (no card on file, no dues, licensed), and tap to call — in
that order. Everything on the site is arranged around that.

---

## Roadmap

1. **Phase 1 — public site foundation** ✅ *(this build)*
   Home, full menu with prices, visit page, legal pages, SEO/AEO, brand system.
2. **Phase 2 — online booking + admin dashboard** ✅ *built, switched OFF.*
   The client doesn't want online booking live yet (Oziel, Sept 2026), so it
   ships dark behind a switch on the admin dashboard. See **Online booking**
   below. Service `id`s in `src/data/services.ts` are the appointment-type
   keys — don't rename them once booking is live.
   ⚠️ The house rule is **no card on file / no pre-charging**. Booking honours
   that — it takes no payment and no card. Don't add deposits unless the owner
   explicitly changes the rule.
3. **Phase 3 — online product ordering.** Square/Stripe hosted checkout only.
   `features.onlineShop`.

Each phase: re-run `python3 scripts/build-legal.py <wallink>/legal` with the
matching `KEEP_*` flags + processor list, and bump the effective date. The
privacy policy must describe what the site actually collects.

---

## Stack

Next.js 16 (App Router, Turbopack) · TypeScript strict · Tailwind v4 (`@theme`
in `globals.css`) · Motion · Lenis · lucide-react · clsx + tailwind-merge.
Supabase / Resend / Upstash / Turnstile arrive with phase 2 (see `.env.example`).

**Live vs preview (split 11 Oct 2026, before the 12 Oct launch).**
- `main` = **the live site** (lashlatelier.com). Created at the launch-ready
  commit. **Never push or merge to `main` without the owner saying so** —
  that is a production deploy.
- `claude/eyelash-services-website-xrvpzw` = **the preview**. Work lands here
  first; Vercel builds a preview URL behind Vercel sign-in (SSO protection is
  "all except custom domains", so previews are private, the domain public).
- **Releasing** = once the owner approves a preview, fast-forward `main` to it
  (`git push origin <commit>:main`) and confirm the production deploy.
- ⚠️ Preview deployments don't have the production-only env vars
  (`SUPABASE_SERVICE_ROLE_KEY`, Turnstile keys, `NEXT_PUBLIC_SITE_URL`), so on
  a preview URL booking reads OFF and /admin sign-in can't reach the
  database — test those on the live site (preview mode) instead.
- ✅ **Switched 11 Oct 2026:** Oziel set Vercel's production branch to `main`
  (verified: `main` @ 61bf1e1 deployed with target *production*; a push to
  this branch afterwards built as *preview*). Still optional: GitHub →
  Settings → Default branch = `main` (a session can't change repo settings).

```bash
npm run dev          # local
npm run typecheck    # tsc --noEmit
npm run lint
npm run build
npm run prelaunch    # Wallink pre-launch checks (scripts/prelaunch.mjs)
```

---

## Where things live

```
src/config/
  site.config.ts      business facts (address, phone, hours=null, socials)
  features.config.ts  build-time flags for unbuilt roadmap (onlineShop)
  brand.config.ts     motion tokens (ease, durations, Lenis pace)
src/data/             ALL copy and prices (Build Standard §3)
  services.ts         MENU + RED_LIGHT — the single source for every price
  lash-styles.ts      the 4 looks; points at service ids, never retypes prices
  promises.ts         HOUSE_RULES + PROMISES + LOYALTY
  offers.ts           $25 welcome offer
  team.ts             "Meet the Team" — one panel per person, owner first
  menu-photos.ts      photos under /services sections (lash comparison, brow lamination)
  install.ts          "Add to Home Screen" copy + iPhone/Android steps
  faqs.ts, atelier.ts (+ STUDIO_GALLERY), navigation.ts
src/lib/
  booking.ts          getBookingAction(enabled) — where every Book button goes
  booking-settings.ts the switch + booking settings (site_settings table)
  booking-access.ts   public / owner-preview / closed
  booking-readiness.ts the dashboard's "ready to go" checklist
  availability.ts     hours − days off − live bookings → open days & slots
  slots.ts            pure slot maths (unit-tested)
  studio-time.ts      America/New_York, DST-safe, no date library
  appointments.ts     the only module that writes/lists appointments
  clients.ts          the only module for client cards + visit notes; links bookings to cards
  booking-email.ts    every booking email (escapeHtml on all client input)
  admin-auth.ts, session.ts   iron-session admin sign-in; requireAdmin()
  turnstile.ts, verify-turnstile.ts   Wallink's Turnstile pair (fails CLOSED)
  format.ts           formatCurrency / formatPrice / telHref / directionsHref
  device.ts           platform / in-app-browser / standalone detection (install button only)
  schema.ts           JSON-LD (BeautySalon, FAQPage, Breadcrumb) from data
  legal.ts            tiny markdown parser for content/legal/*.md
  escape-html.ts, rate-limit.ts   ← Wallink starter (§1 §2)
  supabase-admin.ts   LAZY client (null when unconfigured) + a type per table (§4)
src/app/(site)/        public pages (route group — URLs unchanged); /book lives here
src/app/admin/         /admin (Bookings + the switch), /admin/clients (list · new = walk-in · [id] card ·
                       export CSV · [id]/export JSON), /admin/schedule, /admin/login, actions.ts
src/app/api/booking/   POST (create request), slots/ (GET open times)
src/components/
  booking/ BookingFlow, BookingProvider, BookingIcon
  admin/   AdminShell, BookingToggle, AppointmentList/Actions, Hours/TimeOff/Preferences forms;
           clients/ (ClientFields, NewClientForm, EditClientForm, AddNoteForm, VisitNoteFields, …)
  brand/   Wordmark, Flourish, OrnateFrame, Awning, Sparkle (canvas)
  home/    Hero, HouseRules, Atelier + StudioGallery, Team + TeamTabs, LashStyles + LashDiagram, MenuPreview,
           RedLight, Welcome, Visit
  layout/  SiteChrome, Header, MenuDrawer, Footer (+ AddToHomeScreen), MobileActionBar, PageHeader
  motion/  LenisProvider, Reveal
src/app/manifest.ts   web app manifest (name, colours, icons) — what makes Android's install prompt possible
src/app/admin/manifest.webmanifest/route.ts   the dashboard's OWN manifest (start_url /admin) — linked from admin/layout.tsx
scripts/og-image/     og.html (the link-preview card: wordmark + shopfront painting, fonts bundled) + render.mjs →
                      src/app/opengraph-image.jpg + twitter-image.jpg. Edit the HTML (e.g. the address line), re-run
scripts/app-icon/     icon.html (the icon artwork, brand fonts bundled) + render.mjs → src/app/icon.png,
                      src/app/apple-icon.png, public/icons/*.png (incl. admin-*.png). Edit the HTML, re-run, never hand-edit PNGs
content/legal/        generated — edit scripts/build-legal.py, not these
public/brand/         hero-eiffel-{tall,wide}.webp, atelier-shopfront.webp, roses.webp (generated, Higgsfield);
                      seal.webp (client's own seal, 4K-upscaled);
                      lisa.webp, hanna.webp, arianna.webp (team's own portraits, supplied Sept 2026);
                      studio-{treatment-room,lash-bar,lounge}.webp, lashes-{classic,hybrid,volume,mega}.webp,
                      brow-lamination.webp (supplied by the owner, Oct 2026 — see decisions)
supabase/migrations/  0001_baseline.sql (Wallink starter), 0002_booking.sql, 0003_multi_service.sql,
                      0004_clients.sql — apply in order
```

---

## Online booking (phase 2) — built, switched OFF

**How it works.** A client picks their services → a day → a time → their details
at `/book`, and submits a **request** (Oziel's call: *the studio approves*,
not instant booking). The owner confirms or declines it on `/admin`; the
client is emailed at each step. No card, no payment — ever (house rule).

**The switch** is the `online_booking_enabled` row in `site_settings`, flipped
from the **Bookings** dashboard. OFF (today): every Book button on the site
calls the studio, `/book` says "we take bookings by phone" and is `noindex`,
and the booking APIs refuse the public. ON: every Book button opens `/book`,
`/book` joins the sitemap and llms.txt. Flipping it calls
`revalidatePath("/", "layout")` so the static pages regenerate on their next
request — public pages stay static and fast.
- **Owner preview:** while it's OFF, the signed-in owner still sees the full
  flow at `/book` (with a "Preview" banner). Test requests are tagged
  `source = 'preview'` and show a **TEST** badge on the dashboard.
- **The switch won't turn on** (UI and server both) until the blocking
  checklist items pass: database connected, at least one open day in studio
  hours, Turnstile keys set. Email + Upstash are warnings, not blockers.
- **Fails safe:** no database / DB error / missing env → booking reads as OFF
  and the public site keeps working. `getSupabaseAdmin()` returns `null`
  rather than throwing (a change from the Wallink starter, on purpose).

**Several services in one visit (Oziel, Sept 2026).** A client can pick
ONE service from each menu section — e.g. a lash set + a brow service + a
facial. Times are found for the combined length; the appointment stores the
list (`service_ids`, migration 0003), a combined `service_name`, and the
total length and price. **Full sets and fills are one choice** (both are
`bookingGroup: "lashes"` in `src/data/services.ts`) — they're the same lashes,
nobody has both at one appointment. To allow both, delete that field from
one category. The rule lives in `resolveSelection()`, used by the page AND
the API, so they can't disagree. Tapping a chosen service removes it.

**New-client offer = a statement, not a checkbox (Oziel, Sept 2026).** The
booking form says *"First visit? Let us know when you come in and we'll take
$25 off!"* (`WELCOME_OFFER.bookingNote`). The offer is redeemed in person;
`is_new_client` stays in the table but is no longer collected.

**Correctness that matters:**
- Times are studio time (America/New_York), DST-safe, whatever the server's
  zone (`lib/studio-time.ts`; tested across both 2026 DST switches).
- A service must END by closing time; lead time and booking window apply.
- Double-booking is impossible: the app re-checks the slot on submit, and the
  database has an exclusion constraint (`appointments_no_overlap`) over live
  bookings — even two simultaneous submits can't both land.
- Studio hours are seeded **closed**. We never guess hours; the owner sets them.

**⚠️ Service lengths are ESTIMATES** (`duration` in `src/data/services.ts`):
classic set 2h, hybrid/volume 2.5h, mega 3h, fills 1–1.5h, brows 30–60m,
facials 45m–1h45. They drive the calendar, so **confirm them with the owner
before switching on.** Add-ons (eye/lip masks) are extras on an appointment,
not bookable alone. Red light therapy stays "call to plan" (priced per plan).

**Tested end-to-end (Sept 2026)** against the real migrations on local
Postgres 16 + PostgREST (Supabase's API layer): 32/32 checks — switch off →
tel links, sign-in, schedule, owner preview, a booking request, slot removal,
409 on overlap, confirm, switch on → every CTA → `/book`, switch off again.

**Supabase project: `Lash L'Atelier`** — ref `sgrwraogzdxhftkyaqhm`,
`https://sgrwraogzdxhftkyaqhm.supabase.co`, us-east-2, org *Ozielxsf's Org*.
Oziel chose a **dedicated project** (Wallink rule for paying clients; ~$10/mo
on the Pro org) and created it by hand after the MCP `create_project` call
timed out three times. Both migrations applied 25 Sept 2026 (RLS on all six
tables, switch seeded OFF, all days closed). Supabase's security advisor
reports only "RLS enabled, no policy" — intentional: nothing is reachable
from the browser; the server uses the service-role key.

### Go-live steps (in order)
1. ✅ Supabase project created; `0001_baseline`, `0002_booking`, `0003_multi_service` applied.
2. ✅ (partly, 25 Sept 2026) Vercel env set: `NEXT_PUBLIC_SUPABASE_URL`,
   `SUPABASE_SERVICE_ROLE_KEY` (Production), `SESSION_SECRET`, `ADMIN_PASSWORD`
   (Oziel changed it himself). Verified live: sign-in form up, wrong
   passwords rejected, Supabase logs show the site's settings reads → 200.
   Still to add before go-live: Turnstile pair, Upstash, Resend + sender.
   (The Vercel MCP needed Oziel to reconnect the connector before it could
   write env vars — it 403'd until then. Supabase secret keys can never be
   read by a tool; the owner pastes that one into Vercel.)
2b. ✅ (30 Sept 2026) Turnstile widget "Lash L'Atelier booking" (hostnames
   lashlatelier.com + www, Managed) in Oziel's Cloudflare account;
   `NEXT_PUBLIC_TURNSTILE_SITE_KEY` (Config) + `TURNSTILE_SECRET_KEY` (Secret)
   set for Production. Upstash Redis (Pay As You Go, Washington D.C.) connected
   with prefix `KV` → `KV_REST_API_URL` / `KV_REST_API_TOKEN` (Prod + Preview).
2c. ✅ (11 Oct 2026) Resend: domain `lashlatelier.com` added (us-east-1, no
   tracking); a **send-only key restricted to that domain** created and stored
   straight into Vercel as `RESEND_API_KEY` (Sensitive, Production) — it was
   never shown to anyone; if lost, make a new one in Resend. (First copy was
   saved one character short → "API key is invalid" on the first test booking,
   11 Oct 2026; corrected + production redeployed. Env changes need a redeploy.) `BOOKING_FROM_EMAIL`
   = `bookings@lashlatelier.com` (Production). Client emails reply-to the Gmail.
   ✅ **Domain verified 11 Oct 2026** — 4 DNS records added in Cloudflare (all DNS only / grey):
   TXT `resend._domainkey` (DKIM), MX `send` → `feedback-smtp.us-east-1.amazonses.com`
   (priority 10), TXT `send` → `v=spf1 include:amazonses.com ~all`, CNAME
   `rsend` → `send.forge.rmta.net`. None clash with
   M365 (root MX/SPF untouched); existing DMARC (p=quarantine, relaxed) passes
   via the DKIM alignment.
3. Sign in at `/admin` → Schedule: hours are entered (every day 10:00–18:00,
   30 Sept 2026 — **placeholder; replace with Lisa's real hours**), days off.
   Alert email set to `luvlashlatelier@gmail.com` (11 Oct 2026).
4. Confirm service lengths with the owner; update `duration` values.
5. Preview `/book` as admin; make a test request; confirm it; check emails.
6. When the client says go: flip the switch on the Bookings dashboard.

---

## Client records — built Oct 2026

**What it is (Oziel, 12 Oct 2026: "build it in" + "a section they can add a
customer in manually if the customer is just a walk in").** Admin → **Clients**.
A card per client: name, phone, email, birthday, **allergies & sensitivities**
(shown in a red box at the top of the card and as an "Allergy note" tag in the
list), preferences, general notes, plus dated **visit notes** (date, service,
note, written by). Bookings link to their card automatically; walk-ins are
added at `/admin/clients/new` (card + optional first visit note, one save).

**Rules that matter:**
- **One card per phone.** `clients.phone_digits` is a generated column (last 10
  digits) with a unique index — "(724) 555-0101" and "+1 724 555 0101" are the
  same person. Adding a duplicate is refused with a link to the existing card.
- **Bookings → cards** in `createAppointment()` → `linkAppointmentToClient()`:
  match on phone, then email; first booking creates the card (source
  `booking`). Fills a missing email/phone, never overwrites typed details.
  Owner preview (TEST) bookings are never linked. Never fails a booking.
- **"Written by"** is picked from the team list (data/team.ts) and remembered
  per device — a stand-in until staff have their own sign-ins.
- **Privacy tools on every card:** "Download their record" (JSON: card, notes,
  bookings — for an access request) and "Delete this client" (typed DELETE;
  removes card, notes and past bookings; refused while they hold an upcoming
  appointment). All-clients CSV backup on the list page (formula-safe cells).
- Client forms submit via `useKeepFormSubmit` — React 19 resets a
  `<form action>` after every submit, which wiped a rejected walk-in.
- The privacy policy says the studio keeps client records (2(b) + retention),
  inserted by `client_records()` in build-legal.py — keep `KEEP_CLIENT_RECORDS`.
- Dates shown are studio time (`studioYmd`), never a UTC `slice(0, 10)`.
- Tested end-to-end on local Postgres + PostgREST (27/27): sign-in wall, CSV
  401, walk-in + first note, author memory, duplicate guard, search by
  name/phone, bookings joining/creating cards, TEST removal, exports, delete
  rules. axe: 0 violations on all admin pages, phone + desktop.

**Next (recommended, not built):** per-person staff sign-ins with a second
step (code by email/app) and a who-changed-what log. Today all staff share
the one admin password — the same wall that already guards bookings.

## Build Standards — required, not optional

1. **Escape user input before it enters HTML** — `escapeHtml()` in `src/lib/escape-html.ts`.
2. **Durable rate limiting** on every public route — `isRateLimited()`; Upstash must be connected.
3. **Content lives in `src/data/`**, typed, never inline in JSX.
4. **Every Supabase table gets a TypeScript type** the day it's created (`src/lib/supabase-admin.ts`).
5. **Shared logic lives in `src/lib/`.** Second use → extract.
6. **Security and legal are non-negotiable.** HTTPS, Cloudflare, RLS, Turnstile, secrets in env only, WCAG 2.1 AA, privacy/terms/accessibility pages.
7. **Background video must survive in-app browsers.** (No video on this site today. If one is added, copy `background-video.ts` from the Wallink starter first.)
8. **No loading screen may hold the page past the LCP budget.** (There is no loader — the hero's own entrance is the intro, and the street image is the LCP element, served with `priority`.)

---

## Client-specific decisions (and why)

Log every call here with its reason — without the reason, someone eventually "fixes" it back.

- **The wordmark is live type, not an image.** Great Vibes ("Lash") + Cinzel
  ("L'ATELIER") match the client's seal closely and stay razor-sharp at any
  size. The client's round seal (`public/brand/seal.webp`) is used as a seal —
  in the footer — not as a logo scaled up and down.
- **No stock imagery.** Everything is the client's own art (the seal) or
  painted for this site in their palette and motifs (hero, shopfront, roses).
- **Hero = generated Eiffel Tower painting, full-bleed (Oziel's call, Sept 2026).**
  The first hero (night sky with the flyer's street rising from the bottom
  third) was rejected — *"I don't like the hero background or scarcity of the
  hero itself… make it more Eiffel Tower."* Replaced with two text-free
  paintings generated on Higgsfield (`gpt_image_2_5`, 2k) in the client's
  palette: `hero-eiffel-tall.webp` (portrait: tower centred down the street)
  and `hero-eiffel-wide.webp` (landscape: tower right, open sky left),
  art-directed with `<picture>` on `min-aspect-ratio: 1/1`. On portrait
  screens the name sits in the sky and the actions on the lit street; a
  radial "pool of night" behind the name lets the spire tip fade instead of
  striking through the lettering — don't remove it.
- **Scroll performance rules (Sept 2026, after Oziel felt a "glitch lag"
  scrolling out of the hero).** Measured on a 4×-throttled phone, then fixed:
  the hero painting is static (no scale animation); nothing fixed or over
  the painting uses `backdrop-filter` (header, bottom bar, menu chips and
  hero buttons are solid, near-opaque); the sparkle canvas stamps
  pre-rendered sprites instead of building gradients per frame; the paper
  grain is a raster tile (lossless WebP), not an SVG `feTurbulence` filter; Lenis is off on
  touch devices (it doesn't smooth touch, so it was pure overhead) and uses
  its default `lerp` on desktop — a 1.15s duration ease felt like lag.
  Keep these; each one was a measured cost.
- **Launch speed rules (Oct 2026, Lighthouse with real mobile throttling).**
  (1) **Never ship the page's main text hidden.** The hero "Lash" is painted
  from the first frame; the intro is a gilded stroke (`.ink-glint`) writing
  OVER it, not a clip-path wipe revealing it — clip-path animations run on the
  main thread, so the word stayed invisible until hydration (LCP 6.1s).
  (2) **`Reveal` ships visible.** Only elements that start below the fold are
  hidden — in a layout effect, before first paint — and fade in on scroll;
  on-screen content is just shown (/services and /visit LCP 5.4s → ~2s).
  (3) **The sparkle canvas waits** for `load` + browser idle before it
  twinkles (it competed with hydration). Results: home LCP 2.4s, /services
  1.9s, /visit 2.2s, /privacy 2.0s; Accessibility/Best Practices/SEO 100.
  (4) **The hero `<img>` must keep its `srcSet`** (Hero.tsx destructures it
  out of `getImageProps` for the `<picture>`): it once went missing, so every
  phone downloaded the 3840px desktop painting — 337 KB where 93 KB does.
  Live PSI before that fix (10 Oct): mobile 78, LCP 5.2s, TBT 30ms, CLS 0.
  (5) **Only the hero's fonts are preloaded** (Great Vibes + Cinzel);
  Cormorant and Jost have `preload: false` — they load from the stylesheet
  straight after, behind next/font's metric-matched fallbacks (CLS stayed 0).
  The grain tile is lossless WebP. Local PSI-style runs after (4)+(5): 84–87,
  page weight 905 → 659 KB, Speed Index 4.0 → 2.2s. The lab LCP (~4s) is
  Lighthouse's *estimate*; in the recorded load the hero text paints at
  ~0.26s. The remaining lab cost is the JS bundle (React + Motion).
- **The link preview (OG/Twitter card) shows the shopfront** (Oziel's call,
  Sept 2026): wordmark on the left, the painted storefront with its hanging
  sign on the right. It's what people see when the link is texted or posted.
  Its source is `scripts/og-image/og.html` (rebuilt 11 Oct 2026 when the city
  changed to Avella — the old card had "Hickory" baked into the pixels).
- **Every raster image replaced at high resolution (Sept 2026).** Oziel: the
  flyer crops looked "pixelated and blurry". The Visit arch is now
  `atelier-shopfront.webp` (1792×2240, generated — striped awning, lit
  arched windows, roses, and a hanging sign that reads exactly "Lash /
  L'ATELIER"; checked at full size before use). The menu-board roses are
  `roses.webp`, generated on a true transparent background so there's no
  glitter patch around them. The footer seal is the **client's real seal**,
  upscaled 4K (ByteDance upscaler on Higgsfield) and re-cut to a circle —
  upscaled, not redrawn, because it's their logo. `paris-street.webp` (the
  flyer crop) is retired. If the client supplies original art files later,
  the seal is the one to swap first.
- **Photo placements (Oziel, Oct 2026: "be strategic with each photo").**
  Studio photos → a "Step inside" gallery in the Atelier section (N° 01),
  straight after the copy that promises "roses, lamplight and a little
  sparkle" — the treatment room with the Eiffel Tower mural leads; a swipe
  row on phones like the promise cards. The four-look lash comparison was
  cut into four label-free strips (the site's own type labels them): each
  "Choose your look" tab shows its strip ("On the eye") above the lash map,
  all four stacked and cross-faded so a tab switch never waits on a
  download; the menu page stacks all four under the Lash Extensions prices.
  Brow lamination → under the Brows & Beauty prices (the priciest brow
  service, and the hardest to picture). Photos sit *under* prices on the
  menu: it's read for prices first. All re-encoded to WebP with metadata
  stripped (the iPhone originals carried EXIF). The brow photo also shows a
  lash lift — not on the menu, so the alt text and label say brows only.
- **"Meet the Team", not "Meet Lisa" (Oziel, Sept 2026).** `src/data/team.ts`
  is the list; adding a person is a data entry, no layout work.
- **One team member at a time, picked from name pills (Oziel, Sept 2026).**
  Started as three stacked profiles (~2,800px on a phone — "a lot of
  vertical scrolling"), then a swipe row; Oziel preferred just the pills
  with one person showing. `TeamTabs`: ARIA tabs like the lash styles; all
  panels are rendered and stacked in one grid cell, so the section is as
  tall as the longest bio (no page jump on switching) and every bio stays
  in the HTML for search. The owner (`featured`) is first. Section N° 02 (`#about`, nav "About"),
  so later sections were renumbered 03–07. Lisa's bio is her own words,
  refined for tone; "considerably lower than … Pittsburgh" is her claim —
  kept with "typically" so it isn't an absolute price guarantee. Her role
  says "Owner & Founder" only — don't add "licensed esthetician" unless
  confirmed. The owner also feeds JSON-LD `founder` and llms.txt.
- **"Add to Home Screen" in the footer (Oziel, Oct 2026).** `AddToHomeScreen`
  reads the device after hydration (renders nothing on the server, so no
  flash): **Android + Chrome** → the browser's real install prompt (Chrome
  fires `beforeinstallprompt` once at load, so an inline script in
  `app/layout.tsx` catches it before React is ready and parks it on
  `window.__lashInstall` — don't move it into a component); **Android without
  a prompt** (Samsung Internet, Firefox) → 3 short steps; **iPhone/iPad** →
  Apple's steps, step 1 always "Open this website in Safari" (auto-ticked in
  real Safari; a Copy-link button inside Instagram/Facebook/TikTok browsers,
  which can't add to the home screen). Hidden on desktop and once opened
  from the home screen. Step 2 covers both Safari layouts (Share in the
  toolbar, or behind ••• since iOS 26). The sheet is a native `<dialog>`.
  No browser can add an icon *silently* — Android always shows its own
  confirm; that's the "automatic" path. Home-screen label is "L'Atelier"
  (`INSTALL.homeScreenName`) because labels truncate past ~12 characters.
- **The app icon is a monogram, not the seal (Oct 2026).** Rose-gold script
  "L" (Great Vibes) with the brand sparkle, inside the seal's double ring and
  fleurons, "L'ATELIER" in Cinzel, on plum-to-noir. The seal itself is far
  too detailed at 60px. The favicon is a simplified variant (bigger L, one
  bold ring) because the full artwork turns to noise at 16–32px; the
  maskable Android variant is scaled into the safe zone. Tested on iPhone
  rounded-square, Android circle, and tab sizes.
- **The admin dashboard installs as its own app (Oziel, Oct 2026).** Adding
  /admin to the home screen used to open the public site, because the only
  manifest said `start_url: "/"`. The admin layout now links its own manifest
  (`id`/`scope`/`start_url` = `/admin`, label "Studio Admin") and its own
  apple-touch-icon — the monogram inverted onto blush paper, lettered ADMIN,
  so it can't be confused with the public icon. Both apps can sit on one
  phone. On iPhone the home-screen app keeps its own cookies, so the owner
  signs in once inside it; the session lasts 7 days (`lib/session.ts`).
- **Red light wording follows the brochure, not the menu board.** The menu
  board says "Acne Treatment", "Hair Loss Scalp Regeneration"; the brochure
  softened these to "support"/"reduction". A cosmetic studio making medical
  outcome claims online is an FTC health-claims risk, so the site uses the
  softer phrasing and always shows `RED_LIGHT_DISCLAIMER` beside it.
- **French names are decorative asides, never the only label.** "Les Cils",
  "La Carte" etc. are `aria-hidden` script flourishes; the English name is
  always the real heading, because that's what people search for and read.
  The lash-look nicknames (Le Naturel, Le Mélange, Le Volume, Le Grand Soir)
  are ours — the owner can rename them in `src/data/lash-styles.ts`.
- **Phone-first CTA.** Every "Book" button calls the studio today. A fixed
  bottom bar (Menu · Directions · Call to book) is always under the thumb on
  phones; it hides from `lg` up where the header carries the phone number.
  `ActionBarVisibility` also hides it **while a typing field has focus** and
  for 400ms after (iOS positions fixed bottom bars against a viewport that
  still thinks the keyboard is open, so the bar floated over /book's form
  fields — Oziel's screenshots, Oct 2026), and **on /book entirely** (the
  form has its own button; "Call to book" there only competes with it).
- **No hours shown — "By appointment".** Hours weren't on any print piece.
  `siteConfig.hours` is `null`; set it and the footer, visit section, JSON-LD
  and llms.txt all pick it up. Never publish guessed hours.
- **"Call to book", not "Call or text".** We don't know the number takes texts.
- **Welcome offer is redeemed in person** — "let us know when you come in"
  (Oziel, Sept 2026). Print says "present this brochure", same idea.
- **House rules appear exactly twice** (ribbon under the hero, footer) plus in
  the promise cards — a third list in the visit section was cut as repetition.
- **Promise cards are a swipe row on phones** (four stacked arches were
  ~1,100px of scrolling), a grid from `sm` up. One set of markup either way.
  The row carries `data-lenis-prevent-horizontal` — without it, Lenis kills
  touch scrolling on nested scrollers.
- **The menu board's duplicated "Brows and other services" block** on the
  client's printed menu (it repeats the fills) is a print error and was not
  carried over.
- **Legal pages are generated** from the Wallink templates by
  `scripts/build-legal.py`: accounts/orders/payments/marketing blocks removed,
  processors limited to what's actually in use (Vercel, Cloudflare, Wallink),
  contact lines use the public email (`EMAIL`, added 11 Oct 2026; before that
  they were routed to phone/post).
  Arbitration block kept (Wallink default for consumer sites). Governing law:
  Pennsylvania, Washington County.

---

## Content still needed from the owner

- [x] **Public email address** — `luvlashlatelier@gmail.com` (Oziel, 11 Oct 2026): `siteConfig.email` + `EMAIL` in build-legal.py; shown in footer + Visit section, JSON-LD `email`, llms.txt, legal contact lines, and the reply-to on client booking emails
- [ ] **Opening hours** (or confirm "by appointment only")
- [ ] **Instagram / Facebook / TikTok** URLs → `siteConfig.social` (feeds JSON-LD `sameAs`)
- [ ] **Legal business name** (LLC?) for the legal pages
- [ ] **High-resolution originals** of the flyer artwork / seal
- [x] **Real photos** of the studio (3, Oct 2026) — in the Atelier section's "Step inside" gallery
- [ ] Confirm the **lash comparison** and **brow lamination** photos are the studio's own work or licensed — they look like widely shared industry images; if not theirs, swap for their own work (same files, same crops)
- [ ] Who on the team should get their own admin sign-in (for client records) — see Client records → Next
- [ ] More of their **own lash/brow work** — a portfolio section is the next add once there's enough
- [ ] Confirm how the **$25 welcome offer** is redeemed online, and any conditions
- [x] Owner's name + photo + bio (Lisa)
- [x] Hanna (Esthetician) — photo + bio approved by her (Oct 2026); she may send updates
- [x] Arianna (Esthetician) — photo + bio approved by her (Oct 2026); she may send updates
- [ ] Lisa's role — is she also a licensed esthetician? (would go in `role`)
- [x] Domain: lashlatelier.com, client's GoDaddy account, connected 28 Sept 2026
- [ ] The client also has **Microsoft 365 mail on lashlatelier.com** but publishes the Gmail address — ask whether the M365 mailboxes are used at all (affects the SPF fix). Resend's *sender* must still be on lashlatelier.com (a Gmail address can't be a Resend sender); replies go to the Gmail
- [ ] **Real appointment lengths** for every service (booking uses estimates)
- [ ] **Opening hours** for online booking (entered in /admin/schedule)
- [x] New-booking alerts → `luvlashlatelier@gmail.com` (set 11 Oct 2026; change on /admin → Schedule)

---

## Launch checklist

- [x] `npx tsc --noEmit` clean
- [x] `npm run build` clean
- [x] `node scripts/prelaunch.mjs` — 11 passed, 0 failures (11 Oct 2026)
- [x] Vercel project `lash-l-atelier` (Wallink team); protection = "all except custom domains" (domain public, preview URLs behind Vercel sign-in)
- [x] Live smoke test (11 Oct 2026): every page 200, unknown URL 404, http/www → https://lashlatelier.com, HSTS/nosniff/DENY headers via Cloudflare, canonical + OG image (200, jpeg) + sitemap (6 URLs) + robots + llms.txt + both manifests, /book and /admin noindex, hero `srcSet` live
- [x] Domain connected (28 Sept 2026, GoDaddy DNS → Vercel; https + www redirect verified)
- [x] Cloudflare live (30 Sept 2026): DNS moved from GoDaddy, website records proxied, SSL Full (strict), Always Use HTTPS; verified `server: cloudflare` + 200s, www/http → https 30x, M365 records intact. Leaked-credentials detection on.
- [ ] Bot Fight Mode — deliberately OFF until booking has Turnstile + Upstash (it blocks AI answer engines)
      (⚠️ Bot Fight Mode blocks AI answer engines — only disable it once every
      public form has Turnstile + Upstash; see Wallink CLAUDE.md AEO notes)
- [x] `NEXT_PUBLIC_SITE_URL` = https://lashlatelier.com in production (28 Sept 2026)
- [x] WCAG 2.1 AA (11 Oct 2026): axe-core on 9 pages × phone/desktop → 0 violations (fixed: button labels now start with their visible words — WCAG 2.5.3; team panel element; admin sign-in h1). Keyboard: 69 tab stops on home, all with a visible focus ring; skip link first and working
- [x] Privacy + Terms + Accessibility live, effective date = launch date (October 12, 2026 — regenerated from the Wallink templates; only the date changed)
- [ ] Live URL opened inside Instagram, Facebook and TikTok on a real phone
- [ ] PageSpeed Insights on the live URL (mobile) — LCP < 2.5s. Local Lighthouse (real throttling) passes: home 2.4s, /services 1.9s, /visit 2.2s. Re-check on PSI after deploy (the PSI API was over quota from here)
- [ ] Google Business Profile updated with the site URL; submit sitemap in Search Console
- [ ] Client walkthrough done, remaining balance collected
- [ ] Monthly plan starts
