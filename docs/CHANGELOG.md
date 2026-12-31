# Changelog — Sector 7 Gym Website

> Updated after every session. Read before each session.

---

## [2026-12-29] — Canonical domain + share image

### Fixed
- Vercel Production `NEXT_PUBLIC_SITE_URL` was `https://sector7gym.com`, so canonicals, JSON-LD, OG URLs and the
  sitemap pointed at the wrong domain. Now `https://www.sector7.in` (the apex redirects to www). Recreated as type
  Config, since Vercel no longer accepts `NEXT_PUBLIC_` variables as Secrets. Preview still has the old value.
- Added `public/images/og-image.jpg` (1200×630). Every page referenced it but the file never existed (404).

### Removed
- "Your first session is on us" from the homepage location section (free trials were discontinued).
- "Your first session is free" from the built-in sample article `/blog/compound-lifts-beginners` (2026-12-31).

### Verified
- Live: 8 pages have `https://www.sector7.in` canonicals with no `sector7gym.com` URLs; all 22 sitemap URLs use www.

---

## [2026-12-28] — Footer request loop + hidden hero headline

Homepage reported slow in Safari. Server responses were fast (~0.15–0.3 s); the problem was client-side.

### Fixed
- `Footer` (async server component) was imported by `SiteChrome` (`"use client"`), so it ran in the browser and
  React kept re-invoking it with its Sanity fetch: 20,301 `siteSettings` requests in ~12 s on one live desktop
  visit. The root layout now renders `<Footer />` on the server and passes it to `SiteChrome` as `footer`.
  Never import an async/server component from a `"use client"` file.
- Hero copy and image no longer start at `opacity: 0` (slide only), so they show before the JavaScript loads.
- Homepage "Visit SEC7OR" section showed placeholder address, phone and email. It now uses the same Sanity
  Site Settings as the footer; the phone row is hidden if no number is set.

### Changed
- Footer's Sanity fetch uses `revalidate: 3600`, like the root layout's rating fetch.
- `/api/revalidate`: `siteSettings` now revalidates every page (was only `/`), because the footer is now
  part of each page's cached HTML. Matches what `api-routes.md` already described.

### Verified
- `tsc --noEmit` and `next build` pass. eslint on the touched areas: 2 pre-existing errors (Hero apostrophe, Navbar effect).
- Old vs new local production builds, desktop homepage, Sanity mocked, median headline-visible time:
  WebKit 1065 → 143 ms (5 runs each); Chromium not visible within 3.5 s → 409 ms (3 runs each).
  Browser requests to Sanity: up to 38,694 → 0.
- Footer is in the HTML of /, /about, /contact, /trainers, /blog; absent from /studio.
- Not tested in Safari itself (remote automation is off) or on the live site.

---

## [2026-11-28] — Coach photo correction

### Fixed
- The photo supplied as `Nirosha.jpg` is actually Anjana. In Sanity, moved it from `trainer-nirosha` to
  `trainer-anjana` (alt text "Anjana, coach at SEC7OR Fitness"); Nirosha now has no photo.
- `scripts/import-coaches.mjs` maps `Anjana.jpg` to Anjana and no photo to Nirosha, so a rerun can't
  revert it. Local files renamed `Nirosha.jpg` → `Anjana.jpg` in `coaches-images/` and `coaches-images-optimized/`.

### Added
- Photos for Aswin, Jaseer and Saifu (camera originals 8.8–13.4 MB → 394–584 KB, max 1600×2400, mozjpeg q88),
  uploaded and attached with alt text via a targeted patch (not a full import rerun, so Studio edits are kept).
  Import script maps them too. Nirosha is now the only active coach without a photo.

### Removed
- "Shaheed Muhammed" trainer profile — a duplicate of Zayd. Deleted from Sanity together with its photo
  (nothing referenced either). `next.config.ts` redirects `/trainers/shaheed-muhammed` → `/trainers/zayd`
  (permanent) so indexed/sitemap links keep working. 16 active trainers now.

---

## [2026-11-23] — Site-wide image + reveal speed-up

Extends the /trainers fix to every page that shows photos.

### Changed
- `SanityImage` now used everywhere `next/image` was (except `Logo`): Hero, FacilitiesPreview,
  TransformationPreview, ImageGallery (facilities + lightbox), BeforeAfterSlider, /transformations,
  /blog, /blog/[slug], PortableTextBody. Sanity photos load straight from Sanity's CDN.
- `SanityImage` loader: non-Sanity `src` (local `/public` fallbacks) falls back to `/_next/image`.
- Reveal stagger is per grid column instead of per list index: /transformations (`i % 4`), /blog (`i % 2`),
  /about values (`i % 2`), GoogleReviews (`i % 3`), FacilitiesPreview (`i % 3`). /about timeline (a vertical
  list that reveals item by item on scroll) has no delay now.

