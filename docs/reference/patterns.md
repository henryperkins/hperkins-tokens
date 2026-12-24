# Patterns

What the files in `patterns/` are for and the rules they share, plus the block
styles and state classes to build with.

## What an edit changes

A template or part places these six patterns, so editing one changes the live
site:

- `wapuu-home-hero` and `imladris-ring-card`: the front page
- `contact`: `/contact/`
- `how-this-was-built`: `/how-this-was-built/`
- `imladris-subscribe`: `/essays/`, every essay and `/contact/`
- `footer-colophon`: the footer on every page

Editing any other pattern changes only what is inserted from then on. Page bodies
in the database hold their own copies. AI Enablement, for example, has its own
copy of the ring cards.

## Pattern list

Every slug is `hperkins-tokens/` plus the name below, which is also the file name.

The Bundle column names the stylesheet in `assets/c/` that the pattern needs. It
loads by itself wherever the pattern's classes are used, except in the header and
footer. The front page must load none. In those three places, use only patterns
marked "none". `verify-performance-assets.js` checks this, and
[Conditional component styles](css.md#conditional-component-styles) explains it.

### Components

The `imladris-*` patterns are the design system's reusable parts.

| Pattern | Main class | Bundle | Use it for |
|---|---|---|---|
| `imladris-avatar` | `hp-avatar` | `interactive` | A portrait made from initials |
| `imladris-badge` | `hp-badge` | `interactive` | A small marker for a state or a category |
| `imladris-button` | `wp-block-button` | none | A sample of the five button looks |
| `imladris-callout` | `hp-callout` | `interactive` | A note with an icon and a title |
| `imladris-icon-button` | `hp-icon-button` | `interactive` | A square button that shows only an icon |
| `imladris-input` | `hp-input` | `interactive` | A text field with a label and a help or error line |
| `imladris-pullquote` | `hp-quote` | `evidence` | A client quote in italics with a gold rule |
| `imladris-ring-card` | `hp-ring-card` | none | The three Expose, Govern and Attest cards |
| `imladris-subscribe` | `hp-subscribe` | `interactive` | The newsletter sign-up form |
| `imladris-tag` | `hp-tag` | `interactive` | Topic links |

### Evidence sections

| Pattern | Main class | Bundle | Use it for |
|---|---|---|---|
| `artifact-row` | `hp-artifact-row` | `evidence` | The links that end a Work entry, each labeled by what it verifies |
| `case-study-lead` | `hp-lead` | `evidence` | The opening paragraph of a case study or section page |
| `evidence-first` | `hp-evidence-board` | `evidence` | Work that releases, pull requests, reviews or docs prove better than a screenshot |
| `operational-story` | `hp-operational-story` | `evidence` | One story told across several pages, as with the Flavor Agent governance and demo pages |
| `proof-bar` | `hp-proof-bar` | none | A vertical list of status chips |
| `proof-product` | `hp-product-hero` | `evidence` | The opening of a visual case study, with proof links beside a framed screenshot |
| `quote-block` | `hp-quote` | `evidence` | A client quote. It looks the same as `imladris-pullquote`. |
| `work-entry` | `hp-work` | `evidence` | Entries in the Work ledger |

Only the artifact row in `work-entry` needs the bundle. The front page uses the
same entries without that row.

### Whole pages and fixed parts

| Pattern | Class prefix | Bundle | What it holds |
|---|---|---|---|
| `about-resume` | `hp-about-v3` | `interactive` | The About body, read from its snapshot |
| `ai-enablement` | `hp-aie` | `evidence`, `interactive` | The AI Enablement body, read from its snapshot |
| `contact` | `hp-contact` | `interactive` | The Contact page |
| `footer-colophon` | `hp-footer__colophon` | none | The footer's copyright line and links |
| `how-this-was-built` | `hp-buildreport` | none | The build report page |
| `wapuu-home-hero` | `hp-wapuu-hero` | none | The front-page hero |
| `work-index` | `hp-workindex` | `evidence` | A copy of the Work body |

## State classes

These classes set the color of a state or kind. Any other name leaves the default
look, with no warning.

| Element | Classes |
|---|---|
| `hp-chip`, completed | `is-status-merged`, `is-status-shipped`, `is-status-live`, `is-status-verified` |
| `hp-chip`, in review | `is-status-review`, `is-status-open`, `is-status-release-candidate` |
| `hp-chip`, pending | `is-status-pending`, `is-status-gap` |
| `hp-chip`, category label | `is-category` |
| `hp-work__entry` | `is-status-merged`, `is-status-review`, `is-status-pending` |
| `hp-evidence-row`, state | `is-status-merged`, `is-status-review`, `is-status-pending` |
| `hp-evidence-row`, kind | `is-kind-release`, `is-kind-live`, `is-kind-governance`, `is-kind-source`, `is-kind-demo`, `is-kind-review`, `is-kind-issue`, `is-kind-docs` |
| `hp-product-hero__row` | `is-kind-live`, `is-kind-source` |
| `hp-operational-story__check` | `is-kind-governance`, `is-kind-demo` |
| `hp-badge` | `is-tone-brand`, `is-tone-accent`, `is-tone-success`, `is-tone-warning`, `is-tone-danger`; `has-dot` adds a dot |
| `hp-callout` | `is-tone-note` (the default), `is-tone-insight`, `is-tone-caution`, `is-tone-risk` |
| `hp-tag` | `is-active` |
| `hp-input` | `has-error` |

## Block styles

Six styles put the evidence components on core blocks. Pick one in the editor, or
add its class to the block.

| Class | Editor label | Block | Look | Use it for |
|---|---|---|---|---|
| `is-style-hperkins-proof-card` | Evidence card | Group, Column | Card surface with a thick gold top rule and a small shadow. The last paragraph sits at the bottom, so cards in a row line up. | One piece of proof in a row of cards |
| `is-style-hperkins-incident-card` | Incident card | Group | Sunken-to-card gradient with a thick green left rule and a medium shadow. H3s become small gold capitals. | An investigation told in labeled steps |
| `is-style-hperkins-numbered-rule` | Numbered rule | Group | Card surface with a thin gold left rule. The H3 holds the number and the question. | One of a series of questions or rules |
| `is-style-hperkins-research-note` | Research note | Group | Cool surface with a thick blue top rule | A dated note about research |
| `is-style-hperkins-ledger` | Evidence ledger | Table | Card surface with hairline rows and small uppercase column headings. It scrolls sideways when it is too wide. | Records that share the same columns |
| `is-style-hperkins-disclosure` | Imladris disclosure | Details | Card surface with a sunken summary row and a plus or minus sign | Detail that only some readers need |

- Tables load the `longform` bundle and the disclosure loads `interactive`, so
  neither belongs on the front page or in the header or footer. The other four
  styles are in `style.css`, which loads everywhere.
- A numbered rule also needs the older class `hp-numbered-rule`, and its number
  goes in `<strong>` at the start of the H3. Together they set the number in gold,
  in its own column on wider screens. Without them it is a plain card.
- Placement Method has working examples of the numbered rule and the ledger.
- `hp-proof-card`, `hp-incident-card`, `hp-research-note` and `hp-disclosure` are
  the older classes for four of these looks, kept for page bodies already in the
  database. A few layout rules in `assets/imladris-pages.css` apply only to them.
- Buttons also have `is-style-secondary`, `is-style-ghost`, `is-style-accent` and
  `is-style-link`. `DESIGN.md` describes each look under Buttons. Use the accent
  style only when the action is clearly different from the main one.
- For a quote, use the class `hp-quote`, which gives it a gold left rule and
  italic text. The quote style `is-style-imladris` on its own adds only the
  italics, because it colors a rule that the block does not have.

## Headers and image versions

Every pattern uses the header block `Slug: hperkins-tokens/<name>`,
`Categories: hperkins`, and cache-busts image `src`s with a `filemtime` `?v=`
query arg (theme assets via `hperkins_tokens_asset_url()`, except in
`proof-product`, which builds the same argument itself; the uploads-hosted About
portrait computes its own mtime in the adapter and carries a pinned `?v=` in the
DB body — bump it by hand if the upload is ever replaced in place).

## `work-index`

The `/work/` content pattern (`work-index`) is a reusable seed/reference copy
rather than the live route owner; `verify-no-duplicate-pages.js` holds it
byte-identical to `content/page-snapshots/work.html`.

## `about-resume`

`about-resume` is a **thin adapter over the accepted snapshot**: it reads
`content/page-snapshots/about.html`, substitutes exactly the known portrait URL
with a `filemtime()`-derived URL, fails closed (emits nothing) on a
missing/empty snapshot or a substitution-count mismatch, never reads the
work-in-progress draft, and carries no About page markup of its own — so the
About body cannot acquire a third maintained copy.

Résumé links stay on the stable `/one-page-resume/` route; the adapter does not
rewrite them.

## `ai-enablement`

`ai-enablement` follows the same model as `about-resume`: it reads
`content/page-snapshots/ai-enablement.html`, re-derives exactly the six
theme-hosted Three Rings image URLs (three WebP sources, three PNG fallbacks)
through `hperkins_tokens_asset_url()`, fails closed unless each is found and
rewritten exactly once, never reads a draft, and carries no essay markup of its
own — the previous hand-maintained copy drifted behind the published essay, so
re-inserting it would have silently reverted `/ai-enablement/` to an older
draft.

`scripts/verify-ai-enablement-source.js` executes the adapter under a minimal
WordPress shim and requires byte parity with the snapshot on the accepted body
(and on a round-tripped one with another host and no `?v=`) plus empty output
for a missing, empty, unmatched, or duplicated snapshot or one whose asset
survives only in a non-native attribute such as a lazy-loader's `data-src`, so a
gate that only inspected the source could not pass while the inserter registered
an empty pattern; it also pins the snapshot's side (each asset present exactly
once as a native `src`/`srcset`, and no other theme-hosted URL).

## Other patterns with a special role

- The former full-page `job-placement-digest` pattern is retired so the
  recruiter page cannot acquire a third maintained body.
- On `/`, the theme-owned `wapuu-home-hero` pattern remains live so its asset
  URLs stay dynamic.
- `footer-colophon` is a pattern rather than markup in `parts/footer.html` for
  one reason: a template part is static HTML and cannot compute the copyright
  year, so the literal went stale every January. It is `Inserter: no` — a footer
  fragment, not something to place by hand.
