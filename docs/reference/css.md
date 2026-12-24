# CSS and design tokens

How the stylesheets are split, what loads where, and where a new rule belongs.
Token names, editor slugs and CSS variables are listed in
[`DESIGN.md`](../../DESIGN.md), under Token Names and Size Names.

## `theme.json` is the single source of truth

It defines the entire token vocabulary: the palette (`parchment-*`, `mist-*`,
`ink-*`, `green-*` (Evergreen, brand), `river-*` (links/info), `gold-*`
(accent), `twilight-*`, plus semantic `leaf`/`amber`/`rust`/`slate`), the
spacing scale, four self-hosted font families with type scale, and a deep
`settings.custom` tree (`surface`, `text`, `border`, `rule`, `brand`, `accent`,
`feedback`, `status`, `type`, `radius`, `shadow`, `ease`, `dur`, …).

**All stock pickers and free-form value inputs are disabled**
(`defaultPalette`/`defaultGradients`/`defaultDuotone`/`custom`/`customGradient`/`customDuotone`
= false; `defaultFontSizes`/`defaultSpacingSizes` = false;
`customFontSize`/`customSpacingSize` = false, so the editor offers no arbitrary
type or spacing values either) so authors choose only from named tokens.

`settings.typography.fluid` stays `false`, but the `2xl`–`5xl` heading presets
are fluid **by value** — their `size` is a hand-authored `clamp()` (24–36 /
32–48 / 40–64 / 48–88px, 0.3.46), mirrored verbatim in the
`custom.type.hero/h1/h2/h3` shorthand strings, so every heading that uses the
presets is responsive without per-page overrides. Keep the preset and
`custom.type` clamps in the same edit if either changes.

Add new design values **here first**, then alias them in `style.css` — never
introduce a parallel hardcoded value that can drift.

One drift edge *inside* theme.json itself: the `settings.custom` tree repeats
palette hexes as literals (a deliberate DS-mirror choice — `custom.type.*` shows
the `var()` alternative), so when changing any palette color, grep theme.json
for that hex and update the `custom` twins in the same edit.

## The sheets

One sheet always loads, three bundles load when needed, and one holds page
layout. All of them use the variables WordPress generates from `theme.json`.

### `style.css`

The hand-authored sheet, loaded on **every** route. Its `:root` block **aliases
onto the `theme.json`-generated `--wp--preset--*` / `--wp--custom--*` vars**
(e.g. `--hp-neutral-900: var(--wp--custom--text--strong)`) so there are no
parallel hex copies. It then holds the **core component CSS** (`.hp-ring-card`,
`.hp-site-header`, `.hp-footer`, chips/rows, etc.). Treat it as the authored
artifact; keep it clean.

### The bundles in `assets/c/`

`evidence.css`, `interactive.css` and `longform.css` are **conditionally loaded
component bundles** (0.3.57), extracted from `style.css` so the front page ships
none of them (131.4 → 79.2 KiB raw, 26.2 → 17.5 KiB gzip).

Each bundle owns a fixed set of class-name prefixes; `.hp-lead`, `.hp-quote` and
the artifact/evidence vocabulary are `evidence`, the
disclosure/subscribe/input/badge/tag/avatar vocabulary is `interactive`, and
tables/reader-hero/archive-hero/work-template are `longform`.