### Verified
- `tsc --noEmit` and `npm run build` pass. eslint shows the same 12 pre-existing problems as before this change.
- Local production build against the live dataset: 60/60 image URLs on /, /facilities, /transformations,
  /trainers, /trainers/[slug], /blog, /about come straight from cdn.sanity.io (WebP/AVIF), 200 OK,
  avg 0.81 s / max 1.04 s cold. Local `/public` fallbacks also load (build without Sanity env).

### Sanity media (content, not code)
- Facility photos replaced with compressed copies (max 1600×2400, mozjpeg q88): Cardio Zone 5.7 MB → 636 KB,
  Crossfit Zone 4.7 MB → 516 KB, Strength Training PNG 582 KB → 91 KB JPEG (no transparency was used).
  Alt text unchanged.
- Deleted 13 unused image assets (21.3 MB, incl. an 18 MB `sumayya.jpg`), then the 3 replaced facility
  originals (cardio 5.7 MB, crossfit 4.7 MB, strength-training PNG 0.6 MB), each after checking that no
  published or draft document referenced them. Library: 36 assets / 38.9 MB → 23 / 7.9 MB, none unused.

---

## [2026-11-23] — /trainers loading speed

Diagnosed slow-appearing cards on /trainers (reported in Safari). HTML is served from Vercel's cache in
~0.2–0.6 s; the delay was client-side.

### Fixed
- **Stagger grew with list length.** Cards used `delay={i * 0.06}`, so with 17 coaches the last cards waited
  ~1 s *after* scrolling into view before fading in. Now `(i % 3) * 0.06` (per grid column). Homepage preview
  uses `(i % 4) * 0.07`.
- **Double image processing.** Sanity photos went Sanity CDN → Vercel `/_next/image` → browser. Cold Vercel
  cache misses took 0.4 s up to a 28 s timeout (all photos were new today). The source was also capped at
  480 px wide, so retina screens got an upscaled image.

### Added
- `src/components/ui/SanityImage.tsx` — `next/image` wrapper with a loader that requests each srcset width
  directly from Sanity's CDN (`w`/`h` rescaled to keep the crop, `auto=format` → WebP/AVIF). Measured
  cold ~0.7–1.1 s, warm ~0.2–0.3 s. Used on /trainers, /trainers/[slug] and the homepage TrainersPreview.
- /trainers: first row of photos is `loading="eager"` + `fetchPriority="high"`.

### Verified
- `tsc --noEmit`, eslint and `npm run build` pass. Loader URLs tested against Sanity CDN at 384/640/1080/1920 w.

---

## [2026-11-23] — Coach profiles import from "S7 Coaches.xlsx"

### Added
- `sanity/schemas/trainer.ts` — new `achievements` field (string array).
- `src/app/trainers/[slug]/page.tsx` — Achievements list (Trophy icon) below Certifications.
- `scripts/import-coaches.mjs` — one-off import of the 15 coaches from the sheet. Dry run by default;
  `node --env-file=.env scripts/import-coaches.mjs --commit` writes (needs `SANITY_API_TOKEN` with write access).
  Updates 8 existing trainers (bio/certs/specialisations/achievements replaced; blank sheet cells leave fields alone;
  name, slug, photo, experience and order untouched) and creates 7 new ones (`trainer-<slug>` ids, title "Coach",
  no photo/experience). Idempotent. Uploads 11 photos from `coaches-images-optimized/` (resized to max 1600×2400,
  mozjpeg q88; 128.9 MB → 5.4 MB) with alt text, replacing existing profile photos. Anjana, Jaseer, Saifu, Aswin have none yet.

### Changed
- `trainer.experience` is no longer required. The "X yrs" badge (listing, homepage preview) and the
  "X Years Experience" label (profile) are hidden when it is empty.

### Fixed
- `ALL_TRAINERS_QUERY` / `TRAINER_BY_SLUG_QUERY` read `yearsExperience`, but the schema field is `experience`, so
  every card showed " yrs" with no number. Now `coalesce(experience, yearsExperience)`.

### Verified
- `tsc --noEmit`, eslint and `npm run build` pass. Import committed to production (transaction K6qoRX1Be6cgGU0JDBxrxF, 15 mutations, 11 photos); read-back shows 17 active trainers.

---

## [2026-07-04] — AI/GEO SEO: FAQPage + aggregateRating

Added the two highest-value structured-data signals for AI answer engines
(Google AI Overviews, ChatGPT Search, Perplexity, ClaudeBot) and Google rich
results. Both follow the Sanity-first + static-fallback convention.

### Added
- `src/components/home/FAQAccordion.tsx` — client accordion. Answers are **always
  in the DOM** (height-animated, never conditionally unmounted) so crawlers read
  every answer without triggering the expand interaction.
