# The About page

How the About page's script, layout and checks work. The page body itself lives
in the database; see [Where the body lives](#where-the-body-lives).

## The controller

`assets/js/about-resume.js` is the sixth deferred frontend controller. It is
globally enqueued so it survives Interactivity Router document swaps, but
self-declines unless `.hp-about-resume-v3` exists.

It progressively upgrades the 34-term evidence filter with stable per-ledger
partitioning, relocates the same navigation into the desktop hero contents plate
and the same skills index into the dedicated desktop filter rail, manages the
earlier-role disclosure, tracks the active section, drives the hero's proof
timeline (see below), and prepares the print layout — canonical order, every
role and every fold open — around native printing.

Page-specific presentation remains in `assets/imladris-pages.css`.

## Hero and proof timeline

The hero is a letterhead (2026-09-06 handoff, `templates/about/About.dc.html` in
the Imladris design project): identity, an aside holding three icon channel
pills and the `__contents-host` the contents card lands in from 64rem, then
positioning, availability, and **one** CTA — *Download résumé (PDF)*; the design
retired *Get in touch* because the channel pills beside the name and the closing
panel both already reach Contact.

Under it the **proof timeline**, five facts on one spine in the record's order
(2012 → Credential → merged upstream → public projects → Aug 2026). The body
ships each step as a paragraph label plus an open fold (claim + where to check
it), so it reads complete without JS; the controller turns the labels into
buttons, collapses every fold but the current one, and builds the reading pane
(`__panel`, `data-at="<step>/<count>"` → the CSS anchor map) for 782px and up.

The horizontal spine and the fold hiding are gated on `.is-enhanced` (via
`:where()`, so the print-mode overrides keep winning): without JavaScript every
width keeps the stacked register with all five folds open, which
`verify-about-page-rendered.js` loads with scripts disabled to prove.

The latest selection always supersedes a pending CSS-timed swap, including a
return to the lit step. Clock: 60ms boot tick from an unlit first paint, a 1.8s
`is-intro` stagger cleared by the first selection, 140ms pane cross-fade read
from computed CSS, with immediate selection under reduced motion. Arrow keys,
Home, and End move between steps.

The contents card's "Print view" row retired with this hero; the in-page print
toolbar still exists in the controller but no longer has a visible entry —
native print (Ctrl/Cmd+P) still gets the prepared layout.

The kicker stays gold-800 rather than the handoff's gold-700 for the 12px AA
floor.

## The 2026-09-06 fidelity pass

The 2026-09-06 fidelity pass (audited against the live
`templates/about/About.dc.html`, not the dated export) closed the rest of the
template below the hero. The parts worth knowing before editing:

### The filter demotes; it never dims

Picking a term pulls the citing rows to the top of each ledger and sets the rest
under a generated *Not cited by \<term\>* line **at full opacity** — the retired
0.34 dim is gone from the controller, the sheet and the gates.

A citing row takes the gold wash (`gold-500` at 7% over the card — mixing from
`gold-100` made it invisible), the docked chip and the row-wide 2px underline;
none of it touches the status rule or word.

Rows travel by FLIP measured **document-relative** and released by a forced
reflow plus a timer, never rAF: a viewport-relative measurement turns a
scroll-anchor adjustment into a 460ms slide that never happened.

### Two readouts, one node

The controller moves the single `.hp-about-skill-index` between the section and
the rail, so the readout string is chosen by placement: `formatReadout` inline,
`formatRailReadout` in the rail (13–15rem of 12px mono is about thirty
characters a line). `applyFilter` must consult the placement or the next click
overwrites the rail string.

In rail mode section 03 also becomes *Credentials · Education* and its intro
says where the index went.

### Mobile navigation and evidence destinations

Below 64rem the same navigation sits before the hero as a sticky, labeled
disclosure with five native anchors. Selecting a skill retains focus and adds
counted links to each matching ledger; each ledger offers a return to the
selected filter. Resize, print, disposal, and cached remounts preserve the
single navigation and skill index.

At 600px and below the five showcase records use one text-led column, with all
summaries visible. About footer links and timeline evidence links have at least
44px touch areas.

### Optional inline Reader Chat

On mobile the contact section gains a launcher only when the real Jetpack widget
is mounted. The upstream widget renders in an `.agents-manager-chat` portal
outside `#jetpack-reader-chat`; its `data-slot` controls remain authoritative.
The adapter forwards launch, focuses the chat input, restores focus on close,
and hides only the collapsed floating shell while the replacement exists.

Without the widget, ordinary contact actions remain. Disposal removes the proxy
and restores the native launcher.

### The numbered spine

Every section carries a `.hp-about-section__number` paragraph with an
`aria-hidden` span around the ordinal. Keep that attribute on the inner span:
`core/paragraph` cannot serialize it on the outer paragraph and migrates that
markup into nested paragraphs.

Below 782px the numeral is a row with a trailing hairline; above it outdents
into a 3rem column. `.hp-about-contact` is excluded from that grid — it is the
one section that is also a plate, and in the design the numeral sits beside the
plate, not inside its border.

### Showcase imagery follows the selected template variant

Above 600px, `has-backdrop-visuals` puts the card artwork behind text with the
parchment wash, and `is-mark` contains a mark in the right half.

The mobile candidate removes DJ Lee's missing-screenshot placeholder; the
accepted snapshot still contains it until publication.

The original Tableau PNG remains as provenance, with WebP delivery derivatives;
HPerkins Tokens retains the optimized wizard Wapuu. `inc/content-images.php`
supplies responsive candidates and `verify-performance-assets.js` owns their
budgets. Backdrop candidates cover the full card up to 32rem. On phones the
artwork is hidden and all descriptions remain readable.

### Deliberate deltas beyond the kicker

Section eyebrows take the handoff's Marcellus 13px/0.14em face but keep
**gold-800**: at 13px the design's gold-700 is 3.7:1 on parchment and the 18px
large-text exemption is nowhere near. The portrait keeps
`clamp(4rem, 17vw, 5rem)` rather than the design's flat 80px, as the handoff
itself instructs.

### The contracts are phase-aware

`verifyAboutV3Body` reads `usesFidelityPass` from `hp-about-section__number`
(and asserts the spine never ships without the letterhead), so older bodies and
the promoted letterhead both verify; `ABOUT_V3_FIDELITY_WORD_RANGE` sits beside
`ABOUT_V3_WORD_RANGE` because the design's three earlier-role bullets — which
the earlier live page did not carry — add about fifty-five visible words.

Navigation CSS supports both the accepted sibling ordinals and the candidate's
ordinals inside links; the rendered verifier exercises both structures at every
checked width because shipping a stylesheet does not promote a database body.

## Focused checks

    node --test scripts/lib/about-resume-style.test.js scripts/lib/about-resume.test.js
    node scripts/verify-about-page-source.js
    node scripts/verify-about-page-rendered.js --source-only
    node scripts/verify-prominent-actions.js --source-only
    node scripts/verify-resume-route.js --source-only

## Where the body lives

Page 6 owns the About body. The letterhead, timeline, numbered evidence layout
and backdrop showcase were published on 2026-09-07 in 0.3.62; the obsolete saved
44rem template override was removed. `content/page-snapshots/about.html` is its
verified accepted mirror.

The approved 2026-09-20 mobile candidate in `content/page-drafts/about.html` is
applied locally and awaits separate production publication; use `--drafts` for
candidate checks. Future edits still start in that one draft.

Gutenberg className values containing double-hyphen classes use WordPress's
canonical `\u002d\u002d` JSON spelling inside block comments; the rendered HTML
class attributes keep their literal `--` spelling.
