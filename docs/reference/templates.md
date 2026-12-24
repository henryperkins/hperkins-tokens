# Templates and page content

Which templates the theme provides, and whether the theme or the database owns
each page body.

## Templates in this theme

`templates/` and `parts/` hold front-page, home/single (blog index + reader),
archive/search/404, page-about, page-ai-enablement, page-case-study,
page-contact, page-job-placement-digest, page-placement-method-and-evidence,
page-work, page-how-this-was-built, page-cart, page-checkout, archive-product,
single-product; header/footer parts. Unspecified templates are **inherited from
Assembler**.

### Archive, search and 404

Theme-owned as of 0.3.46: proper H1 via `wp:query-title` or a heading block,
journal-postcard results reusing the `hp-postcards`/`hp-postcard` vocabulary,
query IDs 13/14 — never reuse 10, 11 or 12, which are keyed to `functions.php`
filters.

`archive.html` also carries the `hp-topic-filter` row, because a term archive is
the only route where core marks the current topic — `wp_list_categories()` reads
the queried object, so `current-cat` never matches on `/essays/` — and it keeps
the archive-type prefix so a category and a tag of the same name do not render
as the same title.

### WooCommerce

This theme overrides four WooCommerce templates instead of inheriting them.
`page-cart.html` and `page-checkout.html` put WooCommerce's cart and checkout
blocks inside this theme's `hp-commerce` layout. `archive-product.html` and
`single-product.html` are each an Assembler copy with targeted edits.

The catalogue is what `product_cat` term archives resolve to (WooCommerce ships
no `taxonomy-product_cat`, so `/product-category/<slug>/` falls through to
`archive-product`); it drops the results-count/catalog-sorting row and gives
each card a summary and an Add to cart button at two columns.

`single-product.html` moves `woocommerce/product-details` out of the 50%-wide
buy-box column into a constrained group below the columns, so long-form product
copy gets the reading measure instead of a half-width column beside an empty
gallery well — this is also what WooCommerce's own default template does. That
block's `align` attribute **defaults to `wide`**, so the override carries an
explicit `"align":"none"`; drop it and the description breaks straight back out
to `wideSize` and the move buys nothing.

## Front page

At `/`, `front-page.html` intentionally outranks `home.html`. Home renders hero
→ Three Rings → the DB-owned Work ledger and closing panel.

The 2026-09 Home handoff uses open action rows and a 900px hero/grid breakpoint;
other pages retain framed action rails. `verify-homepage-hero-polish.js` checks
the full composition, shared edges, paired destinations, and no-JS content at
eleven widths, plus the values `templates/home/Home.dc.html` declares (0.3.72
fidelity pass), desktop hover states and reduced motion.

The kept Home deltas (ring text tints, 17px ledger copy and buttons, 44px
targets, the phone title weight and backdrop) are listed in
`docs/design-system/INDEX.md`; change their owning rule before the page.

## Page bodies in the database

`front-page.html` renders the theme-owned `wapuu-home-hero` pattern and Three
Rings section before the stored Work ledger and closing panel; that
database-owned body is mirrored in `content/page-snapshots/front-page.html`.

`page-about.html`, `page-ai-enablement.html`, `page-job-placement-digest.html`,
`page-placement-method-and-evidence.html`, and `page-work.html` render stored
page bodies through `wp:post-content`; their verified mirrors live in
`content/page-snapshots/about.html`,
`content/page-snapshots/ai-enablement.html`,
`content/page-snapshots/job-placement-digest.html`,
`content/page-snapshots/placement-method-evidence.html`, and
`content/page-snapshots/work.html`.

For these visitor-facing routes, the WordPress database body is canonical and
the committed snapshot is its automatically verified mirror—not an independent
authoring source.

About additionally keeps its **one human-authored candidate** at
`content/page-drafts/about.html` (the guarded local-apply input for the
proof-first redesign): candidate and snapshot may differ only while review is in
progress, the candidate reaches a local DB only via the explicit `--page=about`
draft command, and the snapshot is refreshed only through the parity-checked
`--expect-draft` export.

The published Flavor Agent demo child page (`/work/flavor-agent/demo/`) also
keeps its artifact embed + explainer in `post_content`; because it inherits the
generic page shell rather than a theme-owned wrapper, its verified mirror is
tracked separately at `content/page-snapshots/work-flavor-agent-demo.html`.

Refresh the tracked mirrors with `node scripts/export-page-snapshots.js` only
after intentional live DB-body edits and verify drift with
`node scripts/verify-content-ownership.js`. The retired `plato-artifacts` path
is asserted absent by that verifier.

