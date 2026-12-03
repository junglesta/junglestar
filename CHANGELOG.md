# Changelog

## 4.4.10

- **Dev tooling**: added `.claude/launch.json` (`junglestar-dev`: `pnpm astro dev` on port 4321), so the Claude desktop app's browser pane can start a local preview in any checkout or worktree. Not part of the site build; no deploy needed.

## 4.4.9

- **Showcase typo**: Jungle Speak subtitle "Serarch" → "Search".

## 4.4.8

- **Showcase: FIKO added** (Dec 2025): [fiko.junglestar.org](https://fiko.junglestar.org), the layered CSS foundation (cascade layers, OKLCH colours, design tokens). New icon `src/assets/ico/fiko/fiko.svg`: fiko's "F", turned 90° counter-clockwise, in its rounded tile, black outlines only with no fill, to match the other line-style icons. Drawn as shapes instead of font text so it looks the same on every device.
- **Showcase: Jungle Speak re-dated** May 2026 → Dec 2026 after its latest update, so it now leads the list.

## 4.4.7

- **Skills: one copy each**: removed the 6 skill copies from `.agents/skills/` (`preflight`, `css-conventions`, `wrangler`, `workers-best-practices`, `frameworks-on-cloudflare`, `web-perf`). They live only in the global skills repo (`~/.claude/skills`, `junglesta/C_skills`). The repo copy of `preflight` had already drifted from it, and Claude Code was loading the global one anyway. `.agents/skills/` now holds only junglestar-specific skills (none yet; see its README). `AGENTS.md` updated to match.

## 4.4.6

- **Menu order**: Showcase moved to the end, after About, in both the nav (`Nav.astro`) and `menu.json`.

## 4.4.5

- **SVG archive**: 310 SVGs that nothing imports moved from `src/assets/svgs/` into `src/assets/svgs/_archive/` (`icons/`, `noun-project/`, `junglestar/`, `illustrations/`, `brands/`, with a README), kept for later rather than deleted. The 24 live icons keep their paths, so no imports changed. Same-name variants and the old "copy" files now end in `-alt`. Nothing in `_archive/` ships.
- **Dead code removed**: components nothing imports (`AnimHeader2Black`, `WaveSection` + its README, `background_frama`), CSS files not imported anywhere (`awesome_colours`, `landing`, `typography`, `palette`, `fluid_typography/*`), unused images in `src/assets/p/`, 9 unused project logos in `src/assets/ico/`, the old `public/assets/og_*.png` (replaced by the generated `/og/*.png`; `og_logo.png` kept), `public/assets/junglestar_logo.png`, and a stray macOS `Icon\r` file.
- **Showcase fix**: the "webapps" card pointed at a missing `emty.svg`; now an explicit no-icon entry with alt name `webapps` (was a copied `shopify`). It looks the same as before.
- **Config tidy**: dropped unused tsconfig aliases (`@root`, `@footer`, `@fav`, `@pdf`, `@intro`), the `_lab` `fs.deny` rule, the `check`/`buildv`/`builddev`/`upg` scripts and the direct `canvaskit-wasm` devDependency (`astro-og-canvas` still brings it in). `.gitignore` now ignores `.vscode/*` but keeps sharing `extensions.json` and `launch.json`.
- **Agent rule**: the `preflight` skill and `AGENTS.md` now say every commit goes through preflight, even a plain "commit this".

## 4.4.4

- **Shared agent setup (Codex + Claude Code)**: agent notes moved from `CLAUDE.md` to `AGENTS.md` (single source); `CLAUDE.md` now only imports it (`@AGENTS.md`). Repo skills live in `.agents/skills/` (`preflight`, `css-conventions`, `wrangler`, `workers-best-practices`, `frameworks-on-cloudflare`, `web-perf`); `.claude/skills` is a symlink to it. `.gitignore` now ignores only `.claude/settings.local.json`.
- Closed the obsolete Dependabot rollup PR (rollup is no longer in the tree since Astro 7.4).

## 4.4.3

- **Security**: cleared all 15 open Dependabot alerts (8 high, 5 medium, 2 low): `astro` 7.3.8 → 7.4.13 (2 direct alerts), `undici` 8.11.2 → 8.14.0 (via astro → unifont) and 7.29.1 → 7.30.2 (via `wrangler` 4.149.0 → 4.169.0 → miniflare), `fast-uri` 3.1.8 → 3.1.9 (via `@astrojs/check`). Also `@astrojs/mdx` 8.0.3 → 8.1.6, `@astrojs/check` 0.9.10 → 0.9.12. `pnpm audit` clean.

## 4.4.2

- **License unified to CC BY-NC-SA 4.0 everywhere**: footer label (was "CC BY-SA 4.0"), `site.json` `license_url` (pointed at BY-NC-ND 3.0) and README wording now all agree.
- **Footer CC icons**: added the missing NC icon (`src/assets/svgs/cc_icon_nc.svg`, same 20×20 ring style) → CC · BY · NC · SA.

## 4.4.1

- **Security (lockfile only)**: cleared all 9 open Dependabot alerts (all high, all transitive dev/build-time deps — nothing ships to the static site): `fast-uri` 3.1.2 → 3.1.8 (7 alerts, via `@astrojs/check` → yaml-language-server → ajv), `source-map-js` 1.2.1 → 1.2.2 and `http-cache-semantics` 4.2.0 → 4.3.0 (via astro).
- Known leftover: `yaml@2.7.1` (moderate, `pnpm audit` only) is exact-pinned by `yaml-language-server` inside `@astrojs/check` — editor/type-check tooling only; waits on upstream.

## 4.4.0

- **FAQ → data + component**: the 24 hardcoded `<details>` on `/about` now live in `src/data/faq.json` (a `faq` content collection, `file()` loader + zod schema; array order = display order) and render via `src/components/UI/Faq.astro`. Markup normalised (dropped unused `works`/`who` classes and the `center` on the first four summaries). Visible copy unchanged — except "'Old Boy' Rokma" now has its missing space.
- **FAQPage JSON-LD**: emitted from the same data (tag-stripped answers) for search/LLM rich results.
- **Footer tweaks** (manual): Carbon note split onto lines; License line reworded — "This website source code is owned by … and it's licensed under CC…", contribute line folded in, heading 111%.

## 4.3.2

- **Deps refresh**: astro 7.0.2 → 7.3.8, wrangler 4.104 → 4.149, biome 2.5.15, sharp 0.35.5, prettier 3.9.10, @astrojs/check 0.9.10, ts-plugin 1.10.12.
- **Major bumps** (each verified — built HTML and OG cards byte-identical to before): `@astrojs/mdx` 7 → 8, `astro-og-canvas` 0.11 → 0.13 (+ `canvaskit-wasm` 0.42; drops the removed `param` option), `prettier-plugin-astro` 0.14 → 1.1.
- TypeScript held at 6.x — `@astrojs/check` doesn't support 7 yet.
- **Removed** unused `@astro-community/astro-embed-link-preview`; dropped stale `swup`/`protobufjs` build allowlist and `lodash` override from `pnpm-workspace.yaml`.
- **`astro check` now clean (0 errors)**: zod-4 `z.record(key, value)`, nullable `subtitle` in OG route, typed `sty` heading tags.
- **Repo/docs cleanup**: removed conflicting `.nvmrc` (22) — `.node-version` 24.15.0 is canonical; removed Netlify leftovers (`.netlify/`, `quick-netlify-deploy.sh`, Jekyll-era `quick-deploy-guide.md`, gitignore entries); shipped plans moved to `docs/archive/` (`PLAN.md`, `ROADMAP.md`), `SYNOPSYS.md` → `docs/`; `CLAUDE.md` gains stack/docs-map/release-flow sections; README license link, year, and command table fixed; `*.generated.json` excluded from Biome.

## 4.3.1

- **Books search always-expanded**: the `/books` search (from the Baobab component) previously collapsed to a magnifier-only icon that opened on focus — easy to miss on both mobile and desktop. Page-level CSS override now pins it open as a full-width row (up to 30rem) above the sort/filter controls, at every width. Shared `@bookbat/baobab` package untouched.

## 4.3.0

- **Library grows by 53 books** (222 → 275): appended the `rokindobooks-54` batch — an Indonesia/Bali/Asian-art themed set (Soul spirit and mountain, Ring of fire, Artists on Bali, Hanga, Birds of Bali, and more). One exact duplicate ("Bali", isbn 9783796518737) was skipped. Merged into `library.json` (source of truth) and regenerated `library.generated.json`.
- **27 new cached covers** added under `public/book-covers/` via `pnpm covers` (add-only; existing covers untouched).

## 4.2.1

- **Dev tooling bumped**: `typescript` → 6.0.3, `prettier` → 3.8.4, `sharp` → 0.35.2. Build stays green. (4 pre-existing `astro check` type errors remain — unrelated to the TS bump; present at 5.9.3 too.)
- **README**: Astro badge corrected 6 → 7.

## 4.2.0

- **Astro 7 upgrade**: moved to Astro 7 and `@astrojs/mdx` 7. Pinned the Vite CSS minifier back to esbuild (`vite.build.cssMinify`) — Vite 8 (bundled with Astro 7) switched the default to lightningcss, which rejected some of this project's CSS.
- **Library data reformatted**: `library.json` single-element arrays collapsed onto one line (Biome) — pure compaction, no data changes.
- **BackgroundFrame component**: new shared component drawing a centered full-viewport frame with light/dark-aware side borders. Not wired into any page yet.

## 4.1.2

- **Colour system simplified**: per-page colour management radically reduced — each page now sets a single `--brand` token; all region colours (`--region_head`, `--region_main`, `--region_foot`) derive automatically. Removed legacy `--bg`/`--fg` aliases and the unused `awesome_colours.css` import.
- **Two-blues scroll bug fixed** on `/discoverability`: `page_intro` wrapper now carries an opaque `background-color: var(--brand)` so `main`'s light region doesn't bleed through during sticky scroll. Removed the redundant background from `.landing_screen`.
- **Landing screen icon** restored: icon colour shifted `+0.13 L` above the brand background via relative OKLCH so it's visible against any `--brand` value.
- **Service cards** (showcase page): subtitle, description, and date text now render white on the brand-blue card background.
- **Dev script** now wipes `.astro` cache before every start (`rm -rf .astro && astro dev`).
- **pnpm lodash override** moved to `pnpm-workspace.yaml` (was silently ignored in `package.json`).
- **WorksCard hover** replaced removed `--brand_dark` alias with inline relative OKLCH (`calc(l - 0.06)`).

## 4.1.1

- **Docs**: `ROADMAP.md` synced to reality (the header/hero/colour/social-card/design-system arc shipped across `3.12.0`→`4.1.0`; status now SHIPPED). Added repo `DEPLOY.md` — architecture TL;DR (host/CDN, DNS, email, Node, pnpm) + step-by-step deploy one-liners.
- **Netlify decommissioned**: Cloudflare Workers is now the sole production host. Docs updated — pushing `master` deploys nothing; only `pnpm deploy:cf` ships.
- **SVG build-step**: a custom `black-to-currentcolor` svgo plugin (`astro.config.mjs`) rewrites black `stroke`/`fill` → `currentColor` at build (output only), so a re-exported icon that re-hardcodes `#000` can't regress the page-luma colour inheritance.
- **Slot rename**: the hero slot `inside_header` → `page_intro` (matches the `<div class="page_intro">` it feeds) across `Layout.astro` + 7 pages.
- **README**: added status/tech badges (Live, Cloudflare Workers, Astro, TypeScript, Biome, pnpm, Node, PWA, license).

## 4.1.0

- **Style guide rebuilt (`/sty`)** as a DX-focused design-system reference on the Layout template (nav assured, kept `noindex`). Every token is a **click-to-copy** chip (copies its `var()` / class). Sections, tokens-first then elements:
  - **Colour** — brand scale (50–900) with resolved OKLCH values shown, brand + transparents, green & orange ramps, Whites and Blacks & greys (sorted light→dark), white/black alpha (on a checkerboard), region ramp + semantic.
  - **Type** — heading scale tagged with `--hN-weight`, the weight ramp, body + font tokens.
  - **Spacing**, **Radius & Shadow** — visualized.
  - **Components** — live buttons, links, a `.card`, the `.card_list` bento grid and the responsive `.grid_projects`, plus a few utility classes.
  - **System** — aspect-ratio tiers (with a live readout of the current tier's tokens), base print styles, and a fully-documented **AutoContrast / `contrast-color()`** entry (native CSS + Astro component + `@supports` fallback, with code examples).
- **New tokens**: `--jgreen_lightest`, `--jorange_lightest` (light end of each ramp → 5 steps each) and `--grey_color_lightest` (neutral, same lightness as `--whiteDIRTY`).
- **Homepage intro animation**: the meme SVGs no longer balloon — `slide-pulse-slide` midpoint `scale(2)` → `scale(1.5)`.
- **Code styling**: `<code>` background is now pure white (was `#fafafd`) with a touch more padding (`2px 6px`).

## 4.0.1

- **Header fits the logo**: `.brand_mark` uses `min-height` (not a fixed `tap_size`) so the logo icon sets the row height instead of overflowing the band; symmetric block padding gives it breathing room.
- **Tag pages restyled**: a distinct off-white scheme — `--whiteOFF` header & footer, `--whiteDIRTY` content band, `--whiteOFF` cards — replacing the brand-blue ramp (the blue clashed with the orange content-type cards). Content text is dark to suit the light band.
- **Card hover micro-interactions**: the subtitle `→` arrow slides right and the card icon scales to 105% on hover (shared `cards.css`, so it applies to the design/content card grids too).

## 4.0.0

Milestone release marking the completed header / hero / colour-system / social-card redesign (the 3.12.x–3.13.x arc). Final tweaks in this version:

- **OG card logo**: now drawn in the brand blue (`#0069cc`) with a thinner stroke (a transparent, background-less mark), for a subtler tonal look on the dark-blue gradient.
- **Tag OG cards**: description copy changed from “Posts tagged …” to “Tip tagged …”.

## 3.13.1

- **OG card template polish**: title now uses the website's thin heading weight (Light) instead of heavy Black, and the logo is a larger (≈2.5×), transparent **background-less** white outlined mark (rasterised from `logo_stroke.svg` → `public/assets/og_logo.png`) instead of the old blue-square logo. Title size tuned so the longest two-line titles keep clear margin above the description.
- **Hide the style guide from crawlers**: `/sty` now ships `<meta name="robots" content="noindex,nofollow,nosnippet">` (via `sitemap={false}`) and is disallowed in `robots.txt`.

## 3.13.0

- **Dynamic Open Graph cards**: every page now gets its own 1200×630 social card, generated at build time via `astro-og-canvas` (`src/pages/og/[...route].ts`) — page title set BIG, uppercase, heavy-weight, in the site font (Source Sans 3, vendored), on a brand-blue gradient with the logo. Replaces the old static-image map (home/services/showcase had been falling back to a cropped square logo). `Head.astro` derives each page's card URL from its pathname.
- **OG / head meta fixes**: `og:type` is now `website` by default and `article` only on blog posts (was `article` everywhere); added `og:image:width`/`height` (1200/630) and `og:image:alt`/`twitter:image:alt`; `description` falls back to the site description when a page (e.g. a subtitle-less article) passes none. Moved `<meta charset>` to the very top of `<head>` (it was being pushed past the byte limit by the font-preload links). Collapsed the double space in the site-wide `title_start | title_end` pattern at the source.
- **Section bands**: new shared `.section_band` component (`styles/layers/compo/bands.css`) — a full-width band behind each page's intro heading, coloured `var(--brand)` to match the post-card borders, with white heading text. Applied to design, content, showcase, about, and offer. Content keeps dark heading text (its orange master is light); offer uses a lighter blue tint so the band stands out on that darker page.
- **Per-page colour diversification (luma only)**: each page now sits at a distinct lightness of the same brand blue — discoverability (deepest) → showcase → offer → design → about (lightest) — while content stays orange. Footers are intentionally left uniform (the footer tier uses an absolute lightness and only the unchanged chroma/hue of `--brand`).
- **Hero icons** now take the page colour: the big landing icon is tinted via `currentColor` (`color: var(--brand)`), recolouring both fill- and stroke-based icons; home uses the footer tint instead.
- **Header**: the JUNGLESTAR wordmark hides in the tablet band (601–900px) to give the scrolling nav room (logo icon stays; phones/desktop unchanged); nav chips are now vertically centred against the brand mark (were defaulting to top-aligned).
- **Footer modal** fixed: its trigger is now wired on `astro:page-load`, so it survives View-Transitions navigations (previously it stopped working after the first client-side navigation).
- **Offer page**: pricing grid switches to 3 columns at `> 820px` (so landscape phones get the 3-up layout); minor copy tweaks.

## 3.12.1

- **CTA buttons tied to the page palette**: `.cta` now derives from the per-page region ramp — fill = `--region_foot` (the footer's light tier), text = `--fg_foot`, outline = black — so every CTA matches its page's footer and re-tunes automatically when a page's master colour changes. Hover inverts to a white fill with brand-coloured text **and** a matching brand-coloured outline, which "lights up" while staying AA-accessible on any background (the previous `--brand-600`/`--brand-400` hovers either darkened or broke white-text contrast). Fixes the content page's CTA blending into its deep-orange section (fill no longer equals the section background) and the design page's too-dark blue.
- **Removed an instance-level override** that fought the shared class: `CTAMailBanner` no longer hard-sets `color`/`border-color: currentColor`, so the single `.cta` recipe governs every CTA site-wide (homepage intro, offer, Gmap, SlowWebsite, etc.).
- **Docs**: documented the "style the component, not the instance" rule in the `css-conventions` skill (shared button classes are the single source of truth; only genuine non-identity one-offs may be scoped in a page's `<style>`).

## 3.12.0

- **Header refactor (logo + wordmark + chips)**: rebuilt the site header — an outlined **logo mark** + **JUNGLESTAR wordmark** on the left, nav chips pushed far right, on a single line. Token-based sizing (`--header_text_size` / `--header_text_spacing`) so the wordmark and chips share one source (no `em`). Renamed `shared/NavScroll.astro` → `header/Header.astro`; it now wraps a semantic `<header>`, and `Layout.astro`'s old hero `<header>` became `<div class="page_intro">` (one banner landmark).
- **Mobile nav → hamburger + full-page modal**: on ≤600px the nav collapses to a hamburger that opens a full-page `<dialog>` with a replica top bar (the header "stays present" and the hamburger slot shows the X). Wired on `astro:page-load` so it survives view transitions; closes on link tap / Esc / backdrop / resize-to-desktop.
- **Static hero, single `<h1>` per page**: removed the big brand-name `h1` and logo from the hero and killed the on-scroll scroll-timeline fade (and its tall scroll region) sitewide. Each page now declares exactly one `<h1>` — pages pass `title` to `LandingScreen` for a hero h1, or promote a body heading. Hero DOM normalized to plain, classless elements inside `.landing_screen` / `.landing_height` (`100svh` portrait, `188svh` landscape) with fresh baseline styling.
- **AutoContrast OKLCH fix**: the canvas-luminance fallback no longer silently returns black for `oklch()` colours (sentinel + `color-mix` sRGB probe, bails to the CSS default if unresolvable). Styleguide `sty.astro` refreshed to the current palette (brand scale + harmonizer ramps).
- **Discoverability lists**: `WHAT WE DO / WHAT YOU GET / THEN YOU CAN` are now real centered `<h4>` headings; the three blocks are equal-width within a centered 34rem column with left-aligned items and even rhythm (dropped the `margin-left: 15dvw` shift).
- **Landing icons** unified to `stroke="currentColor"`: `design` → `island.svg`, `showcase` → `junglestar_awards.svg`, `discoverability` → `gmap_pin.svg` (path `stroke-width="6.2"` to match the hero's forced weight at its 400-viewBox), `about` → `junglestar_people.svg`.
- **Copy & layout tweaks**: hero paragraph `max-width` 30ch → 75ch; footer credit line restructured (repo name + `v{version}` on their own line); About page — new `junglestar_people` icon, FAQ reordered (LIVE Projects first), TLDR copy reworked; refreshed Design and Discoverability hero copy.
- **Docs**: added `COLOR.md` (single-`--brand` → region-luma colour system) and `ROADMAP.md`. Purged stray `em` units sitewide → `rem` / spacing tokens.

## 3.11.1

- **Homepage main is dark again**: the intro background SVGs are line art drawn for a black canvas, so the home `<main>` now uses a black background with light text (scoped to `body.index` — the rest of the site keeps the near-white main from the region ramp). `IntroSection` text returned to light.
- **Design icon outline**: `truck.svg` had `stroke="#000"` hardcoded on its paths, so it stayed black instead of inheriting the head's text colour; switched to `currentColor` so the animated icon shows a white outline on the deep header.

## 3.11.0

- **Colour system — one master per page, luma-derived regions**: head / main / footer backgrounds are now luma variations of a single per-page master colour instead of three independently-set colours. The master is just `--brand` (overridable per page); `base.css` derives `--region_head` (deep, light text), `--region_main` (near-white, dark text) and `--region_foot` (light tint, dark text) from it via OKLCH relative colour, all declared on `<body>` so overriding the master re-tunes the whole page. Fixes footers that clashed with page tops (the "electric two-blues" vs "soft pastel" split).
- **Layout**: replaced the `background` prop with `master?: "--brand" | "--jgreen" | "--jorange"` (sets `--brand` inline). Removed the parallel `bg_*` body-class mechanism (`awesome_colours.css` emptied) — it set head/main/footer independently, which was the root cause of the mismatch. Footer rule in `animatio.css` collapsed from a 6-page hand-list to a single `.footer_site` using `--region_foot`.
- **Menus**: unified top (`.nav_scroll_item`) and bottom (footer `.button`) menus to one hard-outline recipe (full-strength `currentColor` border, transparent fill); active top-nav item is a filled chip. Removed redundant per-page button overrides.
- **Pages**: migrated all 12 pages off `background=`/`bg_*`/`mainClass="bg_white"`; `content` uses `master="--jorange"`, the rest use the brand-blue ramp. Homepage `IntroSection` now renders dark-on-light (was white-on-blue). Fixed `sty.astro`'s contradictory body class and a broken/`--brand_lightest` undefined-var rule on `content`.

## 3.10.3

- **Security**: added `/.well-known/security.txt` (RFC 9116) so researchers have a clear vulnerability-disclosure contact (`info@junglestar.org`).

## 3.10.2

- **Housekeeping**: stop shipping macOS `.DS_Store` files — the `build` script now strips them from `public/` before building (they were being served publicly at `/.DS_Store`). `deploy:cf` reuses `pnpm build`, so the Worker gets the same guard. Deleted the throwaway DNS-import file.

## 3.10.1

- **Cloudflare deploy tooling**: added `wrangler` (dev dependency) and a `deploy:cf` script (`astro build && wrangler deploy`), a `$schema` reference on `wrangler.jsonc`, and ignored `.wrangler/`. Enables GitHub auto-deploy (Workers Builds) and local `pnpm deploy:cf`. Validated with `wrangler deploy --dry-run` (reads `dist`, config OK).

## 3.10.0

- **Hosting → Cloudflare (migration in progress)**: added `wrangler.jsonc` for Cloudflare Workers static assets (serves `./dist`), with `html_handling: "drop-trailing-slash"` to match Astro's `trailingSlash: 'never'` (the Workers default otherwise 307-redirects `/about` → `/about/`, contradicting our no-slash canonicals). Production DNS cutover is still pending — the site remains live on Netlify until then.
- **Analytics**: removed Google Analytics (`gtag.js`) and the `@astrojs/partytown` integration entirely. Cloudflare Web Analytics (cookieless, first-party) will be wired in at DNS cutover. No analytics ships in this interim release.
- **Node pinned**: added `.node-version` (`24.15.0`) — a single source of truth honoured by nvm/fnm, Netlify, and Cloudflare builds.
- **Dead code removed**: deleted 11 unused components (`ExternalLinks`, `CTAMailButton`, `AnimHeader2Brand`, `AutoContrastScroll`, `TableOfContents`, `QrModalButton`, `Accordion`, `CTAButton`, `brand/SVGstar`, `brand/QR`, `heads/asciiartdude`) and the unused `utils/getPosts.ts`.
- **Housekeeping**: `site.json` `deploy_check` → Workers URL, dropped the Netlify status badge; README points to Cloudflare hosting.
- **QR modal**: bumped the copyable URL text to `font-size: 1rem`.

## 3.9.4

- **About**: fixed the same two-tone background seam as the showcase page — the header inherited the body's `--white` while `<main>` used `bg_white` (`--whiteOFF`). Body now set to `--whiteOFF` for one uniform page colour. (`services`/`offer`/`tag` pages don't set `bg_white` on `<main>`, so they were already seamless.)

## 3.9.3

- **Performance**: moved Google Analytics (`gtag.js`) off the main thread via `@astrojs/partytown`. The GA loader + config now run in a web worker (`type="text/partytown"`), with `forward: ['dataLayer.push']` so `gtag()` calls reach the worker. Removes GA's main-thread/parse cost from the critical path. Still prod-only (Netlify `CONTEXT === "production"`). **Verify GA Realtime receives hits after deploy** — Partytown proxies the `collect` beacons cross-origin.

## 3.9.2

- **Performance**: collapsed the client-script request chain flagged by Lighthouse ("avoid chaining critical requests"). New build-time integration `preload-script-deps` injects a `<link rel="modulepreload">` for the shared chunk that each page's script stub imports (e.g. `page.[hash].js` → `index.[hash].js`, the prefetch runtime), so the browser fetches it in parallel instead of after parsing the stub. Hash-agnostic; pure resource hint — no change to View Transitions or prefetch behaviour.
- **Showcase**: fixed a two-tone background seam — the header used `--white` while the projects section used `--whiteOFF`. Both now use `--whiteOFF` for a single uniform page colour (added `--whiteOFF` to the Layout `background` prop).
- **Modals**: restyled `Modal` and `QRmodalLink` dialogs — solid black background with white text, opaque backdrop, and viewport-relative padding/sizing.

## 3.9.1

- Added showcase projects: **BOOK BAT** (bat.junglestar.org) and **BA ZI Calculator** (bazi.junglestar.org), with their icons.
- Refreshed showcase dates/subtitles for Jungle Speak, Casa Asia, and Divino.
- Removed Junglo Shoes from the showcase.

## 3.9.0

- **Color system → single source of truth**: `--brand` is now the only seed; added a derived `--brand-50…900` shade scale via OKLCH relative color (`oklch(from var(--brand) …)`), remapped legacy `--brand_lighter/light/dark/darker` aliases onto it, and derived `--brandT25/50/75` from `--brand`. Change `--brand` and the whole palette retunes.
- **Removed all gradients**: deleted the animated `gradient-move` footer radial gradients (green/orange/blue) in favour of a flat `var(--brand)` footer; replaced `WaveSection` purple/coral linear-gradient defaults with brand tokens.
- **Hybrid by page**: `showcase` and `about` switched from full brand/green floods to calm light pages. `WorksCard` restyled for light backgrounds (raised white tiles, resting shadow) and fixed the `service`/`webapp` variants whose white text was invisible on light.
- **Offer page**: recommended tier now visually wins — "Best Seller" solid-brand pill + elevation, "Best Value" lighter brand shade, "Awesome" outlined pill (all three labels now share a badge). Fixed the broken "See Demo" link (anchor self-closed, text fell outside it).
- **Homepage**: removed leftover debug `background:red`; calmed intro-block scroll spacing; homogenised intro body text (one size/line-height/weight, `<strong>` bold kept); CTA buttons are now solid filled brand instead of a faint outline.
- **About**: intro wrapped in a white block with a brand border and a monochrome `award`-icon "25 years of expertise" badge.
- **Copy**: fixed "breifly" → "briefly" and "fight to help to help the planet. Change." → "fight climate change".
- **Version display**: moved out of the homepage meta title into the footer copyright line.
- **Tooling**: added `clean` (`rm -rf .astro dist node_modules/.vite`) and `dev:clean` scripts.

## 3.8.3

- Reverted tracking measurement ID to the correct value for junglestar.org

## 3.8.2

- Corrected tracking measurement ID in `site.json`

## 3.8.1

- GA now gated on Netlify `CONTEXT === "production"` — excludes dev, local preview, deploy-previews, and branch builds (only fires on live junglestar.org)

## 3.8.0

- Upgraded Astro v5.17.3 → v6.3.7 (+ `@astrojs/mdx` v4 → v5, `@astrojs/check` 0.9.9, `@astrojs/ts-plugin` 1.10.9)
- Bumped `@biomejs/biome` to 2.4.15
- Migrated `experimental.fonts` → top-level `fonts` (stabilized in Astro 6)
- Migrated `experimental.svgo` → `experimental.svgOptimizer(svgoOptimizer({...}))` (renamed API)
- Added Google Analytics (gtag.js) via new `GoogleAnalytics.astro` component, prod-only, async, ID sourced from `site.json`

## 3.7.0

Release rollup of 3.6.1–3.6.7:

- Offer page responsive card grid + landscape phone layout
- Per-section OG images (1200x630) + article metadata (`article:author`, `article:section`, `article:tag`)
- Social media section polish + `text-wrap: pretty` everywhere
- SVG stroke scoping: thin strokes on `.four_icon_group`, proper `stroke-width` on large-viewBox icons
- Tags moved to bottom of post content
- Fixed `--brand_lighter` oklch out-of-gamut rendering
- Centered h1/subtitle on slug pages + unified `--logo-stroke: 4.5`
- Fixed lodash prototype pollution vulnerability via pnpm override

## 3.6.7

- Fixed mean_icon SVG strokes: scoped thin `--logo-stroke-icon` to `.four_icon_group` only
- Offer page cards: responsive grid (single col → 3-col at 850px), constrained heading width
- Fixed card padding and text wrapping (`text-align: pretty` → `text-wrap: pretty`)
- Landscape phones: hide logo, overtitle, and scroll animation — single-screen header

## 3.6.6

- Fixed mean_icon SVG strokes: scoped thin `--logo-stroke-icon` to `.four_icon_group` only
- Large-viewBox icons (desperate, jumping, gmap) now use proper `stroke-width: 5` from `.outlined` class

## 3.6.5

- Fixed lodash prototype pollution vulnerability (4.17.21 → 4.17.23) via pnpm override

## 3.6.4

- Article OG metadata: `article:author`, `article:section`, `article:tag` on slug pages
- Per-section OG images (1200x630 stroke logo): blue for design, orange for content, black for discoverability, white for offer, green for about
- OG image selection via pathname map in Head.astro
- Tags prop wired through Layout → Head pipeline

## 3.6.3

- `text-wrap: pretty` on all on_scroll_msg children
- Social media section: ul centered with inline padding, evenly spaced rows
- Thinner SVG strokes in mean_title sections, YouTube play icon stroke refined
- Share icon responsive sizing on mobile via clamp
- Icons group wider on mobile (95%/90dvw)

## 3.6.2

- Moved Tags nav to bottom of post content in all 10 MDX files
- Fixed `--brand_lighter` oklch out-of-gamut rendering (two-tone blue on design page)
- Fixed undefined `--bg_brand_lighter` variable in `.bg_brand_light` class

## 3.6.1

- Centered h1 and subtitle on slug pages at all screen sizes
- Tags row centered at all sizes (was only 1024px+)
- Unified `--logo-stroke: 4.5` across all breakpoints for consistent logo weight

## 3.6.0

- Tag navigation system: tags are now clickable links to tag index pages
- Shared `Tags.astro` component replaces duplicated inline JSX in all 10 MDX files
- `src/utils/tags.ts` utility for tag URL generation and static path building
- Unified tag pages at `/tag/[tag]` showing posts from both design and content sections
- Tags reuse `.button` base class (no more duplicate CSS)
- SEO tag portfolio refactoring: 33 tags → 15 searchable tags, fixed typos
- Tag page cards show section color (blue for design, orange for content)
- Simplified link exclusions: `:not(.button)` covers both buttons and tags
- NavScroll centered at 1024px+
- Tags row centered at 1024px+

## 3.5.12

- Rescaled all content SVGs to unified 400x400 viewBox (was mix of 24x24 and 400x400)
- Added `--stroke_unitless` CSS token for responsive SVG stroke-width control
- Grid cards get thick strokes (10), single pages get thin strokes (3)
- Fixed SVG color inheritance: compass, bright-star, building now use currentColor
- Stripped building.svg to phone outline + text (removed CC logo circle)
- Bento box grid layout for design/content index pages
- SVG icon sizing: 80px mobile → 96px tablet → 112px desktop
- Single page hero SVG click navigates back (history.back)
- Hidden top nav on slug pages (hideNav Layout prop)
- Moved h1/subtitle inside .post_content for consistent column alignment
- Centered headings in .grida landing screens
- Fixed ul/ol alignment in post content
- Consolidated .post_hero_image styles into post_image.css (single source of truth)

## 3.5.11

- Removed about page header gradient animation (consistent with index header cleanup)

## 3.5.10

- NavScroll: active/hover states use border opacity instead of background color
- NavScroll: border uses `currentColor` with `color-mix` for automatic dark/light adaptation
- Fixed `.bg_brand .nav_scroll` forcing black background — now uses `var(--brand)`
- Removed index header gradient animation (inconsistent — no other page had one)
- Fixed heading font weights at 1024px breakpoint (h1–h5 values were too low)
- Migrated skills to `<name>/SKILL.md` directory format
- Added `READMEs/font-weights.md` documenting the responsive weight system

## 3.5.9

- NavScroll: removed opacity dimming for better text contrast (Lighthouse a11y fix)

## 3.5.8

- Added NavScroll component: horizontal touch-scrollable nav driven by `menu.json`
- NavScroll shows active page state via `aria-current`
- Added NavScroll to Layout (appears on all pages)
- Global `--tap_size` reduced to 44px (WCAG minimum)
- Global `--radius` bumped to `clamp(7px, 0.5rem, 1.25rem)`
- Reduced `.on_scroll_msg` font-size on sub-375px screens
- Removed details borders in post_content for design/content pages

## 3.5.7

- PWA: added `start_url`, `scope`, `id`, `description` to web manifest
- PWA: added service worker (`sw.js`) with network-first caching
- PWA: added `apple-mobile-web-app-capable` and `mobile-web-app-capable` meta tags
- PWA: site is now installable on mobile and desktop

## 3.5.6

- SVG sizes fixes

## 3.5.5

- SVG fix

## 3.5.4

- More SVG improvements and fixes
- SVG stroke fix

## 3.5.3

- Stroke color + pad fix
