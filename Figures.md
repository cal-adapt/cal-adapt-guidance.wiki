Every page with figures gets its own `figures/html/` and `figures/static/` subdirectory alongside the `.qmd` file. This is also documented in the repo README under "Figures", the two should stay in sync.

## File locations

- `figures/html/<filename>.html`: interactive Panel/Bokeh/Plotly figure, embedded in the HTML output.
- `figures/static/<filename>.png`: static image, used as both the PDF fallback and the mobile fallback.

Declare `resources: - figures/html/` in the page's YAML frontmatter so Quarto copies those files into `_site/` at build time. Without it, the interactive figure won't exist in the deployed output.

## Standard figure block

````
::: {.content-visible when-format="html"}
```{=html}
<div class="figure-container d-none d-md-block">
{{< include figures/html/<filename>.html >}}
</div>
```
![](figures/static/<filename>.png){.d-md-none fig-alt="..."}
:::
::: {.content-visible when-format="pdf"}
![](figures/static/<filename>.png){fig-alt="..."}
:::
````

- `d-none d-md-block` on the interactive figure hides it below the `md` Bootstrap breakpoint (768px, matching the mobile breakpoint in `styles.css`), so phones don't get a cramped, JS-heavy interactive chart.
- `d-md-none` on the mobile `<img>` shows it *only* below that breakpoint: the static PNG swaps in for phones.
- This mobile swap is for **charts and maps only**. Interactive data tables (itables/DT) are excluded, since a flattened table image would have unreadably small text, so tables stay as scrollable interactive HTML on mobile with no static fallback.

For a real `<iframe src="...">` embed (rather than `{{< include >}}`), put the same `d-none d-md-block` class directly on the `<iframe>` tag instead of wrapping it in a `<div>`.

**Use iframes, not `{{< include >}}`, whenever more than one Panel/HoloViz figure appears on the same page.** Bundling multiple Panel figures via `{{< include >}}` causes JS conflicts between them. Watch page size too: large bundled Bokeh/Plotly HTML inlined via `{{< include >}}` can balloon a page past 20MB and stall the browser (this happened with `uncertainty/model_uncertainty.qmd`, previously 24MB, fixed by switching to iframes).

## Crediting a source

If a figure is sourced from somewhere else (e.g. a photo or graphic pulled from a news article), credit it at the end of the caption. See [Citations](Citations#figure-captions) for the format to use.

## Gotchas

- **Only the first figure on a page** can safely use the `{#fig-...}` wrapper with `@fig-...` cross-references. Every figure after that with the same pattern triggers a Quarto "FloatRefTarget with no content" bug that double-escapes the iframe's HTML attributes and breaks its `src`. For the second figure onward: drop the `{#fig-...}` wrapper and caption manually ("Figure 2.", "Figure 3.", ...) instead of using a cross-reference.
- `<iframe>` has no `alt` attribute (that's `<img>`-only), so set its `title` instead, matching the text used in the corresponding PDF `fig-alt`, so HTML and PDF carry equivalent accessible descriptions.
- Avoid `@fig-` cross-references *inside* figure captions: same FloatRefTarget issue.

## Previewing locally

Run `make preview` from the project root. This does a full `quarto render` and then serves `_site/` with a static file server. **Don't rely on `quarto preview` alone** for checking figures: it only re-serves pages with recent changes, which can leave you looking at a stale figure without realizing it.