- `src/components/home/FAQ.tsx` — homepage FAQ section (Server Component wrapper).
- Homepage FAQ section + **FAQPage JSON-LD** in `src/app/page.tsx`, with a
  6-question static fallback (location, hours, free trial, personal training,
  CrossFit, membership) and Sanity override via `HOME_FAQS_QUERY`.
- **aggregateRating** on the LocalBusiness/HealthClub schema
  (`getLocalBusinessJSONLD()` in `src/lib/seo.ts`), sourced from new Sanity
  fields with a default of 4.8 / 500 (mirrors the visible homepage rating —
  guideline-safe).
- `DEFAULT_AGGREGATE_RATING` constant in `src/lib/seo.ts` (single source of truth
  for the schema default and the GoogleReviews display).

### Changed
- `sanity/schemas/siteSettings.ts` — new fields: `faqs` (Homepage FAQs),
  `googleRating` (0–5, default 4.8), `googleReviewCount` (default 500).
- `src/lib/sanity/queries.ts` — added `SITE_SETTINGS_RATING_QUERY` and
  `HOME_FAQS_QUERY`.
- `src/app/layout.tsx` — now async; fetches the rating (explicitly cached with
  `revalidate: 3600` so all routes stay static/ISR) and passes it into the
  global LocalBusiness schema.
- `src/components/home/GoogleReviews.tsx` — the visible rating (was hardcoded
  4.8 / 500+) now reads `googleRating` / `googleReviewCount` from Sanity, keeping
  the on-page number in sync with the aggregateRating schema.

### Build verification
- `npm run build` ✅ — homepage still Static (○, 1h ISR).
- Rendered HTML confirmed to contain `FAQPage` + `AggregateRating` JSON-LD, the
  FAQ question/answer text server-side, and the visible 4.8 rating.

### Notes
- FAQ content and the rating are editable in Studio → Site Settings once seeded;
  until then the static fallbacks render, so the schema is live immediately.

## [2026-07-04] — Remove Pricing page

Fully removed the `/pricing` page and every reference to it across the app and CMS.

### Removed
- `src/app/pricing/` — route (`page.tsx`, `loading.tsx`).
- `src/components/pricing/FAQAccordion.tsx` — used only by the pricing page (dir now empty/removed).
- `sanity/schemas/pricingPlan.ts` — Sanity content-model schema for pricing plans.

### Changed
- `src/components/layout/Navbar.tsx` — removed "Pricing" nav link.
- `src/components/layout/Footer.tsx` — removed "Pricing" quick link.
- `src/components/layout/WhatsAppFAB.tsx` — removed the `/pricing` contextual-message branch.
- `src/lib/whatsapp.ts` — removed `WA_MESSAGES.pricing`.
- `next-sitemap.config.js` — removed `/pricing` from `additionalPaths` (sitemap regenerated).
- `src/app/api/revalidate/route.ts` — removed `pricingPlan → ["/pricing"]` mapping.
- `src/lib/sanity/queries.ts` — removed `ALL_PRICING_PLANS_QUERY`.
- `src/types/index.ts` — removed `PricingPlan` interface.
- `sanity/schemas/index.ts` — removed `pricingPlan` import + registration.
- `sanity.config.ts` — removed "Pricing Plans" Studio desk list item.

### Follow-up cleanup — orphaned Pricing FAQs
- `sanity/schemas/siteSettings.ts` — removed the `faqs` field ("Pricing Page — FAQs"), orphaned once the Pricing page was deleted.
- `src/lib/sanity/queries.ts` — removed `FAQS_QUERY` (only the deleted Pricing page consumed it).

### Notes
- Existing `pricingPlan` documents in the Sanity dataset are untouched but are no longer editable in Studio; restore the schema from git if pricing is reinstated.
- Any existing `faqs` data on the `siteSettings` document is likewise orphaned (field removed from schema) but still present in the dataset.

### Build verification
- `npm run build` ✅ — zero TypeScript errors, no `/pricing` route, sitemap regenerated without `/pricing`.

## [2026-03-07] — Phase 1: Init
- Created CLAUDE.md, docs/ folder structure (all 8 doc files)

## [2026-03-07] — Phase 2: Scaffold
- Next.js 16.1.6 + React 19, Tailwind v4, all deps installed
- globals.css (design tokens), layout.tsx, types/, lib/, hooks/ created
- Build ✅

## [2026-03-07] — Phase 4: Layout Components
- Navbar, Footer, WhatsAppFAB, MobileBottomCTA, PageTransition
- Build ✅

## [2026-03-07] — Phase 5: Shared UI + Brand Update
- Logo, Button, SectionHeading, AnimatedCounter, ScrollReveal, GrainOverlay, Skeleton, Modal
- Accent updated #FF3A3A → #FF5500
- Build ✅

