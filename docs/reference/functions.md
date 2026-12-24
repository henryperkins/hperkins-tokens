# `functions.php` and `inc/`

What `functions.php` and the files it loads from `inc/` do. Read this before
changing how styles, scripts or editor settings load. The bundle loader is
covered in [css.md](css.md), and the header in [header.md](header.md).

## Front-end stylesheets and scripts

Because Assembler registers `assembler-style` from the *stylesheet* dir — which
under a child theme resolves to **this** theme's `style.css` — the child CSS
would load twice.

On `wp_enqueue_scripts` (prio 20), `functions.php` dequeues `assembler-style`,
then enqueues **parent-then-child explicitly** (`assembler-parent` →
`hperkins-tokens`), then `hperkins-pages` — **skipped on the front page**
(`! is_front_page()`; the front page uses no page-layout CSS, and the full-page
router adds the sheet's `<link>` on client swaps to other pages — verified
live).

`inc/component-styles.php` adds the `hperkins-c-*` bundles to the same hook;
they print between `hperkins-tokens` and `hperkins-pages`, which is the order
the rules had inside `style.css` before the split.

The same hook injects the footer- and hero-backdrop image URLs as CSS custom
properties (`--hp-footer-backdrop-url`, `--hp-council-hero-backdrop-url`) via
`wp_add_inline_style` (the hero uses an `image-set(webp,png)` branch when
`elvenbook.webp` exists), and enqueues the deferred progressive-enhancement
scripts `header-controller.js`, `form-enhance.js`, `router-scroll.js`,
`digest-register-filter.js`, and `reader.js`. `about-resume.js` loads on every
route from its own prio 30 hook; see [about.md](about.md).

The Council controller replaces the retired `nav-close-delight.js` and
`header-search.js` listeners.

No-JS fallbacks: the header exposes its complete noscript navigation, the
contact form is a `mailto:` form, the subscribe form is a real HTTPS POST to
`admin-post.php` (see the subscribe endpoint below), every filterable ledger
renders complete and unfiltered, and an essay's § section marks are ordinary
same-page links.

## Ledger filters

`digest-register-filter.js` is config-driven and drives two ledgers on
`/placement-method-and-evidence/`: the 34-term keyword ledger and the 9-row
market screen. It still has a mode for the evidence register that
`/job-placement-digest/` dropped on 2026-10-06.

Each classifies rows from the row's own words (`th strong` for standing, the
merged State cell for the market screen) and declines to mount unless it can
classify every row, so a ledger is either fully filterable or exactly as it is
without JavaScript.

Its three token lists are asserted against
`scripts/verify-job-placement-digest-source.js`, in order — first match wins, so
a reordering is a behaviour change.

## Editor stylesheets

