# The Council header

How the site header is built, where its menu comes from, and what to leave
alone.

## Rendering

`parts/header.html` retains the `.hp-site-header` wrapper and renders the
`hperkins-tokens/council-header` dynamic block; `[hperkins_council_header]` is
the legacy adapter. `inc/council-header.php` owns the server markup, the safe
fallback, and the current Work evidence data.

Menu post **237** is DB-owned input to that renderer; its core Navigation markup
is **not** rendered directly.

The exact data IA is Work (`hp-nav-work`), Writing (`hp-nav-writing`) with AI
Enablement (`hp-nav-ai`), Essays (`hp-nav-essays`), and Job Placement Digest
(`hp-nav-digest`), About, Search (`hp-drawer-search`), and Subscribe
(`hp-nav-subscribe`).

Because there is no published `/writing/` route, the mobile drawer deliberately
exposes Work, Essays, AI Enablement, About, Job Placement Digest, Search, and
Subscribe as reachable rows; Contact remains a labelled footer route.

## Current-page state

The renderer also **says where the visitor is** (`aria-current="page"` on all
ten destinations, `is-current` on the Work and Writing items for any descendant
route) — the retired core Navigation block gave this for free, so dropping it
was a regression.

About, a plain link that never takes `is-current`, draws the same gold rule from
its own `aria-current`.

## Menu 237 or the fallback

The root carries **`data-hp-header-source="navigation|fallback"`**: the
fallback's labels and URLs are byte-identical to the DB model, so without that
attribute a silent detach from menu 237 passes every rendered assertion.
`verify-header.js` requires `navigation`.

## Changing menu 237

The portable source copy is `content/nav-snapshots/nav-237.html` (the recut
*target*). Refresh it with `node scripts/export-navigation-snapshot.js`, verify
it with `node scripts/verify-content-ownership.js`, and use only the
hash-guarded `node scripts/apply-council-navigation.js` for the approved recut.
Never hand-edit the live record without a fresh verified backup and snapshot
parity.

Menu 237 has guarded production baselines and a separate current target.
`content/nav-snapshots/nav-237.production.html` is the byte-exact pre-recut
backup captured 2026-07-20.
`content/nav-snapshots/nav-237.production-2026-08-27.html` is production after
an editor save dropped the trailing Subscribe link, read 2026-10-07; 0.3.36
records the first such loss. `content/nav-snapshots/nav-237.html` is the
portable current target consumed by the deployed Condensed Council renderer.

The renderer validates the menu all or nothing, so one missing link sends every
page to the fallback model.

`apply-council-navigation.js` accepts only those pinned states, each hash
derived from its backup by the contract test, or the already-current target. Do
not use it as a generic navigation editor or rerun it against an unverified
third state; record and pin a new state first.

## Interaction

`assets/js/header-controller.js` owns the mutually exclusive
`closed|work|writing|search|drawer` state, disclosure keyboard/pointer behavior,
focus restoration, breakpoint settlement, tab-out closing, the drawer's closing
fold, the `/` search shortcut, the masthead lift, and Interactivity Router
history cleanup. Do not add competing header listeners.

Every opening — click, ArrowDown, hover, `/` — goes through `open()`, which
records how the panel opened in `openedBy` (`hover|click|key`): only a hover
opening closes when the pointer leaves, and a click on a hover-opened panel pins
it instead of shutting it.

Hover reacts to `pointerType === 'mouse'` alone — a touch-screen laptop's
trackpad satisfies the fine-pointer query, so a tap's `pointerover` would open a
panel its own click then shut.

**Focus ownership is the subtle part:** hover never switches away from a panel
that holds focus, and never replaces open search; the hover close stands down
only while focus is inside *that* panel; Escape returns focus to the open
panel's own trigger, and only when focus was inside the panel; and a chosen
drawer link rescues focus only when it was stranded, because `router-scroll.js`
may already have focused a hash target across the same commit window.

Every drawer close — Escape, an outside click, the trigger, focus leaving, a
chosen link — goes through `closeDrawer()`, which folds the drawer
(`.is-hp-closing`, timed from its computed animation duration) before hiding it.
Repeated dismissals during the fold are ignored; clicking the drawer toggle
reverses the close through `open()`, which cancels its timer and chosen-link
echo.

`settle()` cancels the fold and closes the drawer immediately, so a same-page
fragment link or a router commit inside the 140ms fold closes it without the
rescue.

`/` opens search (the drawer and its field below 782px) unless focus is in a
text field or an `aria-modal` dialog such as the Jetpack overlay, a modifier is
held, or an IME is composing. It is a single-character shortcut with no off
switch, a known WCAG 2.1.4 gap recorded in `docs/design-system/INDEX.md`.

The lift is a passive, frame-throttled `window` scroll listener: the window is
the scroller (`router-scroll.js` resets it with `window.scrollTo`), and an
IntersectionObserver sentinel would be destroyed by every router body swap.

`settle()` resets `state` and `openedBy` directly, since `applyState()` returns
early when the router has detached the header, and each settle pass re-applies
`.is-hp-lifted`, because the router swaps in a fresh header.

`scripts/verify-header.js` owns source, geometry, behavior, focus,
reduced-motion, route-settlement, and screenshot checks.

## Sticky bar

The sticky frosted bar is on the **`header.wp-block-template-part` wrapper**,
not `.hp-site-header`. Moving `position:sticky` back onto `.hp-site-header`
silently breaks the stick (its parent is the page-height scroller).

The lift is the other way round: `.is-hp-lifted` goes on `.hp-site-header`, the
group that owns the hairline, which then gives way to the `md` shadow.

## Editor adapter

The Council header's native block adapter lives in `blocks/council-header/`
and `inc/council-header-block.php`. It uses Block API 3, a PHP render callback,
and a hand-authored editor script with explicit dependencies; no build step.
The inert editor preview has local panel selection, scoped IDs, measured canvas
height, and neutral current-page state. Preview attributes are supplied only to
the REST renderer and ignored on public requests. Keep the site's global header
controller out of the editor. Existing dedicated `[hperkins_council_header]`
blocks can transform to the native block, and legacy rendering stays supported.
Saved template-part overrides must be inspected and migrated explicitly.

## No status in the header

The Council header carries **no status at all**: since the 2026-09-26
design-system ruling its Work panel rows are names only. A release claim belongs
in the ledgers, where the content-integrity gates check it; a navigation menu is
where a stale status goes unnoticed. `verify-header.js` asserts that each row's
whole text is its name, with nothing beside it, and that padding, radius, border
and min-height stay identical across rows.

## Exemption from the 12px text floor

One Council header value sits **below the site-wide 12px text floor**,
deliberately: `.hp-council-digest-cue` at 8px — uppercase mono, gold-800 on a
gold-200 chip, and `aria-hidden`, because the Digest row it points to carries
the same word at full size. It preserves the density of the Condensed Council
design handoff.

Until the 2026-09-26 hand-off there were three: the Work rows' status line is
gone, and the Work panel eyebrow now sets at the 12px `2xs` preset, the size
"View all work" uses beside it.

The mobile `.hp-council-drawer__legend` is intentionally outside the exemption
at the 13px `xs` functional-text token. `verify-typography.js` does not see
these labels at load, because they live inside `[data-hp-header-panel][hidden]`,
so `verify-header.js` pins the 8px cue, the 12px eyebrow and the drawer legend's
13px token inside its opened-panel and opened-drawer passes. Change a value
there and the verifier fails: the exception stays a decision rather than drift.
Do not add new sub-floor values without pinning them the same way.