## [2026-03-07] — Phase 6: Homepage Sections
- Hero, Highlights, FacilitiesPreview, TransformationPreview, TrainersPreview, GoogleReviews, LocationPreview (real Maps embed), CTABanner
- CSP fix: frame-src uses origin not path
- Build ✅

## [2026-03-07] — Phase 7: Inner Pages (all)
- PageHero, FAQAccordion, FreeTrialForm, ContactForm (components)
- Pages: /facilities, /trainers, /trainers/[slug]×6, /transformations, /about, /blog, /blog/[slug]×3, /pricing, /contact, /free-trial, /not-found, /error
- Build ✅ (21 pages)

## [2026-03-07] — Phase 7: Git + Build Fixes
- Pushed to GitHub: https://github.com/sarath6622/sector7-website.git
- Fixed: WA_MESSAGES.trainer() call, Zod v4 enum syntax
- Build ✅

## [2026-03-07] — Phase 8: Sanity CMS Integration

### Added
- `sanity/schemas/` — blockContent, trainer, transformation, blogPost, facility, pricingPlan, testimonial, siteSettings, index (9 files)
- `sanity.config.ts` — Studio config, custom structure (Site Settings singleton + all collections)
- `src/app/studio/[[...tool]]/layout.tsx` + `page.tsx` — Embedded Studio (ssr:false via next/dynamic)
- `src/app/api/revalidate/route.ts` — ISR webhook handler

### Changed
- `src/lib/sanity/client.ts` — urlFor(), SanityImageInput, isSanityConfigured, sentinel projectId ("unconfigured")
- `src/lib/sanity/queries.ts` — slugs flattened, yearsExperience aliased, new fields
- `src/app/trainers/page.tsx`, `[slug]/page.tsx` — ISR 1h, Sanity-first
- `src/app/blog/page.tsx`, `[slug]/page.tsx` — ISR 1h, Sanity-first
- `package.json` — cross-env NODE_OPTIONS=--max-old-space-size=4096 build script
- `next.config.ts` — Split CSP: /studio gets relaxed, others full
- `CLAUDE.md` — Phase 8 ✅

### Build verification
- `npm run build` ✅ — 22 pages, zero TypeScript errors
- /studio → Dynamic (ƒ), /blog + /trainers → ISR 1h revalidate

### To activate Sanity
1. https://www.sanity.io/manage → New Project
2. .env.local: NEXT_PUBLIC_SANITY_PROJECT_ID, NEXT_PUBLIC_SANITY_DATASET, SANITY_API_TOKEN, SANITY_REVALIDATE_SECRET
3. Visit /studio, add content
4. Webhook: URL=https://domain.com/api/revalidate?secret=VALUE, trigger create/update/delete, projection { _type, slug }

---

## [2026-03-07] — Phase 9: API Routes + Form Wiring

### Fixed
- `src/app/studio/[[...tool]]/page.tsx` — Studio now shows setup instructions instead of crashing when `NEXT_PUBLIC_SANITY_PROJECT_ID` is unset (lazy dynamic import only runs when configured)

### Added
- `resend` npm package installed
- `src/lib/rateLimit.ts` — in-memory rate limiter (3 req/IP/hour), shared across all form routes
- `src/app/api/contact/route.ts` — Zod validation, honeypot, rate limit, Resend notification + auto-reply
- `src/app/api/trial/route.ts` — Zod validation, honeypot, rate limit, Resend notification + confirmation email with WhatsApp link
- `src/app/api/newsletter/route.ts` — Zod validation, honeypot, rate limit, Resend welcome email

### Changed
- `src/components/forms/ContactForm.tsx` — wired to `/api/contact`, server error display
- `src/components/forms/FreeTrialForm.tsx` — wired to `/api/trial`, server error display
- `CLAUDE.md` — Phase 9 ✅

### Build verification
- `npm run build` ✅ — 25 pages, zero TypeScript errors
- /api/contact, /api/trial, /api/newsletter, /api/revalidate → Dynamic (ƒ)

### To activate email
1. Create Resend account: https://resend.com
2. Add to `.env.local`: `RESEND_API_KEY=re_...`
3. Add: `NOTIFICATION_EMAIL=your@email.com`
4. Add: `FROM_EMAIL=SEC7OR Fitness <noreply@yourdomain.com>`
5. Verify your sending domain in Resend dashboard

---

## [2026-03-09] — Trial Popup (Scroll / Timer / Exit Intent)

