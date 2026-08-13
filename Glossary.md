The glossary (`glossary/index.qmd` on the site) has one source of truth and two auto-generated outputs — never hand-edit the generated files, they get overwritten on every render.

## Source of truth: `glossary-data.json`

`glossary/glossary-data.json` is a flat array of term objects — this is the **only** file you edit to add or update a term:

```json
{
  "term": "8760",
  "slug": "8760",
  "definition": "A representative hourly time series for a variable for one year..."
}
```

- `term` — the display heading on the glossary page.
- `slug` — the URL anchor (`#slug`) used to link to this term from elsewhere on the site. Must be unique.
- `definition` — markdown-formatted text (links etc. are supported).

## How it builds: `generate-glossary.py`

`glossary/generate-glossary.py` reads `glossary-data.json` and writes two generated files. It's wired into `_quarto.yml` as a **pre-render hook**:

```yaml
project:
  pre-render:
    - glossary/generate-glossary.py
```

This means it runs automatically on every `quarto render` and `quarto preview` — you never need to run it by hand (though you can: `python3 glossary/generate-glossary.py`).

It sorts all terms alphabetically (numbers sort before letters) and generates:

1. **`_glossary-generated.qmd`** — one `## Term {#slug}` heading + definition per term. This is pulled into the actual glossary page via `{{< include _glossary-generated.qmd >}}` in `glossary/index.qmd`.
2. **`_glossary-tooltip-inline.html`** — a `<script>` block containing a JS object mapping every `slug` → a plain-text tooltip string (markdown links/brackets stripped, truncated to 200 chars). This file is injected into **every page on the site** via `include-after-body` in `_quarto.yml`.

## How the hover tooltip works

The script in `_glossary-tooltip-inline.html` runs on page load and:
- Skips the glossary page itself (no point tooltip-ing a term on the page that already defines it).
- Skips touch-only devices (checks `(hover: hover)` — no point adding a hover tooltip nothing can hover).
- Scans every `<a href>` on the page for a link pointing at `glossary...#some-slug`.
- If `some-slug` matches a known term, it adds Bootstrap tooltip attributes (`data-bs-toggle`, `title`, etc.) and initializes a Bootstrap `Tooltip` instance on it.

So **any link to a glossary anchor anywhere on the site automatically gets a hover tooltip** — no extra markup needed beyond the link itself.

## Linking to a term from another page

```markdown
[model run](/glossary/index.qmd#model-run)
```

The slug (`model-run` here) must exactly match the `slug` field for that term in `glossary-data.json`. Get it right and the tooltip picks it up automatically per the mechanism above.
