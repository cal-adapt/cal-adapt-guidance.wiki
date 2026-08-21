Welcome to the `cal-adapt-guidance` wiki! This page is the "start here" for anyone contributing to the site.

## What is this repo?

`cal-adapt-guidance` is the [Quarto](https://quarto.org/) source for the Cal-Adapt: Analytics Engine guidance site, deployed at **analytics.cal-adapt.org**. It's a mix of static guidance pages, a blog, and a glossary, all built to both HTML and PDF for every page.

## Local development

1. Install [Quarto](https://quarto.org/docs/get-started/).
2. Some pages use Mermaid diagrams, which need a headless browser to render for PDF. Install it once:
   ```bash
   quarto install chrome-headless-shell
   ```
3. Preview locally with live reload:
   ```bash
   quarto preview
   ```
   Serves at `http://localhost:4200`.
4. To build the full site without previewing:
   ```bash
   quarto render
   ```
   Output goes to `_site/`.

**Careful:** `quarto preview` only re-serves pages with recent changes. If you're checking something like a figure that isn't showing up right, use `make preview` instead (full `quarto render` plus a static server over `_site/`), so you're not looking at stale output.

## Contributing a page or edit

1. Branch off `main`, make your changes, open a PR on `cal-adapt-guidance`.
2. Every PR gets an automatic Netlify preview link posted as a comment. Use it to sanity-check your change, including that links work, before merging. (Netlify is preview-only; it does **not** serve the live site, see [Deployment](Deployment).)
3. Once merged to `main`, GitHub Pages rebuilds and the change goes live at analytics.cal-adapt.org within a few minutes.

For blog posts specifically, see [Blogs](Blogs): there's a bit more process (draft, content review, PR, plus a folder/frontmatter convention).

## Key things to know before you touch the site

- **Citations**: don't hand-write inline citations. Add the source to Zotero (ask Nicole or Justine; access is restricted, see [Citations](Citations)) and cite it with `[@citekey]`; the reference list builds itself. Only a couple of pages (like co-production's "Related Resources") use hand-written reference lists instead, for pages that link out without inline in-text citations.
- **Glossary terms**: edit `glossary/glossary-data.json` only, never the generated files. Link to a term from any page with `[text](/glossary/index.qmd#slug)` and it automatically gets a hover tooltip. See [Glossary](Glossary).
- **Figures**: every page with a chart/map/table follows a specific HTML/PDF/mobile block pattern (`figures/html/` plus `figures/static/`, plus a mobile static-image swap for charts and maps). Copy-pasting an existing figure block is safer than writing one from scratch. See [Figures](Figures) for the exact syntax and gotchas, especially that only the *first* figure on a page can use the `{#fig-...}` wrapper.
- **Deployment**: production is GitHub Pages, not Netlify (Netlify is PR-preview-only). See [Deployment](Deployment) if you need to touch CI, the custom domain, or the Quarto version pin (it's pinned in three separate places and they need to move together).

## Wiki pages

- [Citations](Citations): Zotero workflow, permissions, citation style (a customized Nature/numeric CSL, not APA), the auto "how to cite this page" appendix, hand-written reference-list format.
- [Figures](Figures): the HTML/PDF/mobile figure-embedding pattern and its gotchas.
- [Glossary](Glossary): `glossary-data.json`, the pre-render generation script, and how the hover-tooltip mechanism works.
- [Deployment](Deployment): GitHub Pages (prod) vs. Netlify (PR previews), custom domain setup, the weekly link checker.
- [Blogs](Blogs): how to write and publish a blog post, including the development/review process.
- [Style Guide](https://github.com/cal-adapt/cal-adapt-guidance/wiki/Style-Guide): voice and tone standards, content formatting, callout box conventions, and page-specific rules for Announcements, the Reference Library, and the Media page.