### Added
- `src/components/layout/TrialPopup.tsx` — global conversion popup (Client Component)
  - Triggers on first of: scroll depth ≥ 45%, 30-second timer, or mouse exit intent (top of viewport)
  - Shown max once per session via `sessionStorage` key `sector7_popup_shown`
  - Skips entirely on `/free-trial` page
  - Split layout: accent-orange left panel (trust bullets) + 3-field mini form (Name, Phone, Goal)
  - Submits to `/api/trial` with tomorrow as `preferredDate`, `evening` as `timeSlot`, `popup` as `referral`
  - Honeypot field for bot protection
  - Escape key closes; backdrop click closes; scroll locked while open
  - Framer Motion fade+slide enter/exit animations
  - Success state shown inline without closing the modal

### Changed
- `src/app/layout.tsx` — imports and renders `<TrialPopup />` after `<MobileBottomCTA />`

### Build verification
- `npm run build` ✅

---

## [2026-03-09] — Image Gallery + Lightbox (Facilities)

### Added
- `src/components/facilities/ImageGallery.tsx` — Client Component for zone photo gallery
  - Single image: hover-to-expand hint, click opens fullscreen lightbox
  - Multiple images: large main image + horizontal thumbnail strip (active thumbnail highlighted in accent)
  - Photo count badge (`1 / 4`) on main image
  - Lightbox: Framer Motion backdrop + panel animations, dark overlay
  - Lightbox navigation: prev/next arrows, keyboard ArrowLeft/Right, touch swipe (50px threshold), Escape to close
  - Scroll lock on `document.body` while lightbox open
  - Rendered via `createPortal` to `document.body`
  - Graceful no-images fallback: gradient placeholder with zone name

### Changed
- `src/app/facilities/page.tsx` — Sanity branch now passes all zone images to `<ImageGallery>` (previously showed only first image); removed direct `next/image` usage from page file

### Build verification
- `npm run build` ✅

---

## [2026-03-09] — Before/After Slider

### Added
- `src/components/transformations/BeforeAfterSlider.tsx` — interactive drag slider (Client Component)
  - CSS `clip-path: inset(0 X% 0 0)` technique — no canvas
  - Mouse drag (global mousemove/mouseup listeners)
  - Touch drag (passive:false touchmove to prevent page scroll while dragging)
  - Keyboard accessible: ArrowLeft/ArrowRight move slider ±2%
  - `role="slider"` with `aria-valuemin/max/now` on drag handle
  - Before/After text labels in each half
  - Circular white handle with left+right chevron icon

### Changed
- `src/app/transformations/page.tsx` — Sanity branch now renders `<BeforeAfterSlider>` when both `beforeUrl` and `afterUrl` exist; falls back to single image or gradient placeholder

### Build verification
- `npm run build` ✅

---

## [2026-03-09] — Phase 10: SEO + Analytics

### Added
- `src/components/layout/Analytics.tsx` — `GoogleAnalytics` (GA4 gtag via `next/script afterInteractive`) + `MicrosoftClarity` components. Both are no-ops when env vars unset.
- `next-sitemap.config.js` — sitemap config with priority overrides; `/api/*` and `/studio/*` excluded. Runs as `postbuild` script.

### Changed
- `src/app/layout.tsx` — imports Analytics + Clarity; renders `LocalBusiness` JSON-LD (`<script type="application/ld+json">`) on every page; OG image set globally.
- `src/app/page.tsx` — exports `metadata` via `generateMetadata` helper; renders `WebSite` JSON-LD with `SearchAction` (sitelinks search box).
- All static pages (`/about`, `/facilities`, `/trainers`, `/transformations`, `/blog`, `/contact`, `/free-trial`, `/pricing`) — switched from plain `metadata` object to `generateMetadata` helper so every page now has canonical URL, `og:title`, `og:description`, `og:image`, and `twitter:card`.
- `src/app/trainers/[slug]/page.tsx` — `generateMetadata` now sets full OG/Twitter/canonical; renders `Person` JSON-LD (name, jobTitle, worksFor, credentials).
- `src/app/blog/[slug]/page.tsx` — `generateMetadata` now sets full OG/Twitter/canonical with featured image; renders `Article` JSON-LD (headline, author, publisher, image, datePublished).
- `src/app/pricing/page.tsx` — renders `FAQPage` JSON-LD for the accordion + one `Product`+`Offer` JSON-LD per membership plan.
- `package.json` — added `"postbuild": "next-sitemap"` script.

### Build verification
- `npm run build` ✅ — 16 routes, zero TypeScript errors, sitemap generated (sitemap-0.xml + sitemap.xml index).

### To activate
1. **GA4**: add `NEXT_PUBLIC_GA_MEASUREMENT_ID=G-XXXXXXXXXX` to `.env.local`
2. **Clarity**: add `NEXT_PUBLIC_CLARITY_PROJECT_ID=XXXXXXXXXX` to `.env.local`
3. **Sitemap**: already in `public/` after build; submit `https://sector7gym.com/sitemap.xml` to Google Search Console

---

## [2026-03-07] — Trainer Slug Null-Safety Fix

