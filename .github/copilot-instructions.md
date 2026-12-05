<!-- BEGIN GENERATED (web-common/agents/copilot-instructions.md -- edits here are overwritten by tools/sync-agent-config.sh) -->

# Agent instructions

This is a static site: hand-written HTML, CSS, and vanilla JS, deployed to GitHub
Pages from the `main` branch. There is no build step, no npm, no bundler, and no
framework (React, Vue, a static site generator's templating, etc.). Edit the HTML
files directly: do not introduce a build pipeline to "improve" this.

## Never change these without explicit approval

These are load-bearing. Changing them silently breaks live URLs, analytics history,
or JS that reads them by exact string:

- **URL slugs and file paths** (e.g. `en/products/metric.html`). Renaming or moving
  a page breaks bookmarks, search rankings, and inbound links from the App Store or
  other sites.
- **Anchor IDs** (`id="..."` targeted by in-page links or external deep links).
- **The Google Analytics measurement ID** (`G-XXXXXXXXXX` in the `gtag.js` snippet).
  Changing it silently orphans historical analytics data.
- **`data-*` attribute contracts** read by `assets/js/main.js` and
  `assets/js/redirect.js`, e.g. `data-languages`, `data-active-lang`,
  `data-footer-type`, `data-store` / `data-store-product`, `data-redirect-<lang>`,
  `data-theme` on `<source>` elements. These scripts parse specific attribute names
  and values; renaming or restructuring one without updating the JS (and every HTML
  file that uses it) breaks the feature with no error.

## General conventions

- No external `<script src>` beyond Google's `gtag.js`: do not add other
  third-party scripts without asking first.
- Fonts are self-hosted (`assets/fonts/*.woff2` + `@font-face` in `styles.css`), not
  loaded from Google Fonts or any other external stylesheet host. Every repo used to
  load its body font (usually Inter) from `fonts.googleapis.com`; all were migrated
  to self-hosted `@font-face` declarations in Sep 2026. Don't reintroduce an external
  font `<link>`: add a new self-hosted woff2 instead.
- When adding a page, copy an existing locale's page as the template rather than
  writing one from scratch, to keep markup structure consistent across locales.
- Copy must not read as generic AI text: follow
  `.github/instructions/copy.instructions.md` for any visitor-facing wording
  (specifics over adjectives, no filler patterns, no invented claims).
- Privacy and terms pages follow `.github/instructions/legal.instructions.md`: same
  sections and clause wording on every site, describing only what the site actually does.

<!-- END GENERATED -->

<!-- Per-repo notes go below this line. Never touched by the sync script. -->

## omega1119.github.io specifics

- Domain `gitc.digital`. Publisher Greenwood IT Consultancy Ltd. Company site for the
  consultancy and the parent of `harmonic-tools`, `nullform-audio` and `bidmetric-web`.
- Google Analytics measurement ID `G-1Y1NGET5SY`: unique to this repo, consent-gated.
- English only today (`en`). Root `index.html`, `privacy.html` and `terms.html` are
  redirect shells (`assets/js/redirect.js`, `data-redirect-en`) into `en/`; the real
  pages are `en/index.html`, `en/privacy.html`, `en/terms.html`.
- `assets/images/og-image.png` is a generated placeholder share image (brand name on
  the dark background). Replace it with a designed one when available, keeping the
  filename, so no page needs editing.
- Cache-busting: CSS and JS are referenced with a `?v=N` query string. Bump it when
  you change `styles.css` or `main.js`.

## How to build it

Rules for the code itself.

- **Skeleton first.** Get the thinnest end-to-end path running (entry point, one real input,
  one real output) before filling anything in. Stub the rest. It runs at every step, not
  only at the end.
- **Build what the task needs, the obvious way.** No option, layer, config switch or
  abstraction for a case nobody asked for. Optimise only after measuring a problem.
- **Two copies are fine, extract on the third.** The wrong abstraction costs more than a
  duplicated block.
- **Fail loudly.** No error handler that swallows the failure or returns an empty value, no
  default that hides a missing setting, no retry loop that ends in silence. Put the
  offending value in the error message.
- **Delete what your change made dead:** imports, helpers, flags, files. Leave code you did
  not touch and do not understand, and ask before removing it.
- **Names say what they do.** Parameters, flags, config keys and public functions get the
  long name: `wait_until_saved`, not `wait` (in the case style the repo already uses).
  Loop indices can stay short.
- **The human owns the architecture.** Do not change the stack, data model, public
  interface or folder layout on your own initiative. Propose it, say why, wait. Once
  agreed, record the decision where this repo records decisions: `docs/decisions/` if it
  exists, otherwise the README or the nearest docs folder. If there is none, ask.
- **Review against the checklist, not from memory.** Before reporting done, walk the diff
  through `.github/review-checklist.md`, in a fresh context or a second agent where you
  can. When a defect gets past it, add a line.

Sources for each rule are in `.github/review-checklist.md`.
