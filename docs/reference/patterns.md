# Patterns

What the files in `patterns/` are for, and the rules they share.

## Two kinds of pattern

`patterns/` holds two kinds. The **`imladris-*`** files are the reusable
**design-system components** (button, badge, tag, avatar, callout, pullquote,
input, subscribe, ring-card, icon-button); the rest are content/section patterns
(about-resume, work-index, contact, ai-enablement, proof-bar, work-entry,
evidence-first, …).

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