### Fixed
- `src/app/trainers/[slug]/page.tsx` — replaced all `staticTrainer!.X` non-null assertions with safe optional chaining and defaults to prevent crash when a trainer exists in Sanity but not in the static array

### Build verification
- `npm run build` ✅

---

## [2026-03-07] — Full Sanity CMS Migration

### Added
- `SITE_SETTINGS_ABOUT_QUERY` in `src/lib/sanity/queries.ts`
- `FAQS_QUERY` in `src/lib/sanity/queries.ts`
- `timelineEvents`, `gymValues`, `faqs` array fields on `siteSettings` Sanity schema
- `TrainerPreviewItem` + `TransformationPreviewItem` interfaces exported from homepage components

### Changed
- `src/app/page.tsx` — `async` server component; fetches trainers + transformations from Sanity, passes as props
- `src/components/home/TrainersPreview.tsx` — removed static array; accepts `trainers: TrainerPreviewItem[]` prop
- `src/components/home/TransformationPreview.tsx` — removed static array; accepts `items: TransformationPreviewItem[]` prop
- `src/app/trainers/page.tsx` — Sanity-only, empty-state if no data
- `src/app/trainers/[slug]/page.tsx` — Sanity-only, 404 if slug missing
- `src/app/blog/page.tsx` — Sanity-only, empty-state if no data
- `src/app/blog/[slug]/page.tsx` — removed static BLOG_POSTS/TRAINERS imports; related posts via Sanity only
- `src/app/pricing/page.tsx` — Sanity plans + FAQs; static arrays as fallback
- `src/app/facilities/page.tsx` — Sanity zones with photos; static ZONES as fallback
- `src/app/transformations/page.tsx` — Sanity transformations with photos; static array as fallback
- `src/app/about/page.tsx` — Sanity timeline + values; static arrays as fallback
- `sanity/schemas/siteSettings.ts` — added `timelineEvents`, `gymValues`, `faqs`
- `src/lib/sanity/queries.ts` — added `SITE_SETTINGS_ABOUT_QUERY`, `FAQS_QUERY`

### Build verification
- `npm run build` ✅ — 17 pages, exit code 0

### Git
- Commit `ac5af7f` pushed to `origin/main`

---

## [2026-03-08] — Fix: Trainer Profile Transformations

### Fixed
- `src/app/trainers/[slug]/page.tsx` — the transformations section was a hardcoded placeholder; it never queried Sanity. Replaced with a real fetch + before/after card grid.

### Added
- `TRANSFORMATIONS_BY_TRAINER_QUERY` in `src/lib/sanity/queries.ts` — fetches all transformations where `trainer._ref == $trainerId`
- Trainer profile page now renders before/after photo pairs, goal badge, weight change, duration, and testimonial quote for each linked client

### Files touched
- `src/app/trainers/[slug]/page.tsx`
- `src/lib/sanity/queries.ts`

### Build verification
- `npm run build` ✅ — 19 pages, exit code 0

### Git
- Commit `61ab89f` pushed to `origin/main`

---

## [2026-03-08] — Data: Facility Zones Seeded into Sanity

### Added
- Sanity documents created for all 4 facility zones:
  - `facility-strength-training` — Strength Training (order 1)
  - `facility-cardio-zone` — Cardio Zone (order 2)
  - `facility-crossfit-zone` — CrossFit Zone (order 3, was pre-existing from Studio)
  - `facility-functional-zone` — Functional Zone (order 4)
- All zones seeded with description, equipment list, and display order matching the previous static data
- `/facilities` page now fully Sanity-driven — static `STATIC_ZONES` fallback is no longer triggered

### Notes
- Seed script was run from project root (`seed-facilities.mjs`) then deleted (contained API token)
- Future zone updates: use Sanity Studio → Facility Zones

---

## [2026-03-09] — UX Fixes: TrialPopup Mobile, iOS Zoom, WhatsApp Redirect

### Fixed
- `src/components/layout/TrialPopup.tsx` — mobile close button was hidden behind the orange panel (absolute-positioned X got covered). Replaced with a compact orange header bar containing the headline + X button inline on mobile (`flex md:hidden`). Desktop layout unchanged.
- `src/components/forms/FreeTrialForm.tsx`, `ContactForm.tsx`, `TrialPopup.tsx` — all form `inputCls` changed from `text-sm` (14px) to `text-base` (16px) to prevent iOS Safari auto-zoom on input focus.

### Changed
- `src/components/forms/FreeTrialForm.tsx` — form submission now opens WhatsApp (`wa.me`) with pre-filled booking details instead of calling `/api/trial`. Added `TIME_LABELS` and `GOAL_LABELS` maps.
- `src/components/layout/TrialPopup.tsx` — form submission now opens WhatsApp with pre-filled booking details. Removed `submitting`/`serverError` state.
- `src/lib/whatsapp.ts` — added `trialBooking()` message template accepting `{ name, phone, date, timeSlot, goal }`.

