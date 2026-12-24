# AGENTS.md

HPerkins Tokens is the WordPress block theme for hperkins.blog. It is a child theme of Automattic's Assembler and carries the "Imladris" design system: parchment and evergreen colors, serif type, and status rows that pair each claim with its evidence.

This file is the one guide for AI agents and contributors. `CLAUDE.md` only imports it. Rules go here, and the detail behind them goes in `docs/reference/`.

## Where to look

Read the matching file before you change:

- **Colors, sizes, spacing or any other token:** [`DESIGN.md`](DESIGN.md), under Token Names and Size Names.
- **CSS:** [`docs/reference/css.md`](docs/reference/css.md), for what each stylesheet holds and where a new rule goes.
- **A pattern, block style or state class:** [`docs/reference/patterns.md`](docs/reference/patterns.md), which lists them all.
- **A template, or the words on a page:** [`docs/reference/templates.md`](docs/reference/templates.md), for whether the theme or the database owns each page.
- **The header or its menu:** [`docs/reference/header.md`](docs/reference/header.md).
- **The About page:** [`docs/reference/about.md`](docs/reference/about.md).
- **`functions.php`, `inc/` or a script:** [`docs/reference/functions.md`](docs/reference/functions.md).
- **Tokens, patterns, the header or the footer:** also [`docs/design-system/INDEX.md`](docs/design-system/INDEX.md), which maps the design project to this theme. It is long, so search it for the token or component you are changing.

Before you run a check, use the `verifiers` skill: [`.claude/skills/verifiers/SKILL.md`](.claude/skills/verifiers/SKILL.md). It lists every check, the environment variables each one needs and which ones change data.

## Foundation

- The theme is hand-written `theme.json` (version 3), HTML, CSS and PHP. There is no build step, `package.json` or Composer, and the scripts in `scripts/` have no npm dependencies.
- WordPress 6.6 and PHP 8.0 are the oldest supported versions.
- Look for an existing pattern, block style, template or asset before you add one.
- Assembler must be installed beside this theme. Do not edit it: it is maintained upstream and is not in this repository.
- A template this theme lacks comes from Assembler, including the default page template.
- WordPress core, the database, uploads and plugins belong to a separate installation. For local work, link or junction this repository into `wp-content/themes/hperkins-tokens`.
- Site-wide plugins and production operations belong to their own checkout.
- A push to `main` deploys the theme to hperkins.blog. It changes no text stored in the database.

## Design tokens

- `theme.json` is the source of truth for every token value. Add a new value there first, then alias it in `style.css`. Do not repeat a token's value in CSS.
- In CSS, choose a color by its role, such as `--wp--custom--text--strong`, `--wp--custom--surface--card` or `--wp--custom--border--hair`.
- In block markup, use a palette slug, such as `"textColor":"ink-900"`. Color attributes do not accept role names.
- WordPress puts a hyphen between a letter and a digit when it generates names. The slug `4xl` becomes `--wp--preset--font-size--4-xl`, and `custom.type.h1` becomes `--wp--custom--type--h-1`.
- Assembler's `theme-1` to `theme-5` colors are undefined here. Do not use them.
- `settings.custom` repeats palette colors as hex values. When a palette color changes, change every copy in `theme.json` and the list in `readme.txt` in the same edit.
- Each `settings.custom.type` value repeats a font size. Change the two together.
- Start every font family and font face name with `HPerkins `, and set `fontDisplay` to `swap` or `optional`. WordPress.com can serve remote fonts under the plain names, and those would load instead.
- The editor offers only registered colors, gradients, font sizes and spacing steps. Do not turn custom values back on.

## Visual rules

`DESIGN.md` holds the full set. Always keep these:

- Show status with a word as well as a color. Use the state classes listed in `docs/reference/patterns.md`. A made-up name gets no styling and no warning.
- A change of status may alter only the rule color, the surface tint and the filled or hollow dot. Padding, rule width and radius stay the same within a component.
- Keep all text at 12px or larger, including text in SVGs, and long copy at 15px or larger. The header's 8px Digest cue is the only exception.
- Make prominent action links at least 44px high.
- Give each page exactly one `h1`, and do not skip heading levels.

## CSS

- `style.css` loads on every page. It holds the token aliases and the shared components.
- `evidence.css`, `interactive.css` and `longform.css` in `assets/c/` are component bundles. Each one loads only when the page content uses one of its class prefixes.
- `assets/imladris-pages.css` holds page layout and all the blog styles. The front page does not load it.
- Put a rule in the sheet that owns its class. If the rule must work without a bundle class on the page, put it in `style.css`.
- Do not style the same selector in `style.css` and a bundle, and do not reorder rules inside a bundle. Both change which rule wins.
- When you split a grouped rule between two sheets, repeat its declarations in both.
- Do not use bundle classes in the header, the footer or the front page.
- Bundles load by content, not by page, so do not add an `is_page()` list.
- When a bundle's prefixes change, update `hperkins_tokens_bundle_map()` in `inc/component-styles.php` and `BUNDLES` in `scripts/lib/style-coverage.js` together.
- The editor loads the bundles before `style.css`, and the front end loads them after it. Check a component in both.