They enqueue after `hperkins-tokens` and before `hperkins-pages`, preserving the
old source order. See [Conditional component
styles](#conditional-component-styles).

### `assets/imladris-pages.css`

**Page-layout CSS** for designs pulled from the design system (about,
ai-enablement essay, contact, work index, job-placement digest), **plus the
entire blog surface**: the postcard vocabulary shared by
`home`/`single`/`archive`/`search` (`.hp-postcard__*`, `.hp-journal-*`,
`.hp-pagination`) and the reader hero (`.hp-reader-*`).

Deliberately kept **out of `style.css`** so the hand-authored sheet stays
untouched; enqueued separately (handle `hperkins-pages`) and depends on
`hperkins-tokens` so the cascade is right. Put page-specific layout here,
component tokens/CSS in `style.css` or the matching bundle.

The blog rules are the one set of genuinely reusable components living in this
sheet; the front-page skip is safe for them only because `front-page.html`
outranks `home.html` at `/`, so no blog route is ever the front page.

**Anything a blog rule needs on every route must live in `style.css`** — that is
why the heading wrap guard and the reader's post-tag pill are there and not
here.

The pill is the case that shows why the split is done at **selector**, not rule,
granularity: `.hp-tag` and `.hp-reader-tags a` were one grouped rule, `.hp-tag`
is `interactive`-owned, and `.hp-reader-tags a` is not — so the declarations
were written into both files. `wp:post-terms` emits bare `<a>` elements, so the
reader never matches `.hp-tag` and stays styled with no bundle loaded. Move the
whole rule to a bundle and every untagged-by-`interactive` post loses its pills.

### Action rails and closing panels

Prominent page actions compose the canonical Button primitive through
`.hp-action-rail`; final invitations add `.hp-action-panel.is-closing`.
Both are shared components in `style.css`. Page selectors may own surrounding
typography and layout, but compact header, form, icon, and specimen controls
must not opt into either class.

### The About page layer

The entire About page layer (`.hp-about-template…` composition, polish, wide
breakout, and the proof-first plus v2 résumé selectors) lives in
`assets/imladris-pages.css` as of 0.3.56 — `style.css` contains no
`.hp-about-template` selector anymore, and the About source contract enforces
that split. `verify-style-token-usage.js` validates var() usage across all five
authored sheets, each scoped to what actually loads with it: `style.css` alone,
each `assets/c/` bundle against `style.css` plus itself (never a sibling
bundle — they load independently), and `imladris-pages.css` against
`style.css` plus itself.

## Load order

The front end and the editor load the same sheets in a different order.

- **Front end:** `assembler-parent`, `hperkins-tokens` (`style.css`), the
  `hperkins-c-*` bundles, then `hperkins-pages`, which the front page skips.
- **Editor:** the three bundles, Assembler's `style.css`, this theme's
  `style.css`, then `assets/imladris-pages.css`.

So when a bundle rule and a `style.css` rule have equal specificity, the bundle
wins on the front end and `style.css` wins in the editor. Check both places when
a component looks different in the editor.

## Conditional component styles

Source: `inc/component-styles.php` (0.3.57).

**The gate is content, not page identity.** These components arrive through
patterns an editor inserts, so an `is_page()` allowlist would leave them
unstyled the first time one is used somewhere new. On `wp_enqueue_scripts` the
resolver builds a **haystack** — the queried post's body, the template
WordPress actually resolved (`$_wp_current_template_content`, which respects a
Site Editor override stored in `wp_template` and can differ from the theme
file), and **every theme pattern reachable from either, expanded
transitively** — then `strpos()`-matches each bundle's class prefixes against
it. Two coupled maps must stay identical: `hperkins_tokens_bundle_map()` and
`BUNDLES` in `scripts/lib/style-coverage.js`; `verify-performance-assets.js`
fails if they diverge.

Three things are easy to get wrong here:

- **Pattern expansion has to be transitive.** `page-contact.html` names
  `hperkins-tokens/contact`, which names `hperkins-tokens/imladris-subscribe`,
  which is the only source of `.hp-subscribe`. A one-level walk resolved
  `/contact/` correctly only by accident, because `contact.php` independently
  uses `.hp-input` from the same bundle.
- **Template parts are excluded on purpose.** They render on every route, so
  anything they use belongs in `style.css`. The guard has to follow their
  delegations, not just read the part files: `parts/header.html` uses the
  `hperkins-tokens/council-header` dynamic block whose markup lives in
  `inc/council-header.php`, and `parts/footer.html` delegates to the
  `footer-colophon` pattern.
- **The null-haystack "load everything" path is a backstop, not the safety
  net.** WordPress sets `$_wp_current_template_content` for effectively every
  front-end request on a block theme — falling back to the **parent** template
  when this theme owns no match — so the haystack is almost never null. A
  parent-served route with no queried post resolves to **zero** bundles, not
  all three. Product search is one today. `/work/flavor-agent/demo/` is also
  parent-served, but it has a queried post, so its body still selects its
  bundles. Give any new route its own template here.

Enqueue order is carried by the `array( 'hperkins-tokens' )` dependency, which
`WP_Dependencies` resolves at print time — **not** by the priority. The
`require_once` in `functions.php` registers this callback *before* the main
enqueue closure at the same priority 20, so it actually runs first. Keep the
dependency.

## Ledger rows keep one shape

Status is expressed by a **semantic palette plus a redundant word**
(done/review/pending — never color alone).

Within any component, the **row anatomy is fixed** — padding, left-rule width,
and radius are fixed named tokens **per component, never per state**
(`--hp-rule-chip` 7px, `--hp-rule-entry` 3px, `--hp-rule-evidence` 5px,
`--hp-rule-quote` 3px). State changes only the **rule color, surface tint, and a
filled-vs-hollow dot** — never the shape. Preserve this when editing component
CSS.
