# Purpose
This style guide standardizes voice, structure, formatting, and visual conventions across Cal-Adapt digital materials, so that a user moving between said material experiences a consistent “Cal-Adapt” brand. 

# Voice and Tone
- Write for a mixed audience: researchers, planners, and the public
  - Define technical terms on first use or link to the glossary
- Prefer active voice and short sentences, especially on landing/overview pages
- Use “Cal-Adapt” consistent in body text
- Spell out acronyms on first use per page (ex. “Analytics Engine (AE)”)

# Content Formatting Standards

## Hyperlinks
- All hyperlinks to external webpages open in a new tab
- Hyperlinks are for navigation only; they are not used as a citation mechanism (see the following section for citations)
- Standard link styling: font color blue and underlined

## References and Citations
- Citations use numbered superscripts in the body text 
- Superscripts link down to a References section at the bottom of the page, formatted similarly to Wikipedia’s reference-list convention
- Use citation-style superscripts only for referencing sources/data/literature, not general navigation (that would be a hyperlink) 
- Each page’s reference list should be numbered independently (resets per page) 

## Glossary Hover
- Glossary terms are indicated inline and show a hover tooltip/definition without navigating away from the page 
- More information can be found in the [GitHub repo WIKI Glossary page](https://github.com/cal-adapt/cal-adapt-guidance/wiki/Glossary)

## PDF Export
- Each content page includes a “Download as PDF” option, placed at the bottom of the page, next to the citations/references section

## Figures
More information can be found in the [GitHub repo WIKI Figures page](https://github.com/cal-adapt/cal-adapt-guidance/wiki/Figures)

## Jupyterhub Notebook References
- Any JupyterHub notebook references will link to the notebook’s GitHub repository page

## Data Catalog
- Link out to the STAC browser only (https://stac-browser.cal-adapt.org/#/?.language=en) 

## Disclaimer Language
- Official Cal-Adapt disclaimer language: [Cal-Adapt Disclaimer Language](https://docs.google.com/document/d/1iH0137hsD6J0l8bYBthyZTCS2zD87uwAZYA5L-GV7gU/edit?usp=sharing)
- Lives on the “Our Project” page as the canonical authoritative version
- Other pages that need disclaimer context will have it as needed in the context of that page, or can link to the “Our Project” page

## Callout Boxes
Implemented in the `cal-adapt-guidance` repo (Quarto site, deployed to analytics.cal-adapt.org). See it live on the [Guiding Principles pages](https://analytics.cal-adapt.org/scientific-guidance/guiding-principles/).

- Blue box (non-collapsible)
  - Purpose: Key takeaway, definition, “good to know”
  - Always fully visible, used when content is short enough that hiding it would cost the reader something
  - Implementation: Quarto's native `callout-note` fenced div — no custom component needed

```markdown
::: {.callout-note title="Note"}
For convenience, the citation format can be found at the bottom of the
Zenodo page and copied directly.
:::
```
Example: `general-resources/how-to-cite.qmd`. (Quarto also supports `callout-tip`, `callout-warning`, `callout-important`, `callout-caution` as related but differently-colored variants — `callout-note` is the one used for the standard blue box.)

- Orange box (collapsible)
  - Purpose: Supplementary detail, technical aside, expandable FAQ
  - Collapsed by default, expandable on click 
  - Implementation: custom HTML `<details>`/`<summary>`, styled via the `.orange-collapsable-box` class in `styles.css`

```html
<details id="box-1" class="orange-collapsable-box">
<summary class="box-title">Box 1: Choosing Variables and/or Metrics</summary>

Users need to make choices about which metrics (and underlying variables)
are appropriate for answering questions at different stages of the process...

</details>
```
Example: `scientific-guidance/guiding-principles/principle1.qmd`.

```css
.orange-collapsable-box {
  background-color: var(--bs-primary-light); /* #fbecda */
  border: 1px solid rgba(var(--bs-primary-rgb), 0.35); /* #f79226 */
}
.orange-collapsable-box > summary {
  cursor: pointer;
}
```

- Grey box (collapsible) — *in production use but not yet documented above; adding here for completeness*
  - Purpose: "Important Considerations" — background, rationale, and do's/don'ts following each Guiding Principle
  - Same collapsible pattern as the orange box, styled via `.grey-collapsable-box`

```html
<details class="grey-collapsable-box">
<summary class="box-title">Important Considerations</summary>
...
</details>
```

# Announcements
- Lives on the Blog page
  - For more information specifically on developing Blog posts, please see the [GitHub Wiki Blogs page](https://github.com/cal-adapt/cal-adapt-guidance/wiki/Blogs)  
- Format
  - Front page teaser: one brief, single-sentence description per announcement
  - Announcement page: full, more descriptive write-up, which may include hyperlinks to related pages, data, or documents
  - Author: defaults to “Cal-Adapt”
  - Tag: “Announcement” 
  - Publish date

# Reference Library
The Reference Library holds broader Cal-Adapt project references only. Topic-specific references stay on their relevant topical page (not duplicated here). 

## Examples
- Journal articles and technical reports on climate downscaling methods
- Agency/state guidance documents referenced across multiple Cal-Adapt tools (e.g. OPR adaptation planning guidance)
- Foundational papers on GCM selection or bias correction techniques
- Hydrology and sea level rise study reports
- Any citation that supports more than one topical page or the platform as a whole 

## Table Columns
- Source: Cal-Adapt or External
  - Cal-Adapt entries automatically sort to the top, highlighted in orange
- Topic: for filtering (see below)
- Description: Includes citation text
- Link (“View”): If external, link to source webpage. If Cal-Adapt, link to PDF. 

## Topic

Filter by Topic
- Adaptation Planning
- Bias Correction
- Cal-Adapt
  - References that the Cal-Adapt project team produces (such as white papers) 
- Dataset / Methodology
- GCM Selection
- General Use Projections
- Hydrology
- LOCA2-Hybrid
- Sea Level
- WRF

## Content Sourcing
- The Reference Library pulls entries from Zotero
  - For more information please visit the [Github WIKI Citations page](https://github.com/cal-adapt/cal-adapt-guidance/wiki/Citations)
- Videos / presentations / posters from Cal-Adapt live on the Media page 

## Updating the Reference Library
1. Add/edit the entry in Zotero 
  - Please ask Nicole for access to the Cal-Adapt AE Zotero Group Library 
2. Export/pull the updated reference.bib and reference-library-data.csv
3. In the CSV, populate “Topic” (semicolon-separated for multiple topics) and “Description”
  - These correspond to the key set in Zotero
  - See the topic options in the corresponding section above 
4. Commit both files to GitHub

Full in-depth instructions live in the [Github WIKI Citations page](https://github.com/cal-adapt/cal-adapt-guidance/wiki/Citations)

# Media Page

## Youtube Videos
- Presentations only (recorded talks, webinars, tutorials, demos)
  - Q&A, open discussions, or conversations are OUT OF SCOPE for posting
- Format
  - Title: Cal-Adapt: [Presentation Title] - [Event/Series], [Year]
  - Description: 
    - Brief summary 
    - Presenters
    - Event series name
    - Date
    - Resources (links) 

## Slide Decks
All Cal-Adapt presentations will be posted in PDF format 

# Points of Contact
The following folks can help you or direct you to the right person for any website updates:
- Nicole Keeney
- Justine Bui
- Neil Schroeder
- Grace Kim