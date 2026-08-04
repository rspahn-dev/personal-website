# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is Robin Spahn's personal website: a static, no-build, vanilla HTML/CSS/JS site. There is no
package.json, no bundler, no test runner, and no CI/deploy configuration in the repo — the site is
plain static files intended to be opened directly or served as-is.

## Development

There are no build, lint, or test commands — none are configured in this repo. To work on the site:

- Open `index.html` directly in a browser, or serve the directory with any static file server, e.g.
  `python3 -m http.server` from the repo root, then visit `http://localhost:8000/`.
- Changes to `index.html`, `admin.html`, `script.js`, or `style.css` take effect on page reload; there
  is no compilation step.
- Verify changes manually in a browser (desktop + mobile widths) since there is no automated test
  suite covering rendering or interaction behavior.

## Architecture

### Two HTML entry points share one script and stylesheet

- `index.html` — the public site: a single-page, tab-based layout (About / Portfolio / Blog / Contact)
  rendered into `<section data-tab-panel="...">` elements.
- `admin.html` — a content-editing dashboard (`<body class="admin">`) with forms for editing the About
  text, portfolio intro, contact links, and for adding/removing portfolio projects and blog posts.
- Both pages load the same `script.js` and `style.css`. `script.js` branches on
  `document.body.classList.contains("admin")` (see `bindAdminForms`) to decide whether to wire up the
  admin forms, and on the presence of specific DOM hooks (`data-about-text`, `data-portfolio-grid`,
  etc.) to decide what to render — so the same script safely no-ops for elements that don't exist on a
  given page.

### Content model: client-side state in localStorage, no backend

- `script.js` defines `DEFAULT_STATE` (about copy, portfolio intro, contact links, `projects[]`,
  `posts[]`) as the fallback/seed content.
- `loadState()` reads a single JSON blob from `localStorage` under the key `"site-data"`, falling back
  to `DEFAULT_STATE` if storage is unavailable, empty, or unparsable.
- All state written back (via `saveState()`) is passed through `normalizeState()` /
  `normalizeContact()` / `normalizeProjects()` / `normalizePosts()`, which trim strings, drop entries
  missing required fields (e.g. a project needs both `title` and `description`), and assign fallback
  ids. Treat these normalizers as the source of truth for what a valid project/post/contact object
  looks like — extend them when adding new fields rather than trusting raw form input elsewhere.
- **There is no server persistence.** Content edited in `admin.html` is saved only to the visiting
  browser's `localStorage`; it does not sync across browsers/devices and is not shared with visitors
  of `index.html` on a different machine. Any change to this model (e.g. adding a real backend) is a
  significant architecture change, not a small tweak.
- `initSite()` (run on `DOMContentLoaded`) is the single entry point: it loads state, renders all
  sections, wires up tabs/filters/admin forms, sets the footer year, and starts the cursor-particle
  background effect. When adding a new content section, follow the existing pattern: add a field to
  `DEFAULT_STATE`, a normalizer, a `render*()` function, and (if editable) a form handler in
  `bindAdminForms()`.

### `thompson_groups.html` is a standalone page

`thompson_groups.html` (Thompson Group Element Visualizer) is a self-contained SVG/JS math
visualization tool with its own inline `<style>` and `<script>`. It does not use `script.js` or
`style.css`, and nothing in `index.html`/`admin.html` links to it — it is not part of the main site's
navigation. Treat it as an independent artifact; don't assume changes to the main site's shared
CSS/JS affect it, and vice versa.

### Assets

`website_banner.png` (site header banner) and `work1.png` (default portfolio image) are referenced by
filename from `index.html`/`script.js` and must stay at the repo root with those exact names unless
all references are updated together.