### Build verification
- `npm run build` ✅

---

## [2026-03-09] — Visual Enhancements: Scroll Progress Bar + Cursor Glow

### Added
- `src/components/layout/ScrollProgress.tsx` — thin 2px accent (`#FF5500`) bar fixed at top of viewport, fills left-to-right as user scrolls. Uses Framer Motion `useScroll` + `useSpring` (stiffness: 100, damping: 30) for physics-based feel.
- `src/components/layout/CursorGlow.tsx` — soft orange radial gradient (650px, rgba(255,85,0,0.07)) that lazily follows cursor on desktop only (`hidden md:block`). Uses `requestAnimationFrame` + lerp factor 0.1 for smooth trailing. `pointer-events: none` so it never blocks interactions.

### Changed
- `src/app/layout.tsx` — added `<CursorGlow />` and `<ScrollProgress />` before `<Navbar />`.
- `src/components/home/Hero.tsx` — decorative vertical accent line opacity reduced from `accent/40` → `accent/15` (was too visible in the navbar area).

### Build verification
- `npm run build` ✅

---

## [2026-03-09] — Fix: Duplicate Navbar on /free-trial

### Fixed
- `src/components/layout/Navbar.tsx` — `isFreeTrial` check now returns `null` instead of a minimal header. The `/free-trial` page has its own fixed `top-0 z-50` header, so the global Navbar was rendering a second bar on top of it. Returning `null` removes the overlap entirely.

### Build verification
- `npm run build` ✅

---

## [2026-03-10] — Hero Layout Overhaul + UI Cleanup

### Added
- `sanity/schemas/siteSettings.ts` — new `heroImage` field (type: image, hotspot enabled). Description guides upload: "1200×1120px, portrait orientation". Appears in Sanity Studio under **Site Settings → Hero Image** (above Default OG Image).
- `src/lib/sanity/queries.ts` — added `HERO_IMAGE_QUERY` fetching `heroImage` from siteSettings.

### Changed
- `src/components/home/Hero.tsx`:
  - Layout changed from single left-aligned column to **two-column CSS grid on desktop** (`grid-cols-1 lg:grid-cols-2`). Copy on left, image slot on right.
  - Right column: renders real `<Image>` from Sanity when `heroImageUrl` is provided, with edge-fade gradients (left/bottom/top) to blend into dark background. Falls back to a styled dark placeholder with "Gym Photo — Add via Sanity CMS" label.
  - CTA buttons: changed container from `flex-wrap` to `flex-col sm:flex-row sm:flex-wrap` so all buttons are full-width on mobile and natural width on sm+.
  - Removed "Chat on WhatsApp" CTA button from hero (cleaner, two-button layout).
  - Removed `buildWhatsAppURL` / `WA_MESSAGES` imports (no longer needed in Hero).
  - Heading `fontSize` adjusted from `clamp(3.5rem, 10vw, 8rem)` → `clamp(3.5rem, 8vw, 7rem)` to prevent overflow in narrower left column.
  - Added `import Image from "next/image"`.
  - Accepts `heroImageUrl?: string | null` prop.
- `src/app/page.tsx` — fetches `heroImageUrl` from Sanity using `HERO_IMAGE_QUERY`, passes to `<Hero heroImageUrl={heroImageUrl} />`.
- `src/app/layout.tsx` — removed `<WhatsAppFAB />` and its import (floating green button removed from all pages).

### Removed
- WhatsApp FAB floating button removed from global layout.
- "Chat on WhatsApp" button removed from hero CTAs.
- CSS scroll snapping (was already reverted; confirmed clean in `globals.css`).

### Build verification
- `npm run build` ✅ — 19 routes, zero TypeScript errors, sitemap regenerated.

### Git
- Commit `7212067` pushed to `origin/main`

### To add hero image
1. Open Sanity Studio → Site Settings
2. Scroll to **Hero Image** field (above Default OG Image)
3. Upload gym photo (portrait, ~1200×1120px recommended)
4. Publish — image appears live after next ISR revalidation (1h) or on redeploy

---

## [2026-07-28] — Free Trial Removed Sitewide

The gym has discontinued its free trial programme. Every trial-related route,
component, API, form, copy string, and analytics event has been removed. The
primary conversion path is now the existing `/contact` page.

