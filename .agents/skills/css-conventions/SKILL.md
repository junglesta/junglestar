---
name: css-conventions
description: Canonical CSS rules — snake_case, OKLCH, @layer cascade, design-token primitives, single source of truth (no bespoke buttons), mobile-first + container queries, accessibility, and system-preference light/dark. Universal house rules, with the SHAMAN @shaman/css implementation called out where it's project-specific. Read before touching any CSS.
---

# CSS Conventions

These are the universal house CSS rules. The **principles** (snake_case, OKLCH,
`@layer`, single source of truth, design tokens, mobile-first, container queries,
accessibility, system-preference theming) apply to every project. The
**implementation primitives** documented here are SHAMAN's shared **`@shaman/css`**
package (`packages/css/`), consumed by every app via `@import "@shaman/css";` at the
top of its global stylesheet. Other projects (e.g. FIKO) implement the same
principles in their own system — see their own skill; do not assume `@shaman/css`
exists there.

**This skill is docs only.** Don't change CSS to "comply" unless that change is the
task; the migration notes at the bottom record where SHAMAN's code still diverges.

---

## Key principles (the eight rules)

1. **snake_case only** — class names AND custom properties. Underscores, never
   hyphens, camelCase, or BEM `__`/`--`. e.g. `.sh_button`, `--sh_accent`,
   `.chat_identity`.
2. **Design-token-driven** — custom properties, never magic numbers. If a value
   isn't a token yet, add the token first, then use it.
3. **OKLCH for new colors** — never hex/rgb for NEW colors. Existing hex/oklab
   tokens are legacy (see migration notes); don't add more.
4. **Mobile-first** — author the mobile layout first, enhance upward with
   `@media (min-width: …)`.
5. **Container queries** for component-level responsiveness — a component reacts to
   its container, not the viewport: `.container { container-type: inline-size }`
   then `@container (min-width: …)`.
6. **Accessibility first** — honor motion preferences, maintain contrast, keep touch
   targets ≥ the tap-size token (`min-height: var(--sh_tap_size)`, currently 48px).
7. **No preprocessor** — plain modern CSS only. `@layer`, nesting, `oklch`/`oklab`,
   `color-mix` are bundled by Lightning CSS in each Astro app. No Sass/Less/PostCSS.
8. **`!important` ONLY in the utilities layer** — visibility/spacing helpers
   (`.sh_hidden`, `.pad_block_*`, …) use it intentionally because a utility must be
   able to win. **NEVER** `!important` in component, theme, or app styles — the
   `@layer` order already makes overrides win.

---

## Naming — snake_case

snake_case, underscores only, no hyphens, no BEM.

- **Shared `@shaman/css`** uses the **`sh_` prefix** so "from the shared system" is
  visible at a glance:
  - Tokens: `--sh_<group>_<name>` — `--sh_accent`, `--sh_radius_lg`, `--sh_surface_2`.
  - Component classes: `.sh_<component>[_<part|variant>]` — `.sh_button`,
    `.sh_button_ghost`, `.sh_accordion_summary`, `.sh_chat_bubble_user`.
  - Utilities: `.sh_<prop>_<value>` — `.sh_flex`, `.sh_gap_4`, `.sh_text_muted`.
- **App-local classes that are NOT shared house style** (an app's own shell: nav,
  footer band, composer, session card) are **plain snake_case WITHOUT the `sh_`
  prefix** — `sidebar_brand`, `chat_identity`, `composer_field`. The `sh_` prefix
  stays reserved for the shared package so it keeps meaning "shared system."
- BEM (`block__element` / `block--modifier`) is the legacy dialect being migrated
  out. Do not introduce new BEM names.

---

## Single source of truth — style components, not instances

**Reusable UI is governed by ONE set of component classes.** Buttons above all.

- Every button site-wide uses **`.sh_button`** (variants `.sh_button_ghost`,
  `.sh_button_lg`), defined once in `packages/css/components/button.css`. There is
  **no bespoke button.**
- **To change how a button looks or behaves — even if only one page shows it — edit
  the shared component class.** That is the only place the look is decided. Fixing
  the source keeps every instance consistent and re-tunes them all at once.
- ✅ Button too dark everywhere → change `.sh_button` in `button.css`.
- ✅ Want a CTA tied to a region's palette → make the class *read region tokens* so a
  master change cascades.