On `after_setup_theme` (prio 20), `functions.php` rewrites editor styles to load
**three** sheets — parent `style.css`, child `style.css`, and
`imladris-pages.css` (the editor previews page CSS on every template since
`add_editor_style` registers globally) — dropping only the fragile relative
`style.css` entry (so other plugins' editor styles survive).

Also `remove_action(..., 'assembler_preload_fonts', 1)` — the parent preloads an
InterVariable font path that 404s under this child (Imladris serves its own
`theme.json` font faces).

`inc/component-styles.php` adds the three bundles to the editor as well. They
load first there; see [Load order](css.md#load-order).

## Pattern category and block styles

On `init` (prio 9), `functions.php` registers the **`hperkins` pattern
category** and block styles — `core/button`:
`secondary`/`ghost`/`accent`/`link`; `core/quote`: `imladris`.

The same hook registers the six component styles listed under
[Block styles](patterns.md#block-styles).

## Cache-busting and version numbers

**Cache-busting is `filemtime()`-based for every hand-authored asset.**
`style.css`, `assets/imladris-pages.css`, the three `assets/c/` bundles, and
every file in `assets/js/` bust on file mtime, so editing any of them ships
under a fresh cache key automatically — no manual step.

Still bump the `style.css` `Version:` header (and mirror it in `readme.txt`)
when you change `style.css`/`theme.json`, but now for **release/version
tracking** (the theme's declared version + changelog source-of-truth), not cache
invalidation.

The parent `assembler-parent` sheet is versioned by Assembler's own `Version`.

## Visitor search

`inc/search.php` applies request-time Jetpack options and matching native
main-query exclusions, without changing database settings or index content.
Optional legacy AI answers are disabled; utility destinations resolve from
WooCommerce settings or page paths; existing `adminQueryFilter` predicates
remain intact. The beta currently has no AI Answer block; inserting that block
is a separate opt-in not governed by the legacy disable filter.

`hperkins_tokens_search_enqueue_assets()` loads the shared
`assets/js/search-enhance.js` for the legacy or blocks overlay. Legacy keeps its
`wp-hooks` dependency and runs the supported image URL hook before
`jetpack-instant-search`.

Beta adds the `assets/js/search-blocks.js` Script Module, extending the public
`jetpack-search` Interactivity store with presentation getters. The registered
Jetpack bootstrap is a dynamic dependency started after `DOMContentLoaded`,
keeping its cloned regions out of WordPress's initial hydration scan. A narrowly
scoped results-list render filter changes only the result iteration binding and
adds a state marker; an empty server seed prevents early hydration from
requesting malformed media before the getter registers.

Jetpack retains query/actions/result ownership, while the getter repairs
relative image URLs and omits the invalid `User 0` author label without mutating
records. The shared adapter owns recovery, failed-image handling, filter
dismissal, and focus restoration (including `s`/`q` close reloads); native
header state stays with `header-controller.js`.

The global Jetpack section in `style.css` supports both DOMs and must outrank
Assembler field rules. The old default journal placeholder is normalized at
render time to site-wide copy while custom navigation placeholders and the
accepted menu snapshot remain intact.

`verify-search.js` covers captured legacy DOM with real upstream CSS and
simulated plugin transitions. `verify-search-beta.js` uses captured anonymous
beta markup and actual plugin modules with anonymous API results; pair fixture
checks with public runtime verification after release.

## Subscribe endpoint

The newsletter form POSTs to `admin-post.php`
(`admin_post[_nopriv]_hperkins_tokens_subscribe`) — nonce check, `is_email`,
per-IP transient rate limit (5/10min, filterable), then storage in the bounded
non-autoloaded `hperkins_tokens_subscribe_requests` option (capped 200,
optimistic concurrency) + a notification mail (recipient filterable via
`hperkins_tokens_subscribe_notify_email`). Duplicates resolve to the generic
success status (anti-enumeration).

WordPress privacy **exporter + eraser** callbacks are registered for the stored
requests.

Status returns via `?hperkins_subscribe=<status>#subscribe`, rendered by the
subscribe pattern, whose wording lives in `hperkins_tokens_subscribe_status()`
(`inc/subscribe-form.php`, 0.3.74). The handler redirects to `wp_get_referer()`,
which reads the form's `_wp_http_referer` first, so a frozen field sends the
visitor wherever it was minted.

The same file's `render_block_core/html` filter re-mints a frozen copy's nonce,
referer and status line for the request rendering it. It reads only inputs
inside `.hp-subscribe__form` and returns a form the pattern rendered in this
request byte for byte.

`scripts/lib/subscribe-form.test.js` (PHP shim) and
`scripts/verify-subscribe-form.php` (WP-CLI, freezing `home` through the REST
templates endpoint) own the contract.

## Query filters

The single.html related loop (queryId **12**) excludes the current post via
`query_loop_block_query_vars`; the home.html journal grid (queryId **11**, seed
offset 3) is tagged so a `found_posts` filter subtracts the offset — without it
core fabricates a trailing empty pagination page at post counts like 7–9. A
third filter stops sticky posts jumping to the top of both home.html loops
(queryIds **10** and **11**). All three are keyed to the template's literal
queryId: renumber the template, update the filter.

## Comments

Comments are closed on the front end (`comments_open` + `pings_open`). The theme
renders no comment UI anywhere — no comments template, no form, no count — but
WordPress would still accept POSTs to `wp-comments-post.php` for any post whose
`comment_status` is open, so discussion could accumulate on a site that never
shows it.

This is a filter, not a database change: nothing is written to post records, and
`add_filter( 'hperkins_tokens_enable_comments', '__return_true' )` restores the
previous behaviour. Admin requests are untouched.

## Responsive candidates for content images

Source: `inc/content-images.php`.

Keep editable `wp:image` markup in page bodies; add delivery attributes with
`WP_HTML_Tag_Processor` on `wp_content_img_tag`. Registered theme images receive
responsive candidates and a matching `filemtime`-busted `src`; existing upstream
`srcset` is preserved.

The About portrait's exact upload path also receives 120/240px WebP derivatives,
and Tableau receives 320/634px WebP candidates. On About only, the portrait
stays eager while registered showcase images become lazy, asynchronous, and lose
inappropriate fetch priority. Other routes retain core's loading decisions.

`verify-performance-assets.js` owns asset budgets and candidate strings;
`scripts/verify-content-images.php` exercises attribute preservation and route
scope inside WordPress.

## Essay reader

Source: `inc/reader.php` and `assets/js/reader.js` (0.3.70, the 2026-09-28
essay-post handoff).

`single.html` opens `<main>` with the reader hero, because core's skip link
targets the first `<main>` and a hero above it made "Skip to content" skip the
H1.

The meta row's third item is a paragraph bound to the
**`hperkins-tokens/read-time`** block-bindings source — `round(words / 230)`
over the stripped, entity-decoded `post_content`, null behind a password — and
the row hides any empty item (production's Govern post has an empty author
name).

`render_block_core/cover` adds the compass `.hp-reader-hero__plate` only when
core emitted no `wp-block-cover__image-background`.

**Section marks key off a bracket, not page identity:** `render_block_data`
opens it when the reader's `core/post-content` starts and
`render_block_core/post-content` closes it, so `render_block_core/heading` wraps
only level-2 headings in the essay body (`.hp-sec` > `.hp-sec__link` + `h2`) and
never the template's "Continue reading" — drop the close and that heading gets a
mark too, which `verify-reader.php` has as a mutant.

Generated ids are `sanitize_title()` of the text, suffixed on a collision with
each other, with any author anchor in the body (pre-scanned, so a later anchor
is not stolen), or with the template's `#subscribe`; an author's anchor is kept
verbatim.

A wholly italic first paragraph is marked `.hp-prose__dek`, and the drop cap
moves past it.

The server labels a mark "Link to the section …"; `reader.js` upgrades it to
"Copy a link…" only where `navigator.clipboard.writeText` exists, copies the
**canonical** URL plus hash (every URL here picks up WooCommerce's geolocation
`?v=` via a 307, and a canonical left stale by a router swap is ignored), and
fills the polite toast only once the clipboard resolves.

`reader.js` is enqueued on every route and re-mounts after router commits like
`about-resume.js`, injecting the progress hairline and toast into `<body>` and
removing them on a swap.

The end mark and the progress measure both look past `.sharedaddy` /
`.jp-relatedposts`, which Jetpack appends *inside* the prose.

The `.hp-related` group keeps the **default** layout so "Continue reading" spans
the 72rem wide column like the `/essays/` grids; a constrained layout narrows
its children to the 44rem content size, and the fixed three columns then set
213px cards.

`scripts/verify-reader.php` (WP-CLI `eval-file`; renders `single.html` around an
unsaved post, so it needs no fixture content) and `scripts/verify-reader.js`
(Chrome, the handoff's checklist) own the contract.

## Postcard star plate

Source: `inc/postcards.php` (0.3.74, the 2026-10-06 unshipped-refinements
handoff).

A `render_block_core/group` filter appends
`<span class="hp-postcard__plate" aria-hidden="true">` as the last child of
every `.hp-postcard__media` group, and the compass star is that span's
`::after`, so it turns a quarter on card hover and title focus while the
diagonal mask, on the span, stays still.

It is a filter rather than template markup so it also reaches a Site Editor copy
of a template, which no edit to `templates/` can touch (production's `home` was
one until it was reverted on 2026-10-07).

`.hp-postcard__media::after { content: none; }` is deliberate: Jetpack Boost's
inlined critical CSS keeps the old `::after` star until it is regenerated, and
without JavaScript that copy stays on beside the full sheet.

`scripts/lib/postcard-plate.test.js` (PHP shim),
`scripts/verify-journal-polish.js` and `scripts/verify-journal-templates.js` own
the contract.

## Other request-time hooks

- A 301 from the agent-owned `flavor-agent-demo` seed slug to
  `/work/flavor-agent/demo/` (`template_redirect`).
- A site-wide `<link rel=preload>` for the Cormorant Garamond display face
  (`wp_head` prio 1, URL matched to the theme.json font face so the browser
  dedupes; theme.json sets every heading in that family and every route opens on
  one, so scoping the preload to the front page left the /essays/ masthead,
  every reader hero, and every archive title to swap).
- A five-hook set that **hides inherited Assembler style variations + section
  styles** from the Site Editor, global-styles/block-type REST responses, and
  the theme-JSON data (so the editor can't switch the child onto parent palettes
  that bypass the locked tokens).

## Theme activation

`after_switch_theme` runs a one-time legacy `wp_global_styles` cleanup (removes
stale `wp-global-styles-pub/` and `…-assembler` posts, clears the theme-JSON
cache). Activation-time migration, not a request-time task; guarded by the
`hperkins_tokens_global_styles_cleanup_v1` option.
