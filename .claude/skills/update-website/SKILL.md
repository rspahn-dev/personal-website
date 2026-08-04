---
name: update-website
description: >
  Workflow for making changes to Robin Spahn's personal website (this repo) — a static,
  no-build HTML/CSS/JS site with a public index.html and an admin.html dashboard sharing
  script.js and style.css. Use this whenever the user asks to update, add, or fix anything
  on the site: About text, portfolio projects, blog posts, contact links, tab behavior,
  styling/layout, or the admin dashboard forms. Also use it for requests that don't name
  the site explicitly but clearly target these files, e.g. "add a new project card",
  "change the email on the contact tab", "publish a blog post about X", "make the header
  banner smaller on mobile". Read CLAUDE.md first for the architecture; this skill covers
  the edit-and-verify workflow on top of it.
---

# Updating the personal website

This is a static site with no build step, no backend, and no automated tests — every change
is verified by actually loading the page. Read `CLAUDE.md` at the repo root first if you
haven't; it covers the architecture (shared `script.js`/`style.css` between `index.html` and
`admin.html`, the `DEFAULT_STATE`/normalizer content model, and why `thompson_groups.html` is
a separate standalone page you shouldn't assume shares anything with the main site).

## Step 1: Work out which kind of change this is

**Content** (About copy, a portfolio project, a blog post, contact links) vs. **code/UI**
(layout, styling, new interactive behavior, admin form changes). Most requests are one or the
other; some (e.g. "add a project with a video embed") are both. Handle each part with the
matching approach below.

## Step 2: Content changes go in `DEFAULT_STATE`

There's no backend. `admin.html` only writes to the editing browser's own `localStorage` — it
never reaches other visitors, and a fresh browser (or the live site anyone else opens) always
falls back to `DEFAULT_STATE` in `script.js`. So if the user wants a content change that
visitors will actually see, edit `DEFAULT_STATE` directly rather than treating the admin
dashboard as the place to "publish" — the admin UI is a local editing tool, not a CMS.

When editing `DEFAULT_STATE`:
- Match the shape the normalizers expect (`normalizeProjects`, `normalizePosts`,
  `normalizeContact` in `script.js`). A project needs `title` + `description`; a post needs
  `title` + `body` (+ optional `tags`, `published`, `image`); give new entries a unique,
  readable `id` in the existing `kebab-project-N` / `post-N` style.
- If the user asks for a genuinely new field (e.g. a project "link" URL), add it to
  `DEFAULT_STATE`, extend the relevant normalizer so it survives `saveState()`, and update the
  `render*()` function and admin form together — don't add a field in only one of those places,
  since the normalizer is what the rest of the code trusts as the valid shape.
- Mention to the user, if it's not obvious from context, that this content is only truly "live"
  once this file change is deployed/pushed — editing it locally doesn't retroactively change
  what's in anyone's `localStorage`, but new visitors get the new defaults.

## Step 3: Code/UI changes touch shared files carefully

`index.html` and `admin.html` both load the same `script.js`/`style.css`. Before changing a
render function, a CSS class, or a DOM hook (`data-about-text`, `data-portfolio-grid`, etc.),
check both HTML files for that hook — renaming or restructuring one side without the other
silently breaks rendering rather than throwing an error, since the code just no-ops when a
selector doesn't match anything.

If the change is purely visual/structural on one page (e.g. restyle the admin table), you
don't need to touch the other page — just double check you're not relying on markup that only
exists on the page you're editing.

## Step 4: Verify by actually loading the page

There's no test suite, so this step isn't optional. Serve the site locally:

```
python3 -m http.server
```

Then load the affected page(s) in a browser. If there's no interactive display available in
this environment, use Playwright (Chromium is pre-installed) to load the page headlessly and
take a screenshot instead of skipping verification:

```
# example: screenshot index.html at desktop and mobile widths
node -e "
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch({ executablePath: '/opt/pw-browsers/chromium' });
  for (const [name, size] of [['desktop', {width:1280,height:800}], ['mobile', {width:390,height:844}]]) {
    const page = await browser.newPage({ viewport: size });
    await page.goto('http://localhost:8000/index.html');
    await page.screenshot({ path: \`/tmp/\${name}.png\`, fullPage: true });
  }
  await browser.close();
})();
"
```

Check for:
- The change actually renders where expected (new project/post shows up, text reads right).
- Both tab navigation (public site) and the forms/tables (admin) still work if you touched
  shared code.
- No console errors — a broken selector or malformed `DEFAULT_STATE` entry fails silently in
  the UI (empty section, missing card) rather than crashing, so check the browser console, not
  just the visual output.
- Both a desktop-width and mobile-width view if the change touches layout or CSS.

## Things to leave alone unless asked

- `thompson_groups.html` — self-contained with its own inline CSS/JS, not linked from the main
  site. Don't assume main-site CSS/JS changes affect it, and don't wire it into the nav unless
  the user explicitly asks to make it part of the site.
- `website_banner.png` and `work1.png` — referenced by exact filename from `index.html`/
  `script.js`. If you need to replace or rename one, update every reference in the same change.