### Removed
- `src/app/free-trial/page.tsx` — the trial landing page (and its self-contained header).
- `src/app/api/trial/route.ts` — trial booking API route (Resend notification + confirmation emails).
- `src/components/forms/FreeTrialForm.tsx` — full trial booking form.
- `src/components/layout/TrialPopup.tsx` — auto-triggered popup (30s timer / 45% scroll depth / exit intent) with its mini booking form.
- `src/lib/whatsapp.ts` — `WA_MESSAGES.trialConfirmation` and `WA_MESSAGES.trialBooking`.
- `src/lib/analytics.ts` — `GA_EVENTS.trialFormStart` and `GA_EVENTS.trialFormSubmit`.
- `src/types/index.ts` — `TrialFormData` interface.
- `next-sitemap.config.js` — `/free-trial` entry (`/contact` raised 0.7 → 0.9 to take over as the top conversion page).

### Changed
- `next.config.ts` — added `redirects()`: `/free-trial` → `/contact` with `permanent: true`, so existing inbound links, search results, and printed QR codes keep working and pass SEO equity to `/contact`. Note: Next.js emits **308 Permanent Redirect** (not 301) for `permanent: true` — Google treats the two identically for link-equity purposes.
- `src/components/layout/SiteChrome.tsx` — dropped `<TrialPopup />` and its import; doc comment no longer mentions popups.
- `src/components/layout/Navbar.tsx` — desktop CTA "BOOK FREE TRIAL" → **"JOIN NOW"** (`/contact`); mobile menu CTA "Book Free Trial" → **"Join Now"** (`/contact`). Removed the `isFreeTrial` check that returned `null` (the page it guarded no longer exists), so the global nav now renders on every non-Studio route.
- `src/components/layout/MobileBottomCTA.tsx` — primary button "BOOK FREE TRIAL" → **"JOIN NOW"** (`/contact`); GA4 `cta_click` payload updated (`cta_text: "Join Now"`, `destination: "/contact"`). Removed the `isHidden` pathname guard and the now-unused `usePathname` import.
- `src/components/layout/Footer.tsx` — removed the "Book Free Trial" quick link.
- `src/components/home/Hero.tsx` — primary CTA "Book Free Trial" → **"Join Now"** (`/contact`).
- `src/components/home/CTABanner.tsx` — CTA "Book Your Free Trial" → **"Get Started"** (`/contact`); body copy no longer promises a free first session; `aria-label` updated.
- `src/app/trainers/[slug]/page.tsx` — CTA "Book a Session" → **"Enquire Now"** (`/contact`).
- `src/app/page.tsx` — metadata description no longer says "Book your free trial today". Static FAQ fallback: "Can I try the gym before joining?" reworded to "Can I visit the gym before joining?" (walkthrough, not a free session); the membership sign-up answer no longer references a trial.
- `src/app/layout.tsx` — root metadata description updated to match.
- `src/app/blog/[slug]/page.tsx` — two static fallback article closers no longer pitch a free trial.
- `src/components/ui/Modal.tsx` — JSDoc usage example now references `ContactForm` instead of the deleted `FreeTrialForm`.

### Docs updated
- `CLAUDE.md` — primary goal now "membership enquiries"; `/free-trial` and `/api/trial` dropped from the Phase 7 / Phase 9 rows.
- `docs/architecture/ARCHITECTURE.md` — removed `free-trial/page.tsx` and `api/trial/route.ts` from the tree, the "Free Trial" rendering-strategy row, and `/api/trial` from the rate-limiting note.
- `docs/architecture/api-routes.md` — removed the entire `POST /api/trial` section.
- `docs/ui-components/COMPONENTS.md` — removed the `FreeTrialForm` entry; Navbar / MobileBottomCTA / Button entries updated to the new CTA labels and targets.

### Verification
- `npm run build` ✅ — exit 0, zero TypeScript errors, 17 routes (was 19: `/free-trial` and `/api/trial` gone).
- `npm run lint` ✅ — no new errors. Problem count dropped 24 → 12; all 12 remaining are pre-existing (`useMediaQuery`, `AnimatedCounter`, `BeforeAfterSlider`, `ImageGallery`, `Navbar` scroll effect, unescaped entities).
- `grep -ri trial src/ sanity/` — clean; only remaining hits are the intentional redirect comment in `next.config.ts` and the word "Indus**trial**" in the Footer tagline.
- `public/sitemap-0.xml` regenerated — zero `/free-trial` entries.

### Follow-up for the site owner
- **Sanity CMS content checked — clean.** All 22 published documents (trainers, facilities, testimonials, transformations, the blog post, and siteSettings) were queried and none mention "trial". `siteSettings.faqs` is `null`, so the homepage renders the static FAQ fallback in `src/app/page.tsx` that was updated above. If trial copy is ever added back via the Studio at `/studio`, it will render — the code no longer references it anywhere.
- GA4: the `trial_form_start` / `trial_form_submit` events will stop firing. Retire or archive any GA4 goals, funnels, or Looker Studio reports that depend on them.
- Any external ads, Google Business profile posts, or printed material pointing at `/free-trial` will now land on `/contact` via the 301 — worth updating the creative to match the new messaging.