`page-case-study.html` is the "Case study" template editors can choose for a
page. It renders stored content too, but has no page contract or snapshot.

### Support Engineering and the placement archive

The 2026-10-06 handoff replaces the consolidated Digest candidate with a
three-example Support Engineering page at `/job-placement-digest/`, widened to
40rem after Henry reviewed the local preview. Henry selected Option A: its
closed research summary links to `/placement-method-and-evidence/`, which keeps
all 34 keyword terms and five old section targets.

The subsequent authorized availability cleanup removes ten confirmed unavailable
listings, leaving ten posting records. A further user-requested blog removal
leaves nine selected records with historical July state labels and an October
validation note; the Google Sheet retains its ten-row audit.

The method-to-Digest redirect is retired so the archive remains reachable; the
keyword filter opens on all terms.

Both bodies start in `content/page-drafts/`; accepted snapshots remain verified
database mirrors. Candidate evidence and publication sequencing live in
`docs/runbooks/2026-09-28-placement-consolidation.md`. `router-scroll.js`
retains its generic fragment/disclosure handling.

## Page bodies in a pattern

`page-how-this-was-built.html` is fully **theme-owned**: it embeds the
`hperkins-tokens/how-this-was-built` build-report pattern and its DB page
(post 263) carries an empty `post_content`, so the pattern file is the source of
record — it is deliberately **not** part of the `wp:post-content` snapshot
contract (there is no DB body to track).

`page-contact.html` also takes its body from a pattern,
`hperkins-tokens/contact`.

## Blog templates and `/essays/`

The blog surfaces are fully theme-owned, and `/essays/` is the exception worth
stating. `home.html`, `single.html`, `archive.html`, and `search.html` carry no
`wp:post-content`, so none of them is part of the page-snapshot contract.

`/essays/` is the subtle one: WordPress resolves it through the posts-page
assignment (page **236**), so that page supplies the **document title** while
every visible word on the route — eyebrow, `<h1>`, and lead — is hardcoded in
`templates/home.html`. Editing the page body changes nothing on screen, and
editing the template leaves the tab title behind; change the two together or
they drift apart silently.

Page 236 is deliberately **not** in `content/page-snapshots/` and not in
`page-content-contract.js`, because it owns no rendered body.

A Site Editor copy of `home` (a `wp_template` post with `source: custom`)
outranks the file entirely, so check the template's source before trusting a
`home.html` edit to reach `/essays/`.

Saving `home`, `single` or `page-contact` in the Site Editor also freezes the
subscribe form: the REST response resolves `wp:pattern` blocks into rendered
markup, so the copy stores the nonce, referer and status line of the editing
session. `inc/subscribe-form.php` re-mints those at render (see [Subscribe
endpoint](functions.md#subscribe-endpoint)), but the copy's wording no longer
follows the pattern. Production's `home` copy, saved before that refresh
existed, failed every visitor's subscription with `invalid-request` and sent
them to a REST URL until it was reverted on 2026-10-07.

### Every post needs an excerpt

`single.html`'s standfirst is `wp:post-excerpt`, not a subtitle field. With no
manual excerpt WordPress falls back to the article's opening 40 words, which
then appear twice in a row — once in the hero, once at the top of the prose.
Every published post needs a hand-written excerpt; there is no `has_excerpt()`
guard in the template and no verifier for it, so this is an authoring
requirement, not an enforced one.

### What the blog template check covers

`node scripts/verify-journal-templates.js` pins the couplings a rendered page
cannot show: query IDs against the `functions.php` filters, the WordPress
6.6-compatible empty `sticky` mode on queryIds 10/11 paired with the
`ignore_sticky_posts` filter, the offset-3 ↔ `found_posts` agreement,
`isLink:false` on every postcard featured image, the reader hero inside `<main>`
(the skip link's target) with the read-time binding and its registered source,
the reader hooks and the every-route `reader.js` enqueue, the related grid's
fixed columns, a `wp:query-no-results` for every Query Loop (a loop without one
renders nothing at all when it is empty — under a heading that promised results,
inside the pagination chrome a stale `?query-N-page=…` still draws), arrow
glyphs kept out of pagination labels and left to core's `aria-hidden`
`paginationArrow` span, the reader hero's dim ratio (core only ships dim classes
in multiples of ten — any other value silently renders at 0.5), palette-pinned
hexes inside data URIs, and the pagination touch token.

It needs neither Chrome nor a WordPress install.