- ❌ Re-skinning a button inside a page's `<style>` or a wrapper component scope.
- ❌ Forcing `currentColor`/colors on a button in a wrapper, fighting the shared
  class (this exact pattern causes color-drift bugs).
- **NEVER** fix a shared component by adding an ad-hoc rule next to its use: no page
  `<style>`, no wrapper override, no higher-specificity selector for that one
  instance. It **forks the look and rots into drift.**

**Allowed exception — genuine one-off, non-identity tweaks only.** A truly local
adjustment that does NOT touch visual identity (e.g. this page's banner needs extra
`padding-block`, or one icon's `stroke-width`) may live **scoped** in that
page/component's `<style>`. If the tweak touches the component's *identity* — fill,
text color, border, hover, shape, weight — it is NOT a one-off; it belongs in the
component class.

Same discipline for every shared component: accordion, prose, card, gradient frame.
App-only widgets that two apps would *not* share stay in the app's own `@layer app`,
not in `@shaman/css`.

**Adding/changing a shared component:**
1. Create/edit `packages/css/components/<name>.css`; write rules under `.sh_<name>`
   using tokens only (no raw hex/px — add a token if missing).
2. `@import "./components/<name>.css" layer(components);` in `shaman.css`.
3. Borders ≥ `--sh_border` (2px, no 1px hairlines). No emojis. Document new tokens in
   `packages/css/README.md`.

---

## Cascade: `@layer`

Declare the layer order once, priority **low → high**:

```css
@layer reset, tokens, base, components, utilities, app;
```

- A later layer always beats an earlier one **regardless of selector specificity**,
  so overrides "just work" without `!important` or specificity hacks.
- `app` is declared last and left empty in the package — **each app fills it** with
  its layout/overrides inside `@layer app { … }`. You already win; don't reach for
  `!important` to beat the package.

---

## Light / dark architecture

**The default theme is the user's system preference (`prefers-color-scheme`) — NOT a
hardcoded light-default or dark-default.** Define BOTH modes and let the system
choose; `[data-theme]` is only a manual override on top.

- Always `color-scheme: light dark` so the browser knows both are supported and
  native UI (form controls, scrollbars, caret) follows the chosen mode.
- Define every themeable value in both modes. Two valid mechanisms:
  - **`light-dark()` per token** — cleanest, no "base" mode; each token resolves to
    whichever the system picks:
    ```css
    :root {
      color-scheme: light dark;
      --bg:   light-dark(#fafafa, #0d1117);
      --text: light-dark(#0b1020, #f6efe4);
    }
    ```
  - **`@media (prefers-color-scheme: …)`** — write one mode's values in `:root`, the
    other under the media query. Which mode's values sit in `:root` is just an
    authoring choice (and the fallback for the rare "no-preference" UA); it is **not**
    "the default" — the system still decides. Set `color-scheme` for each mode.
- **Manual override:** `data-theme="light"` / `data-theme="dark"` on `<html>` wins
  over the system preference. A tiny no-framework JS toggle flips `html.dataset.theme`.

Three-way selector logic for the `@media` mechanism (here `:root` holds the dark
values; light values live in the media query — both follow the system):

```css
:root { color-scheme: dark; /* dark values */ }

@media (prefers-color-scheme: light) {
  :root:not([data-theme="dark"]) { color-scheme: light; /* light values */ }
}

:root[data-theme="light"] { color-scheme: light; /* explicit light, regardless of system */ }
```

`@shaman/css` uses exactly this pattern (dark values in `:root`, light under
`prefers-color-scheme: light`, `[data-theme]` overriding), so it **correctly follows
the system preference** — there is no "default mode" to fix.

---

## Color — OKLCH

- **New colors: OKLCH** (`oklch(L C H)` / `oklch(L C H / a)`). Use
  `color-mix(in oklab, …)` for tints/shades.
- Existing **hex** (`--sh_quote: #1f9d6f`) or **oklab** (`--sh_accent: oklab(…)`)
  tokens are **legacy** — keep them, don't add more.
- Introduce a color as a `--sh_*` token in `tokens.css`, never inline at the use site.
- **Separate identity from interaction.** Keep the brand/identity color (logo,
  decorative accents) structurally distinct from the interactive/CTA color, even when
  they resolve to the same value by default — so they can diverge without a hunt.
  (SHAMAN currently uses `--sh_accent` for both; a dedicated CTA token is the
  direction if they ever need to differ.)

---

## Primitives — the `@shaman/css` token set

The design primitives live in `packages/css/tokens.css` (single source). Reach for
these before inventing a value; add a new token there rather than a magic number.

- **Accent / brand:** `--sh_accent` (+ `_border` / `_divider` / `_surface` / `_dark`),
  `--sh_accent_2` (heading ink), legacy `--sh_accent_gold` / `--sh_accent_coral`.
- **Surfaces & text:** `--sh_bg`, `--sh_surface`, `--sh_surface_2` (`_hover`),
  `--sh_text` (`_muted` / `_faint`), `--sh_on_field`, `--sh_link`, `--sh_quote`,
  `--sh_notice_text`, `--sh_error_text`.
- **Neutrals / rules:** `--sh_overlay`, `--sh_neutral_200/400/700`, `--sh_rule`.
- **Radius (rem scale):** `--sh_radius_sm` 6px, `_md` 10px, `_lg` 14px, `_xl` 18px,
  `_2xl` 24px, `_3xl` 32px; `--sh_radius` (= xl) and `--sh_radius_pill` (999px).
  Use a token — never a hardcoded radius.
- **Borders:** `--sh_border` 2px (default), `--sh_border_strong` 3px (focus/inputs),
  `--sh_border_color`. **No 1px hairlines.**
- **Type:** `--sh_font_mono` / `_serif` / `_sans`; scale `--sh_text_xs … _3xl`.
- **Spacing:** `--sh_space_1 … _8`. **Motion:** `--sh_motion_fast/base/slow`,
  `--sh_gradient_duration`. **Z-index:** `--sh_z_frame/nav/totop`.
- **Gradient field:** `--sh_field_base` / `_gradient` / `_size`, `--sh_frame_ring`.
- **Breakpoints (reference for hand-written queries):** `--sh_bp_sm` 640px,
  `--sh_bp_lg` 1024px. Utility suffixes `sh_*_sm` / `sh_*_lg` mean "at that
  breakpoint and up."

---

## Values caveat — viewport units

**Do not use `svh`/`svw` for non-spacing values** (e.g. `border-radius`, fixed
sizes). Safari recomputes dynamic viewport units as the URL bar collapses/expands,
causing layout jumps. Use a rem/px token for those. `svh`/`svw` is fine only for
intentionally-proportional spacing.

---

## Working rules

- Shared house style → `@shaman/css`. App-shell rules → the app's own `styles.css`
  (e.g. `apps/webapp/src/styles.css`).
- Prefer class-based styling over deep element selectors.
- **Extend the existing visual language before introducing a new one** — reuse a
  token/class before defining a value locally.
- Keep mobile behavior intentional; check the existing breakpoint section before
  adding a media query.
- Avoid `!important` anywhere outside the utilities layer.

---

## Shell aesthetic (SHAMAN — intentional, do not "clean up")

- The shell is **purely functional**: nav, footer, layout, side rails carry no
  decoration. The aesthetic budget is spent on one element only.
- That element is the **animated background gradient field** (`.sh_field` /
  gradient-frame: `--sh_field_gradient`, `--sh_gradient_duration`), applied to
  `<body>` in `Layout.astro`. It holds the slot a future sponsor backdrop may fill
  and meanwhile acts as an "emotional blackboard." **Do not remove or flatten it.**
- The centered **body card** is the constant across screen sizes; edge-to-edge on
  mobile, side rails reappear at wider breakpoints.

---

## Current state / migration notes (honest divergences — don't "fix" as a side effect)

- **Webapp app-shell is now snake_case** (migrated from BEM): `.sidebar_brand`,
  `.chat_identity`, `.composer_field`, … — plain snake_case, no `sh_` prefix. Still
  pending: `button.css` keeps `.sidebar_action` / `.composer_submit` /
  `.sidebar_action_ghost` as `.sh_button` aliases; drop them once the webapp markup
  uses `.sh_button` directly.
- **Existing colors are oklab/hex, not OKLCH** (`--sh_accent: oklab(…)`,
  `--sh_quote: #1f9d6f`, several `#…` tokens). Legacy; **new** colors must be OKLCH.
- **One button size, token-driven.** `.sh_button` is the only button size (the
  `.sh_button_lg` variant was removed); it reads `--sh_tap_size` (48px) and
  `--sh_button_pad_inline`. There is no large/small variant — prominence comes from
  layout, not a second size.