## Templates, patterns and images

- Give every new route its own template here. A route served by one of Assembler's templates may load no bundles.
- Put anything that needs PHP, such as a theme image URL or the current year, in a pattern. Templates and parts are static HTML.
- Give every pattern header a `Title`, `Slug: hperkins-tokens/<name>`, `Categories: hperkins` and a `Description`.
- Add each new pattern and block style to the lists in `docs/reference/patterns.md`. `verify-content-ownership-docs.js` fails if one is missing.
- Build theme image URLs in patterns with `hperkins_tokens_asset_url()`, so a changed file gets a new URL.
- Use the registered block styles in new markup. The matching `hp-*` classes are there for page bodies already in the database, except that a numbered rule needs both.
- Keep images in page bodies as editable `wp:image` blocks. `inc/content-images.php` adds the responsive attributes.
- Keep Query Loop IDs 10, 11 and 12 where they are, and do not reuse them. Filters in `functions.php` depend on them.
- Git ignores new files in `assets/screenshots/` unless `.gitignore` names them.

## Page content

- The database owns the text of seven pages, and `content/page-snapshots/` mirrors it. Editing a snapshot does not change the site.
- Export a snapshot only after an intended change to the live page.
- Contact and How This Was Built take their text from patterns. The heading and lead on `/essays/` are in `templates/home.html`.
- A template or part saved in the Site Editor is stored in the database and overrides the file. Look for a saved copy before you rely on a file edit.
- Write an excerpt for every post. The essay page shows it under the title, and repeats the opening words when it is missing.

## Header

- The header is the dynamic block `hperkins-tokens/council-header`. Its links come from Navigation menu 237 in the database.
- Do not edit menu 237 without a fresh, verified backup and a matching snapshot. The steps are in `docs/reference/header.md`.
- Put no status or release claim in the header. Its Work rows are names only.
- `header-controller.js` owns all header behavior. Do not add other header listeners, and keep it out of the editor.

## JavaScript

- Everything must work without JavaScript: the header, forms, ledgers and essay links. Scripts only enhance them.
- Pages can change without a reload, through WordPress's Interactivity Router. A script must set itself up again after each change.
- The ledger filter reads the words in each row and stays off if it does not recognize one. Test it after you reword a ledger.

## PHP

- Follow the WordPress coding standards: indent with tabs, sanitize input, escape output, and check nonces and capabilities for privileged actions.
- Prefix functions and hooks with `hperkins_tokens_`, and use the text domain `hperkins-tokens`.

## Design documents

- Each decision has one owner: `PRODUCT.md` for purpose and users, `theme.json` for token values, `DESIGN.md` for visual rules and `docs/design-system/INDEX.md` for the mapping to the design project. When two disagree, fix the owner first.
- `.impeccable/design.json` is generated. Never edit it by hand. Regenerate it with `$impeccable document` after an approved change to `DESIGN.md` or a token.
- `DESIGN.md` has eight fixed H2 headings. Add new sections under them as H3s.
- Run Impeccable context once per session, not before every edit. Run `$impeccable init` only when product truth changes, and write a per-surface brief only when work on that route begins.
- `.impeccable/config.json` is shared. It turns on the design hook and makes it scan `.php` templates. `.impeccable/config.local.json` records consent on one machine and must stay ignored by git.
- `docs/design-system/` documents a claude.ai/design project. Its React components, bundle and fonts are for reference and do not run in this theme. Record deliberate differences in `INDEX.md`.
- `.design-pull/` is a disposable copy of that project, ignored by git. Refresh it with `/design-pull` and the project URL in `INDEX.md`.
- Describe only accessibility behavior that the checks verify. None of these files certify WCAG compliance.
- Run `node scripts/verify-impeccable-artifacts.js` after you change any of them.

## Before you finish

- Run the checks that cover your change, and `git diff --check`. Name every test file when you use `node --test`, because passing a folder is unreliable on Windows.
- When `style.css` or `theme.json` changes, raise `Version:` in `style.css`, match it in `readme.txt` and add a changelog entry.
- Leave the release lines in `README.md` alone until a release. Checks read them as the last released version and commit.
- When you change something a reference file describes, update that file in the same commit.
- Run `verify-subscribe-endpoint.js` only against a disposable local site. It changes options and then restores them.
- Write commit subjects in the imperative, and list the exact checks you ran in pull requests.
- Never commit `wp-config.php`, credentials, databases or database dumps, uploads, generated Studio state, or local file paths outside documentation examples.
