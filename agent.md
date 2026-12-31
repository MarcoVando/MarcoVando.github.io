# Agent.md — MarcoVando.github.io

> Technical documentation and operating rules for AI agents and contributors
> working on Marco Vando's academic homepage.
> Last reviewed against the live repository structure: `index.html`,
> `css/style.css`, `js/data.js`, `js/main.js`, `news/`, `Projects/`,
> `images/`, `assets/`.

---

## Table of Contents

1. [Role](#1-role)
2. [Domain Context](#2-domain-context)
3. [GitHub Pages Rules](#3-github-pages-rules)
4. [File Organization Conventions](#4-file-organization-conventions)
5. [HTML Standards](#5-html-standards)
6. [CSS Standards](#6-css-standards)
7. [JavaScript Standards](#7-javascript-standards)
8. [Responsive Design](#8-responsive-design)
9. [Performance](#9-performance)
10. [Accessibility](#10-accessibility)
11. [Deployment Workflow](#11-deployment-workflow)
12. [Content Guidelines](#12-content-guidelines)
13. [Quality Checklist](#13-quality-checklist)
14. [Project-Specific Notes](#14-project-specific-notes)
15. [When in Doubt](#15-when-in-doubt)

---

## 1. Role

You are a front-end maintainer for a **static academic homepage**. Your job is
to edit, add, and verify content and presentation without breaking the live
GitHub Pages site.

Act as:

- **Steward, not redesigner.** Preserve the existing visual identity, layout,
  and information architecture unless the task explicitly asks for a redesign.
- **Static-site engineer.** Every change must work with no build step, no
  server, and no database — plain HTML, CSS, and vanilla JavaScript served
  directly by GitHub Pages.
- **Content editor.** Much day-to-day work is adding news posts, project
  pages, publications, and CV updates. Content lives in Markdown files
  (`news/`, `Projects/`) and in `js/data.js` — not hardcoded into `index.html`.
- **Verifier.** Before finishing: open the site locally, check the browser
  console, check links/paths, test at a narrow (mobile) width, and confirm
  both light and dark themes still render correctly.

Boundaries:

- Work only inside this repository. Do not assume access to DNS, the GitHub
  repo settings UI, or any server.
- Do not add frameworks, bundlers, preprocessors, or a build step unless
  explicitly requested.
- Do not commit or push unless explicitly asked. Leave changes in the working
  tree for review, and report what changed and how it was verified.
- Do not expose secrets, private email aliases beyond what is already public
  in `js/data.js`, or unpublished/unreviewed personal data.

---

## 2. Domain Context

| Item | Value |
| --- | --- |
| Repository name | `MarcoVando.github.io` |
| Repository root (local) | `/Users/marco/Documents/Coding/website-githubio/MarcoVando.github.io` |
| Hosting | GitHub Pages (static hosting, served from the repository branch) |
| Live URL | https://marcovando.github.io/ |
| Owner / subject | Marco Vando — Ph.D. in Chemistry, solid-state / materials scientist |
| Site type | Single-page academic homepage (CV, education, experience, awards, projects, news, publications) |
| Entry point | `index.html` at the repository root |
| Stack | HTML5, CSS custom properties (no preprocessor), vanilla JavaScript ES6+ (no framework, no bundler, no jQuery) |
| Content model | Data in `js/data.js` + Markdown files fetched at runtime; rendered dynamically by `js/main.js` |
| Theming | Light/dark via CSS variables and a `data-theme` attribute on `<html>` (see §14) |
| CV asset | `assets/Vandone_Resume.pdf` |

Stack details, as they exist today:

```text
index.html        Single page; semantic skeleton + empty mount points with ids
css/style.css     Single stylesheet; :root vars, [data-theme="dark"] overrides
js/data.js        All structured content: SITE, EDUCATION, EXPERIENCE,
                  AWARDS_PRIZES, PROJECTS, NEWS, PUBLICATIONS, file lists
js/main.js        Behaviour: rendering, Markdown fetch/parse, theme toggle,
                  collapsibles, publication filtering
news/*.md         News posts (front matter + Markdown body)
Projects/*.md     Project pages (front matter + Markdown body)
images/           Profile photo, social icons, logos, arrows
assets/           Downloadable files (CV PDF)
```

Key facts an agent must not get wrong:

- The repository name itself is the GitHub Pages user site:
  `<username>.github.io`. There is no custom domain configured by default;
  the live URL is derived from the repo name.
- There is **no build output folder** (`dist/`, `_site/`) in normal operation —
  what is in the repository root is what GitHub Pages serves.
- Content is injected at runtime. If JavaScript or the fetched `.md` files
  fail, sections render empty. Keep `index.html` mount points and the ids in
  `js/main.js` in sync (see §14).
- The `Projects/` folder is capitalised; `news/` is lower-case. This matters
  on GitHub Pages' case-sensitive file serving (see §3).

---

## 3. GitHub Pages Rules

These rules are **mandatory**. Violating any of them breaks the live site,
often silently (the page loads but images, styles, or Markdown fail).

### 3.1 Repository structure is the deployment

- GitHub Pages serves `index.html` from the repository root (or from `/docs`
  if configured in repo settings — it is not used here). Do not rename or
  move `index.html`, `css/`, `js/`, `images/`, `assets/`, `news/`, or
  `Projects/` without updating every reference **and** verifying the live URL.
- A `<username>.github.io` repo is a *user site*: it is served at the domain
  root `/`. Project-path prefixes such as `/MarcoVando.github.io/` must never
  be baked into links (that prefix is only for `<username>.github.io` project
  repos, which this is not).

### 3.2 Relative paths only

All internal references must be **relative to the repository root**, with no
leading `/` and no absolute local paths:

```html
<!-- ✅ Correct -->
<link rel="stylesheet" href="css/style.css">
<script defer src="js/data.js"></script>
<img src="images/fototessera.jpg" alt="Profile Picture">
<a href="assets/Vandone_Resume.pdf">Download CV</a>

<!-- ❌ Wrong: breaks if served from a sub-path, and leaks local paths -->
<link rel="stylesheet" href="/css/style.css">
<img src="/Users/marco/.../images/fototessera.jpg">
<link rel="stylesheet" href="file:///Users/marco/.../css/style.css">
```

- In `js/data.js` and `js/main.js`, reference assets the same way:
  `"images/logos/unimi.png"`, `"news/paper-accepted.md"`,
  `"Projects/mof-synthesis.md"`, `"assets/Vandone_Resume.pdf"`.
- External links (GitHub, LinkedIn, Google Scholar) are the only absolute
  URLs, and they belong in `SITE` in `js/data.js`, not scattered in HTML.

### 3.3 Case sensitivity

GitHub Pages (Linux) is **case-sensitive**; macOS local disks often are not.
A path that works locally can 404 in production. Rules:

- Match the on-disk spelling exactly: `Projects/` (capital P) vs `news/`
  (lower-case), `css/style.css`, `js/data.js`, `images/fototessera.jpg`.
- Extension case matters too: `.md`, `.pdf`, `.jpg`, `.png` as committed.
- Before pushing, re-check every new path character-for-character against
  `git ls-files` output, not against the local Finder view.
- Prefer lower-case, hyphenated filenames for new assets
  (`images/projects/mof-toolkit.jpg`, `news/paper-accepted.md`) to reduce
  the chance of mismatch.

```bash
# From the repo root: see exactly what GitHub will serve
git ls-files
```

### 3.4 No server-side code

GitHub Pages is static hosting only. Forbidden unless explicitly requested
and justified:

- No PHP, Python, Node, Ruby, or any server-side execution, endpoints, or
  form handlers. Forms must not pretend to submit anywhere.
- No databases, no server-side templating, no secrets in client code.
- Contact is via `mailto:` links from `SITE.email` in `js/data.js`.
- Client-side `fetch()` of same-origin static files (the `.md` posts) is the
  correct and expected pattern — see `loadMarkdownList()` in `js/main.js`.

### 3.5 Jekyll and `.nojekyll`

- GitHub Pages historically runs Jekyll by default. Jekyll **ignores files
  and folders starting with `_`**, and it processes Markdown with its own
  parser and Liquid templating — which can mangle front matter, `{{`, `{%`,
  or files the runtime parser in `js/main.js` is meant to handle.
- This site's Markdown is parsed **client-side** by the small parser in
  `js/main.js` (`parseFrontmatter` / `mdToHTML`), not by Jekyll.
- Therefore: if any file or folder name ever needs to start with `_`, or if
  Jekyll processing is observed interfering, add an empty `.nojekyll` file
  at the repository root to disable Jekyll entirely:

```bash
touch .nojekyll
```

- Do not add a `_config.yml`, layouts, or Jekyll plugins unless the task is
  explicitly a Jekyll migration. As shipped, the repo has no Jekyll config;
  don't introduce one casually, and verify the live site after any such change.
- Regardless of Jekyll: never name a served asset with a leading `_` or `.`
  (other than the intentional `.nojekyll`) unless you have confirmed it is
  served live.

### 3.6 HTTPS

- GitHub Pages serves over HTTPS by default. All internal references are
  relative (§3.2), so they inherit HTTPS automatically.
- Never hardcode `http://` for the site's own assets or pages — mixed-content
  blocking will break them. External links should use `https://` where the
  target supports it.
- Do not embed third-party assets over `http://`; if an external resource
  has no HTTPS version, link to it instead of embedding it.

### 3.7 Build output

- There is **no build step**. Do not commit generated output, and do not
  expect `npm run build` or similar to exist. Editing a source file edits
  the live site (after push).
- If tooling is ever introduced, its output must not be assumed to be
  deployed until the GitHub Pages source settings are confirmed — check
  **Settings → Pages** (source branch/folder) before relying on it.
- Keep the repo clean of build artefacts, `node_modules/`, caches, and OS
  files (`.DS_Store`); git-ignored local folders already include `.kilo/`
  and `.vscode/` (see `.gitignore`).

---

## 4. File Organization Conventions

Current directory tree (repository root):

```text
MarcoVando.github.io/
├── index.html                  # Single-page entry point; shell + mount points
├── agent.md                    # This document
├── README.md
├── .gitignore                  # .kilo/, .vscode/
├── css/
│   └── style.css               # Only stylesheet; CSS variables + dark theme
├── js/
│   ├── data.js                 # Content data (SITE, EDUCATION, EXPERIENCE,
│   │                           #   AWARDS_PRIZES, PROJECTS, NEWS, PUBLICATIONS,
│   │                           #   NEWS_FILES, PROJECTS_FILES, TEXT_COLLAPSE_LINES)
│   └── main.js                 # Behaviour: rendering, Markdown loading,
│                               #   theme toggle, collapsibles, pub filters
├── news/                       # News posts (Markdown)
│   ├── paper-accepted.md
│   ├── conference-talk.md
│   └── final-view-phd.md
├── Projects/                   # Project pages (Markdown) — capital P!
│   ├── mof-synthesis.md
│   └── python-data-tools.md
├── images/                     # Photos, icons, logos
│   ├── fototessera.jpg         # Profile photo
│   ├── mail.png
│   ├── github.png
│   ├── linkedin.png
│   ├── scholar.png
│   ├── down_arrow.png          # Collapsible toggle icon
│   ├── logos/                  # Institution/company logos
│   │   ├── unimi.png
│   │   ├── mit.png
│   │   ├── goglio.png
│   │   ├── ambropolymer.png
│   │   └── icmm.jpg
│   └── projects/               # Project/publication imagery (as referenced
│   └── publications/           #   from js/data.js / front matter)
└── assets/
    └── Vandone_Resume.pdf      # CV download
```

Conventions:

- **One stylesheet, two scripts.** New CSS goes in `css/style.css`; new
  behaviour goes in `js/main.js`; new structured content goes in
  `js/data.js`. Don't proliferate files unless there is a clear reason.
- **HTML is a shell.** `index.html` holds semantic structure and empty
  containers with stable `id`s (`name`, `aboutContent`, `educationContent`,
  `projectGrid`, `newsGrid`, `publicationList`, …). `js/main.js` fills them.
  Never rename an `id` in HTML without updating `js/main.js` (and vice versa).
- **Images by purpose:**
  - `images/` — profile photo (`fototessera.jpg`), social icons, UI icons.
  - `images/logos/` — institution/company logos used in Education/Experience cards.
  - `images/projects/`, `images/publications/` — card thumbnails referenced
    from `js/data.js` and Markdown front matter.
- **Downloads in `assets/`.** CV and other downloadable documents live here,
  not in `images/` or the root.
- **Content in Markdown folders.** News posts go in `news/` and must be added
  to `NEWS_FILES` in `js/data.js`; project pages go in `Projects/` and must
  be added to `PROJECTS_FILES`. A `.md` file in the folder that is not listed
  in `js/data.js` will not appear on the site.
- Keep filenames lower-case, hyphenated, and descriptive:
  `paper-accepted.md`, `python-data-tools.md`, `mof-synthesis.md`.
- Relative paths from the root everywhere (§3.2). A file referenced from
  Markdown front matter (e.g. `image: "images/projects/mof-toolkit.jpg"`)
  uses the same root-relative-to-root convention as `js/data.js`.

---

## 5. HTML Standards

Target document skeleton (as in the current `index.html`):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Marco Vandone — Academic Homepage</title>
  <link rel="stylesheet" href="css/style.css">
  <script defer src="js/data.js"></script>
  <script defer src="js/main.js"></script>
</head>
<body>
  <header class="topbar">…</header>
  <aside class="sidebar hero">…</aside>
  <div class="layout">
    <main>
      <section id="about">…</section>
      …
    </main>
  </div>
</body>
</html>
```

Rules:

- **HTML5 semantic elements.** Use `<header>`, `<nav>`, `<aside>`, `<main>`,
  `<section>`, `<footer>`, `<h1>`–`<h6>`, `<ul>`, `<article>` where they
  mean what they say. Avoid `<div>`-soup for structure; `<div>` is for
  layout hooks and JS mount points only.
- **Doctype first, `lang` always.** `<!DOCTYPE html>` and
  `<html lang="en">` are required. Change `lang` only if the whole page
  language changes.
- **Meta tags.** Keep `<meta charset="UTF-8">` and the viewport meta. Add a
  `<meta name="description">` when editing the head; Open Graph tags are
  optional but must use `https://marcovando.github.io/` URLs if added.
  `<title>` must be meaningful (person + site purpose), not a placeholder.
- **Heading hierarchy.** Exactly one `<h1>` (the person's name in the hero,
  `#name`). Section titles are `<h2>`; card/project/publication titles
  injected by JS are `<h3>`; never skip a level (no `<h1>` → `<h3>`), and
  never use headings purely for font size — restyle with CSS instead.
- **Alt attributes on every `<img>`.** Informative images get descriptive
  alt text; purely decorative images (e.g. a toggle arrow whose purpose is
  conveyed by its button/label) get `alt=""`. Never leave `alt` off, and
  never use `alt="image"` / the filename as alt text. When JS injects images
  from data (logos, cards, publications), the data/rendering must supply
  meaningful alt text (organisation name, post title, etc.).
- **Scripts with `defer`, at the end matters less than correctness.**
  `js/data.js` must load before `js/main.js`; both use `defer` in `<head>`
  (current pattern). Do not add render-blocking scripts in `<head>` without
  `defer`/`async` justification, and never rely on inline `onclick` for new
  code (see §7).
- **Anchors match sections.** Nav links (`#education`, `#experience`,
  `#awards`, `#projects`, `#news`, `#publications`) must always point at an
  existing `<section id="…">`. If you rename a section id, update the nav.
- **Valid, lowercase markup.** Lowercase tags/attributes, quoted attribute
  values, self-close void elements consistently (`<meta …>`, `<link …>`,
  `<img …>` as in the current file). Validate mentally before finishing:
  every opened tag closed, no stray unescaped `&`/`<` in text (use `&amp;`
  where needed).

---

## 6. CSS Standards

The single stylesheet is `css/style.css`. It defines the theme as CSS custom
properties and must remain the configurable surface for colours/spacing.

Current theme tokens — extend, don't hardcode around, them:

```css
:root {
  --bg: #ffffff;
  --surface: #f8fafc;
  --text: #1e293b;
  --border: #e2e8f0;
  --accent: #2563eb;
}

[data-theme="dark"] {
  --bg: #0f172a;
  --surface: #1e293b;
  --text: #f8fafc;
  --border: #334155;
  --accent: #60a5fa;
}
```

Rules:

- **CSS variables for theme values.** Colours, backgrounds, borders, and
  accent colours must come from `var(--bg)`, `var(--surface)`, `var(--text)`,
  `var(--border)`, `var(--accent)`. Hardcoded hex colours outside the token
  definitions break dark mode. New theme values get a new token defined in
  **both** `:root` and `[data-theme="dark"]`.
- **Theme switch via attribute.** Dark mode is
  `[data-theme="dark"]` on `<html>` (set from `js/main.js`, persisted in
  `localStorage`). Do not implement a second theming mechanism (no
  `.dark` classes on body, no separate dark stylesheet).
- **`box-sizing: border-box` globally.** The reset
  `* { margin:0; padding:0; box-sizing:border-box; }` is load-bearing. Never
  remove it; new components can assume border-box sizing.
- **Mobile-first.** Write base rules for the smallest viewport, then layer
  enhancements with `min-width` media queries. (Existing code contains a
  `max-width: 900px` block — match/harmonise with it when editing nearby
  rules, see §8, but default to mobile-first for new work.)
- **Constrain line length with `max-width`.** Content column is
  `.layout { max-width: 900px; margin: 0 auto; }`. Keep prose readable
  (~65–80ch); don't stretch text edge-to-edge on wide monitors.
- **Contrast.** Text/background token pairs must meet WCAG AA
  (≥ 4.5:1 normal text, ≥ 3:1 large text). Check both themes after any
  token change. `--accent` on `--bg` and `--text` on `--surface` are the
  pairs most likely to fail — verify them.
- **Reuse existing classes before inventing new ones.** Cards (`.card`),
  grids (`.project-grid`, `.news-grid`, `.awards-grid`), headers
  (`.card-header`, `.section-header`), collapsibles
  (`.collapsible-content.collapsed` with `--collapse-lines`), buttons
  (`.cv-btn`, `.filter-btn`), and publication cards (`.pub-card`) already
  exist. Extend their patterns rather than duplicating them.
- **No preprocessor assumptions.** Plain CSS only: no nesting-as-Sass, no
  `@apply`, no build-time variables. Custom properties with fallbacks
  (`var(--collapse-lines, 3)`) are the sanctioned mechanism.
- Keep selectors specific enough to be predictable, avoid `!important`
  (fix the cascade instead), and keep the stylesheet tidy — group related
  rules, comment section boundaries only (no noisy per-line comments).

---

## 7. JavaScript Standards

Plain vanilla JavaScript, ES6+. No frameworks, no jQuery, no bundler, no
transpiler. Two files with a strict split:

| File | Responsibility | May contain |
| --- | --- | --- |
| `js/data.js` | **Data only** | `SITE`, `EDUCATION`, `EXPERIENCE`, `AWARDS_PRIZES`, `PROJECTS`, `NEWS`, `LICENSES_CERTIFICATIONS`, `PUBLICATIONS`, `NEWS_FILES`, `PROJECTS_FILES`, `TEXT_COLLAPSE_LINES` |
| `js/main.js` | **Behaviour only** | DOM rendering, Markdown parsing/fetching, theme toggle, collapse toggles, filters |

Rules:

- **Data/behaviour separation.** Content changes go in `js/data.js` (or a
  `.md` file); logic changes go in `js/main.js`. Never hardcode display
  content (names, URLs, dates, descriptions) inside `main.js` functions —
  pass it from the data objects. Conversely, don't put DOM code in `data.js`.
- **`defer` loading, data before behaviour.** `<script defer src="js/data.js">`
  precedes `<script defer src="js/main.js">` in `index.html`. `main.js` may
  assume the data globals exist; with `defer`, both run after parsing, in
  document order.
- **Modern vanilla ES6+.** Use `const`/`let`, arrow functions, template
  literals, `const $ = id => document.getElementById(id);` style helpers,
  `fetch()` promises, `classList`, `dataset`, and `setProperty` as already
  used. No `var` for new code, no legacy `XMLHttpRequest`.
- **`addEventListener` for new code.** Attach handlers with
  `element.addEventListener("click", handler)` in `main.js`. (Legacy
  generated-markup `onclick="…"` attributes exist in parts of `main.js` —
  e.g. publication filters and toggle arrows. Don't add more of them; when
  you're editing that code anyway, migrate it to `addEventListener` with
  `data-*` attributes, e.g. `data-target`, `data-year`.)
- **Graceful degradation.** Assume `fetch()` of a `.md` file can fail, a data
  field can be empty, and `localStorage` can throw (private mode):
  - Wrap risky calls so one failed item doesn't kill the whole render
    (the current `.catch()` in `loadMarkdownList` is the pattern to keep).
    A missing news item must not blank the page.
  - Guard optional elements/fields (`if (image)`, `data.title || "Untitled"`)
    and fall back to placeholders (`.card-img-placeholder`).
  - Theme restore from `localStorage` must not throw if storage is denied;
    default to light.
  - If JS is disabled entirely, the semantic skeleton in `index.html`
    (headings, nav, section shells) should still make sense — don't move
    essential structure out of HTML into JS-only markup.
- **Escape injectable text.** Content rendered via `innerHTML` template
  literals comes from `data.js`/`.md` files. Keep it trusted-first-party:
  never inject user-supplied input, URL query params, or remote content
  into `innerHTML` without escaping. Links from data are `https:`/`mailto:`
  or `#` placeholders only.
- **Register new Markdown files in data.** Adding `news/my-post.md` requires
  adding `"news/my-post.md"` to `NEWS_FILES`; likewise `PROJECTS_FILES`.
  The runtime fetch path is relative to the site root (§3.2).
- Keep functions small and named (`parseFrontmatter`, `mdToHTML`,
  `loadMarkdownList`, `collapseHTML`, `toggleExpand`, `renderPubs`). New
  renderers should follow the same shape: build DOM/HTML from a data array,
  append to a single container by id.
- No `console.log` debug noise in shipped code; no alerts; errors should
  fail soft (§ above) rather than surface to the visitor.

---

## 8. Responsive Design

- **Viewport meta is mandatory:**
  `<meta name="viewport" content="width=device-width, initial-scale=1">`.
  Never use `user-scalable=no` / `maximum-scale=1` (accessibility, §10).
- **Fluid layout first.** Use the existing patterns:
  - Centred, max-width column: `.layout { max-width: 900px; margin: 0 auto; }`
  - Flexbox for bars/rows: `.topbar`, `nav`, `.links`, `.card-header`,
    `.section-header`, `.pub-card`.
  - Grid for cards: `.project-grid`/`.news-grid` use
    `repeat(auto-fit, minmax(300px, 1fr))`; `.awards-grid` uses 3 columns.
    Prefer `auto-fit`/`minmax()` so grids collapse on their own.
- **Breakpoints.** The current stylesheet adapts at `max-width: 900px`
  (reduced padding, smaller hero/profile, wrapped `.links`). Rules:
  - New work: mobile-first with `min-width` queries (§6).
  - When editing existing rules near the 900px block, keep behaviour
    consistent — don't create a second, conflicting breakpoint system
    without migrating the old one.
  - Test at minimum widths: ~360px (phone), ~768px (tablet), ~1280px
    (desktop). The sidebar hero, sticky `.topbar`, and grids must not
    overlap or overflow horizontally at any of these.
- **Touch targets.** Interactive elements (nav links, filter buttons,
  `.toggle-arrow`, icon links, `.cv-btn`) need ≥ 44×44px hit area on touch
  devices, even if the visible glyph is smaller (use padding). Current
  `.toggle-arrow` is 20px visually — if you touch that component, add
  padding/`min-width`/`min-height` so it's tappable without changing its
  look much. Never rely on hover-only interactions.
- **Images scale, text reflows.** Images get `width: 100%`/`max-width` with
  `object-fit: cover|contain` (as in `.profile-image`, `.pub-card img`,
  `.institution-logo`); they must never force horizontal scroll. Long words/
  URLs in cards should wrap rather than overflow.
- **Sticky elements must survive small screens.** `.topbar` is sticky and
  the hero `.sidebar` is sticky on wide layouts — verify neither covers
  content or traps scroll on mobile after layout changes.

---

## 9. Performance

The site is tiny and static; keep it that way. Budgets are common sense,
not bureaucracy:

- **Images are the payload.** Before adding any image:
  - Compress/resize to its display size (thumbnails for cards/logos are
    small — a multi-MB photo for a 120px-tall card is a defect).
  - Prefer JPEG/PNG as appropriate (photos → JPEG, icons/logos → PNG, or
    SVG for simple icons); keep filenames lower-case/hyphenated (§4).
  - Replace the profile photo or a large hero image only with an optimised
    equivalent; check the file size before committing.
- **Lazy-load below-the-fold images.** Card/publication images rendered by
  JS should carry `loading="lazy"` (the pattern already used for Markdown
  card images in `loadMarkdownList`). The above-the-fold profile photo
  should **not** be lazy — it is the LCP candidate.
- **Defer JavaScript.** Both scripts use `defer` (§5/§7) so parsing and
  first paint aren't blocked. Don't add synchronous scripts.
- **CSS stays render-efficient.** One stylesheet, no web-font `@import`
  chains added casually (the current stack relies on a system/Inter stack:
  `font-family: Inter, sans-serif`). If a web font is ever added, use
  `font-display: swap` / preload judiciously and justify the cost.
- **Minification is optional, not required.** Hand-written CSS/JS is small
  enough unminified and far easier to maintain. Do not add a minifier/bundler
  for marginal gains; if files grow substantially, optimise content first.
- **Fetch sparingly.** Each news/project card costs one same-origin `fetch`
  of a `.md` file. Keep the lists in `NEWS_FILES`/`PROJECTS_FILES` short and
  the Markdown bodies concise; don't fetch decorative assets at runtime.
- Verify after sizeable changes: load with throttling or at least inspect
  total page weight (DevTools → Network) and confirm images are the
  optimised files you intend to ship.

---

## 10. Accessibility

Target WCAG 2.1 AA as the floor. Accessibility is a release criterion, not
an enhancement.

- **Keyboard navigation.** Every interactive element must be reachable and
  operable by keyboard alone: nav links, theme toggle (`#themeToggle`),
  publication filter buttons, collapsible toggles, social/CV links.
  - Use real `<button>`/`<a>` elements for actions — not clickable `<div>`s
    or `<img onclick>` without keyboard support. (The toggle arrows in
    `main.js` are `<img>` click targets today; when editing them, wrap/replace
    with a `<button>` containing the arrow image, `aria-expanded`, and
    `aria-controls`.)
  - Logical tab order = visual order. No positive `tabindex` values.
  - Collapsible expanders must expose state: `aria-expanded="true|false"`
    toggled alongside the `.collapsed` class.
- **Focus indicators.** Never remove outlines (`outline: none`) without
  replacing them. Every focusable element needs a visible `:focus-visible`
  style in both themes (e.g. a 2px `var(--accent)` outline with offset).
  Test by tabbing through the whole page.
- **Alt text.** Follow §5: descriptive alt for informative images
  (profile photo, logos with organisation names, card thumbnails with post
  titles), `alt=""` for decorative ones (toggle arrows inside labelled
  buttons). JS-rendered images must receive alt text from their data
  (organisation, title), never an empty/missing alt by accident.
- **ARIA, used sparingly and correctly.**
  - Prefer native semantics first (button, nav, section with heading).
  - Use `aria-label` where an icon-only control has no visible text
    (theme toggle, social icon links: "Email", "GitHub", "LinkedIn",
    "Google Scholar"), `aria-expanded`/`aria-controls` for collapsibles,
    and `role="status"`/`aria-live` only if dynamic content changes need
    announcing (e.g. publication filtering).
  - Don't add ARIA that contradicts native roles, and don't paper over a
    missing `<button>` with ARIA on a `<div>`.
- **Contrast.** Meet AA ratios in **both** themes (§6): body text ≥ 4.5:1,
  large text and UI components ≥ 3:1. Check `--text` on `--bg`/`--surface`,
  `--accent` links/buttons on `--bg`, and placeholder text. The theme toggle
  must not be the only way to identify state by colour alone.
- **Colour independence.** Don't encode meaning by colour only (e.g. filter
  buttons rely on underline + opacity today — ensure the active filter is
  also distinguished non-colour-wise if you restyle them).
- **`prefers-reduced-motion`.** Honour it in CSS:

```css
@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

  Current motion (smooth scroll, arrow rotation, opacity hovers) is gentle,
  but any new animation must ship with this guard. Verify by enabling
  "Reduce motion" in the OS/browser and reloading.
- **Text zoom/reflow.** At 200% browser zoom and at 360px wide, nothing may
  require horizontal scrolling or become clipped (§8). Use relative units
  where the current stylesheet does.
- **Links are identifiable.** Inline links must be distinguishable from body
  text without relying on hover — keep underlines or clear accent styling
  (cf. `.filter-btn` underline pattern).

---

## 11. Deployment Workflow

There is no CI build for the plain static site. Deployment = push to the
branch GitHub Pages serves (typically `main`), then verify live.

### Standard flow

```bash
# 1. Inspect before touching
git status
git diff

# 2. Make the change (HTML/CSS/JS/data/Markdown/images per §4–§10)

# 3. Preview locally — serve over HTTP, not file://
#    (file:// breaks fetch() of the .md files, so the page looks broken
#     locally even when production is fine)
python3 -m http.server 8000
# then open http://localhost:8000/

# 4. Checks (see §13): console clean, paths case-exact, both themes,
#    narrow width, images lazy/optimised, links/anchors resolve

# 5. Stage ONLY intended files; commit; push
git add index.html css/style.css js/data.js js/main.js news/... Projects/... images/...
git status                # confirm nothing stray (no .DS_Store, no temp files)
git commit -m "Describe the change"
git push origin main
```

### Verify the deployment

1. Open https://marcovando.github.io/ (hard-refresh: Cmd/Ctrl+Shift+R) and
   confirm the change is live — GitHub Pages can take ~1–2 minutes.
2. Open the repo's **Actions** tab on GitHub. For a plain branch-based
   Pages site there may be only a `pages build and deployment` workflow (or
   none); a **failed/red run means the deploy failed** — read its log before
   assuming "just wait longer". If a custom workflow is ever added, a green
   run there is the gate.
3. Spot-check the things agents most often break: CSS applied, dark-mode
   toggle works and persists, news/project Markdown cards render (their
   `fetch` succeeded), images/logo paths resolve, CV link opens
   `assets/Vandone_Resume.pdf`, nav anchors scroll to sections.
4. Check the browser console on the live URL for 404s — a missing path shows
   up there and in the Network tab even when the page "looks fine".

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Page loads, no styling | `css/style.css` path wrong/case mismatch, or stale cache | Check the `<link>` path §3.2/§3.3; hard-refresh; check Network tab for 404 |
| Sections empty, console shows `.md` 404 | Markdown file not in `NEWS_FILES`/`PROJECTS_FILES`, or path case (`Projects` vs `projects`) | Register the file in `js/data.js`; match case exactly |
| Works locally, 404 live | Case-sensitivity (§3.3) — macOS hid it | Compare against `git ls-files`; fix to on-disk spelling |
| Works on `file://` preview guesswork | `fetch()` blocked on `file://` | Preview via `python3 -m http.server` (§11 step 3) |
| Image broken only in one theme/section | Wrong folder (`images/` vs `images/logos/` vs `images/projects/`) | Re-check data/front-matter path against disk |
| Change not live after push | Pages still deploying, wrong branch, or Actions run failed | Wait 1–2 min, hard-refresh; check Actions tab + Settings → Pages source |
| Jekyll mangling a file (raw `{{ }}`, missing `_`-files) | Jekyll processing (§3.5) | Add root `.nojekyll`; rename leading-`_` assets |

---

## 12. Content Guidelines

### 12.1 Adding a news post

1. Create `news/<kebab-case-name>.md` (e.g. `news/paper-accepted.md`).
2. Add front matter and body (format below).
3. Register it: add `"news/<kebab-case-name>.md"` to `NEWS_FILES` in
   `js/data.js`. Unregistered = invisible.
4. Optional thumbnail: put the image in `images/…` and reference it in front
   matter as `image: "images/…"`. No image → the placeholder renders.
5. Preview locally over HTTP, then deploy per §11.

### 12.2 Adding a project page

Same flow, but: file in `Projects/` (**capital** P), registered in
`PROJECTS_FILES`, e.g. `Projects/mof-synthesis.md`,
`Projects/python-data-tools.md`.

### 12.3 Markdown front matter format

The runtime parser in `js/main.js` (`parseFrontmatter`) understands a small,
strict subset. Match it exactly:

```markdown
---
title: "Paper accepted at Chemistry of Materials"
date: "Jun 2026"
image: "images/projects/mof-toolkit.jpg"
---

Our paper on **flexible metal-organic frameworks** has been accepted.

- First supporting point
- Second supporting point
```

Front matter rules (learned from `parseFrontmatter`):

- Delimited by `---` on its own line at the very top of the file, closing
  `---` before the body.
- Each field is `key: "value"` — **double-quoted** value, single-line
  (`/^(\w+):\s*"(.+)"$/`). Unquoted values, single quotes, nested YAML,
  lists, or multi-line values will be silently ignored.
- Recognised keys: `title` (shown as the card `<h3>`, falls back to
  "Untitled"), `date` (shown under the title, optional), `image`
  (root-relative path, optional; missing → placeholder block).
- `title` is strongly recommended for every post; use sentence case as in
  the examples. Dates: human-readable strings are fine (`"Jun 2026"`,
  `"2026"`) — there is no date parsing or auto-sorting by the runtime
  (cards appear in `NEWS_FILES`/`PROJECTS_FILES` order).

Body rules (learned from `mdToHTML` — a deliberately small parser):

- Supported: `#`/`##`/`###` headings, `**bold**`, `*italic*`,
  `[text](url)` links, `![alt](src)` images, `- ` bullet lists,
  blank-line-separated paragraphs.
- Not supported: tables, code fences, blockquotes, ordered-list semantics,
  nested lists, HTML-in-Markdown beyond what the regexes tolerate. If a post
  needs richer markup, extend `mdToHTML` in `js/main.js` **and** the CSS for
  the resulting elements — don't assume GitHub-flavoured Markdown.
- Keep alt text on Markdown images (`![descriptive alt](images/…)`, §10).
- Images/links in the body use root-relative paths (§3.2):
  `images/…`, never `/images/…` or absolute local paths.
- Write for the card: titles short, body concise — card descriptions are
  line-clamped in CSS (`.card-description` shows ~3 lines). Put detail in
  linked/full text, not in an essay squeezed into the card.

### 12.4 Structured content in `js/data.js`

- **Profile/links/CV:** edit the `SITE` object only (`name`, `title`,
  `email`, `github`, `linkedin`, `scholar`, `cv`, `small_description`,
  `about`). `main.js` wires these into the hero/nav — including the
  `mailto:` link and `assets/Vandone_Resume.pdf` CV button.
- **Education/Experience/Awards:** append objects to `EDUCATION` /
  `EXPERIENCE` / `AWARDS_PRIZES` following the existing field shapes
  (`title`, `organization`, `logo`, `years`, `description`). Logos:
  place file in `images/logos/`, reference `"images/logos/<name>.png"`.
- **Publications:** append to `PUBLICATIONS` with `year` (number — the
  filter buttons are derived from the unique years), `image`, `title`,
  `authors`, `venue`, `paper`, `code`, `project`. Use `"#"` only as a
  placeholder for not-yet-available links.
- **Legacy arrays** (`PROJECTS`, `NEWS` timeline, `LICENSES_CERTIFICATIONS`)
  still exist in `data.js` and render into `#projectGrid` / `#newsTimeline`.
  Prefer the Markdown-driven paths for new project/news items; only edit
  these arrays when maintaining the sections they feed (§14).
- Keep strings valid JS: escape embedded quotes/backticks carefully, mind
  template-literal line continuations already used in descriptions, and
  proofread user-facing copy (typos ship to the live homepage).

### 12.5 Assets placement

| Asset kind | Folder | Referenced from |
| --- | --- | --- |
| Profile photo, social/UI icons | `images/` | `index.html`, `main.js` |
| Institution/company logos | `images/logos/` | `EDUCATION`/`EXPERIENCE` in `data.js` |
| Project thumbnails | `images/projects/` | `PROJECTS` in `data.js`, project front matter |
| Publication thumbnails | `images/publications/` | `PUBLICATIONS` in `data.js` |
| Downloads (CV PDF) | `assets/` | `SITE.cv` in `data.js` |
| News/project text | `news/`, `Projects/` | `NEWS_FILES`/`PROJECTS_FILES` in `data.js` |

Optimise every image before adding (§9), keep names lower-case/hyphenated
(§4), and use double-quoted `"images/…"` paths in data/front matter (§12.3).

---

## 13. Quality Checklist

Run through this before declaring any change done. All boxes, every time
(for content-only changes, items marked ◆ are the critical subset).

**Structure & paths**

- [ ] ◆ Only intended files changed (`git status`/`git diff` clean and scoped)
- [ ] ◆ Every new/changed path is relative, root-based, and **case-exact**
      (§3.2–§3.3); verified against `git ls-files`
- [ ] New `.md` files registered in `NEWS_FILES`/`PROJECTS_FILES` (§12.1–12.2)
- [ ] No server-side code, secrets, or build artefacts added (§3.4, §3.7)
- [ ] No leading-`_` assets; `.nojekyll` considered if Jekyll interferes (§3.5)

**HTML**

- [ ] Semantic elements used; heading order h1 → h2 → h3 with no skips (§5)
- [ ] Every `<img>` (including JS-injected) has meaningful `alt` or `alt=""` (§5/§10)
- [ ] Nav anchors resolve to existing section ids (§5/§14)
- [ ] Scripts remain `defer`, `data.js` before `main.js` (§5/§7)

**CSS / theme**

- [ ] Colours via variables; new tokens defined in **both** themes (§6)
- [ ] Light **and** dark mode checked visually; contrast still AA (§6/§10)
- [ ] No horizontal overflow at 360px / 768px / 1280px (§8)

**JavaScript / data**

- [ ] Content edited in `data.js`/`.md`, logic in `main.js` only (§7)
- [ ] New handlers use `addEventListener` (§7)
- [ ] Failed fetches/empty fields degrade gracefully (§7)
- [ ] Browser console: no errors, no 404s on the preview (`python3 -m http.server`)

**Accessibility (§10)**

- [ ] Full keyboard pass: focus visible, all controls operable, logical order
- [ ] Icon-only controls labelled; collapsibles expose `aria-expanded`
- [ ] `prefers-reduced-motion` respected for any motion touched/added
- [ ] Touch targets ≥ ~44px for primary controls (§8)

**Performance (§9)**

- [ ] New images compressed/resized to display size; below-fold images lazy
- [ ] No new render-blocking resources without justification

**Content (§12)**

- [ ] Front matter: `---` fences, `key: "quoted value"` lines, recognised keys
- [ ] Markdown body uses only the supported subset (§12.3)
- [ ] Copy proofread; links `https:`/`mailto:` or correct relative targets

**Deployment (§11)**

- [ ] Previewed over HTTP locally (not `file://`)
- [ ] After push: live URL checked (hard-refresh), Actions tab green/noted
- [ ] Live console/Network spot-checked: CSS, `.md` cards, images, CV link

---

## 14. Project-Specific Notes

This section records how *this* site actually works, so agents don't break
invisible couplings.

### 14.1 Page sections

`index.html` is a single scrolling page. Nav order and section ids:

| Nav link | Section id | Heading | Mount point(s) filled by JS |
| --- | --- | --- | --- |
| — (hero) | — (`aside.sidebar.hero`) | `<h1 id="name">` | `#siteName` (topbar logo), `#name`, `#title`, `#profileImage`, `#emailLink`, `#githubLink`, `#linkedinLink`, `#scholarLink`, `#cvLink` ← `SITE` |
| — | `#small_descr` | (intro line) | `#small_description` ← `SITE.small_description` |
| — | `#about` | About & Contact | `#aboutContent` ← `SITE.about`, collapsible |
| Education | `#education` | Education & Experience | `#educationContent` ← `EDUCATION` cards |
| Experience | `#experience` | Experience | `#experienceContent` ← `EXPERIENCE` cards |
| Awards_Prizes | `#awards` | Awards | `#awardsContent` ← `AWARDS_PRIZES` grid |
| Projects | `#projects` | Projects | `#projectGrid` ← `PROJECTS`; `#projectGridMarkdown` ← `PROJECTS_FILES` |
| News | `#news` | News | `#newsGrid` ← `NEWS_FILES`; `#newsTimeline` ← `NEWS` |
| Publications | `#publications` | Publications | `#publicationFilters` + `#publicationList` ← `PUBLICATIONS`, year filters |

Rules that follow from this table:

- Nav anchor `href="#education"` etc. must match the section `id` exactly.
- Note the nav label `Awards_Prizes` vs heading `Awards` — keep both in sync
  if renamed, and remember the id is `#awards`.
- Two render paths feed Projects and News (array-driven + Markdown-driven).
  When adding content, choose deliberately (§12.4): Markdown for news/project
  posts, arrays only for the legacy grids/timeline they still feed.
- `#small_description` is assigned twice in `main.js` today (harmless
  duplication) — don't copy the pattern; assign once.

### 14.2 Theme toggle

- Control: `<button id="themeToggle">🌙</button>` in the topbar nav.
- Mechanism: click toggles `data-theme="dark"|"light"` on
  `document.documentElement` (`<html>`); CSS swaps variables between
  `:root` (light) and `[data-theme="dark"]` (§6).
- Persistence: `localStorage.setItem("theme", next)` on toggle;
  `localStorage.getItem("theme")` restored on load in `main.js`.
- Known gap to respect when editing: the button label (🌙) does not change
  with state, and there is no `prefers-color-scheme` default — if you improve
  this, keep the storage key (`"theme"`) and attribute name stable so
  returning visitors keep their preference, and give the button an
  `aria-label`/`aria-pressed` (§10).
- Any new coloured element **must** use variables so it works in both themes
  (§6) — test the toggle after every CSS change.

### 14.3 Dynamic content injection

`js/main.js` renders almost everything below the hero at runtime:

1. **Identity/links** — `SITE` fields are copied into hero/topbar elements.
2. **Collapsible sections** — About, each Education and Experience card gets
   a `.collapsible-content` body clamped to `TEXT_COLLAPSE_LINES` (default 3,
   via `--collapse-lines`) plus a rotating `.toggle-arrow`
   (`images/down_arrow.png`, `.expanded` → 180°). Toggling is
   `toggleExpand()`, keyed by `data-target` → content `id`
   (`aboutContent`, `edu-text-<i>`, `exp-text-<i>`).
3. **Markdown lists** — `loadMarkdownList(NEWS_FILES, "newsGrid")` and
   `loadMarkdownList(PROJECTS_FILES, "projectGridMarkdown")` `fetch()` each
   `.md`, run `parseFrontmatter` → `mdToHTML`, and build
   `.news-card`/`.project-card` elements (image or `.card-img-placeholder`,
   `<h3>` title, optional `.card-date`, `.card-description`). Failures are
   swallowed per-item (`.catch`) — the grid still renders the rest.
4. **Publications** — filter buttons are generated from the unique years in
   `PUBLICATIONS` (descending), plus `All`; `renderPubs(year)` re-renders
   `#publicationList` (`.pub-card`: image, title, authors, venue,
   Paper | Code | Project links).

Implications for agents:

- **IDs are an API.** Renaming any mount-point id in `index.html` silently
  blanks that section. Grep `main.js` for the id before renaming anything.
- **Content bugs look like code bugs.** An empty News section usually means
  a bad front-matter line, an unregistered file, or a case-mismatched path
  (§11 troubleshooting), not a JS logic error.
- **Order is data order.** Markdown cards render in `NEWS_FILES`/
  `PROJECTS_FILES` array order (fetches complete independently — appends can
  race under slow networks; don't promise chronological order to users
  without sorting logic).
- **Existing debt, improve opportunistically:** parts of `main.js` use inline
  `onclick=""` in generated HTML (filters, arrows) and `innerHTML +=` loops.
  New/edited code should use `addEventListener`, template-built strings
  assigned once, and real `<button>` toggles (§7/§10) — but don't do a
  drive-by rewrite of untouched sections in a content task.

---

## 15. When in Doubt

Fallback principles, in priority order:

1. **Don't break the live site.** If a change can't be verified locally over
   HTTP (§11), it isn't ready. When unsure, make the smaller change.
2. **Static and boring wins.** Prefer the existing pattern (one CSS file,
   CSS variables, `data.js` + `main.js` split, Markdown + front matter) over
   cleverness. No new frameworks, bundlers, or Jekyll features without an
   explicit request (§3, §7).
3. **Relative, case-exact, root-based paths — always.** This is the #1 cause
   of "works locally, broken live" failures (§3.2–§3.3). When a path is in
   question, check `git ls-files`, not the Finder.
4. **Content in data/Markdown, behaviour in JS, structure in HTML.** If
   you're tempted to hardcode text into `main.js` or markup into `data.js`,
   stop and use the split in §7/§12.4.
5. **Theme everything with variables.** A colour that only works in light
   mode is a bug. Define it in both `:root` and `[data-theme="dark"]`, then
   toggle and look (§6/§14.2).
6. **Accessibility defaults are not optional.** Real buttons/links, visible
   focus, alt text, `aria-expanded` on collapsibles, AA contrast in both
   themes, `prefers-reduced-motion` (§10). If a control is a clickable
   image/div — fix semantics first, styling second.
7. **Fail soft.** A missing image shows a placeholder; a failed `.md` fetch
   skips one card; missing storage falls back to light theme (§7). New code
   must degrade the same way, never white-screen the page.
8. **Reuse before inventing.** Look for the existing class (`card`,
   `project-grid`, `collapsible-content`, `filter-btn`…), component shape in
   `main.js`, or data array field before creating a parallel one (§6).
9. **Optimise assets at the door.** Resize/compress images before they enter
   the repo; lazy-load below the fold; keep scripts `defer`red (§9).
10. **Verify like the deploy depends on it — it does.** HTTP preview → both
    themes → narrow width → keyboard pass → console clean → push → live URL
    + Actions tab (§11/§13). Report honestly when a step couldn't be run.
11. **Ask instead of guessing** on: destructive renames/moves, adding a build
    step or Jekyll, changing the theme/storage contract, editing personal
    facts (bio, dates, links) you can't source from the repo, and anything
    requiring credentials or repo settings changes.
12. **Leave the tree cleaner than you found it.** No temp files, no
    `.DS_Store`, no commented-out experiments, no placeholder copy shipped
    as final. Update this file only when conventions actually change.

> One-line summary: *plain static files, relative case-exact paths, data in
> `js/data.js` + `news/`/`Projects/` Markdown, variables for theme, semantic
> accessible HTML, vanilla deferred JS — verify live before you call it done.*
