Citations are managed via Zotero, Better BibTex, [references.bib](https://github.com/cal-adapt/cal-adapt-guidance/blob/main/references.bib) and [citation-style.csl](https://github.com/cal-adapt/cal-adapt-guidance/blob/main/citation-style.csl). 

## Inline citations 
Once your references are added to Zotero and exported to references.bib, you can easily add inline citations using the following quarto syntax: 

For example: 
```
This sentence needs a reference [@crawleyRethinking2015]. 
This sentence needs several references [@crawleyRethinking2015; @crawleyShould2019; @bassFuture2020; @zengReview2025]. 
```

The reference list will auto-populate on the website! That’s all you have to do. 

## Figure Captions

Figures sourced from somewhere else (e.g. a photo or graphic pulled from a news article) should **not** use an inline `@citekey`. Instead, credit the source at the end of the caption in this format:

```
(source: [source name](source link))
```

For example:

> This is the figure caption (source: [ABC10](https://www.abc10.com/article/weather/extreme-heat-to-grip-northern-california-with-no-relief-in-sight/103-e46ebbe1-253b-474a-99dc-d9bc1d0e3712))

See [Figures](Figures) for how figure blocks and captions are structured.

## Permissions 

**Currently, the only people with permissions to add references to Zotero are Nicole and Justine**. If you need citations in your page or blog on the website (and you are not Justine or Nicole), you will need assistance in setting up appropriate inline citations. This is also because a Zotero plugin (Better BixTex; see section below) is used to manage the output of the `references.bib` file that holds all the reference info for the website. It’s just a lot of admin to get someone up to speed with the moving pieces for adding references via Zotero, and easy to mess up, so we have restrictive permissions at the moment. 

Additionally, the permissions are restrictive because **Zotero lacks true version control**; deleted items go to trash but can be permanently lost once trash is emptied, and there's no way to roll back to an arbitrary previous state of the library. Nicole is the admin and can add additional members as needed. 

## Citation Style

`citation-style.csl` is registered globally in `_quarto.yml` (`csl: citation-style.csl`). It applies site-wide to any page using Quarto's native citation system (`@citekey` pulling from `references.bib`) with an auto-generated bibliography.

This does **not** apply to hand-written reference lists (e.g. the "Related Resources" list on the co-production page), which are plain markdown, not generated from `references.bib`. See [Hand-written reference lists](#hand-written-reference-lists) below for the format to use there.

### Format

**In-text:** Numeric, superscript, collapsed when adjacent (`¹,²` or `¹⁻³`).

**Bibliography** (numbered in citation order):

- Author names: last name + initials, comma-separated, `&` before the last author.
- Journal articles:
  `N. Author, A., Author, B. & Author, C. (Year). Title. *Journal* (abbreviated, italicized), *Vol* (italicized)(Issue), pages. https://doi.org/...`
- Book chapters / conference papers:
  `Author (Year). Title. In Editor (Ed.), *Container Title* (pages). Publisher.`
- Falls back to DOI-as-URL when no DOI-based link is available.
- `et-al-min="21"`, `et-al-use-first="19"`: truncates to "et al." only for works with 21+ authors; first author is spelled out.

> [!NOTE]
> This is a customized/forked **Nature**-style CSL, not stock Nature. Stock Nature truncates at ~5 authors and doesn't spell out journal names in full. It's **numeric**, not author-date (APA).


## How to Cite This Page

Every page also gets an **auto-generated "how to cite this page" box** at the bottom (HTML) or as an appendix (PDF), independent of any `@citekey` references used in the page body. This is controlled in `_quarto.yml`:

- `citation: true` is set under both `format: html` and `format: pdf`, plus `appendix-cite-as: display`. This is what turns the box on and renders it inline rather than as a link.
- It uses the same `citation-style.csl`/Nature-style formatting as everything else.
- On HTML pages, a copy-to-clipboard button is added via `assets/citation-copy.js`.
- On PDF exports, `filters/pdf-citation.lua` handles rendering it correctly in LaTeX.
- `site-url` (under `website:` in `_quarto.yml`) is what lets Quarto build a working page-specific URL for the citation.

**To turn this off for a specific page** (e.g. the co-production page, which uses a hand-written reference list instead), set `citation: false` in that page's YAML frontmatter. This overrides the site-wide default just for that page.

**To set the publisher and issued date shown in the citation box**, add this to the page's YAML frontmatter (used across most `scientific-guidance` pages):

```yaml
date-modified: &date-modified "2026-07-10"
citation:
  publisher: "Cal-Adapt"
  issued: *date-modified
```

- `date-modified: &date-modified "..."` defines a YAML anchor (`&date-modified`) holding the page's last-modified date. This also drives the "Last updated" text shown elsewhere on the page.
- `issued: *date-modified` is a YAML alias that reuses that same anchor value, so the citation's issued date always matches the displayed last-modified date without having to update it in two places.
- `publisher: "Cal-Adapt"` sets the publisher field in the citation (otherwise it's left blank/inferred).
- **This date doesn't auto-update**. Update `date-modified` by hand whenever you make a meaningful edit to the page.

## Zotero AE Group Library

We have a Group Library for this website that is **organized by website page**. 

The group library is here: <https://www.zotero.org/groups/6604908/cal_adapt_ae/library>

![group_library_tree](images/group_library_tree.png)


#### Adding a new citation to Zotero

1. References with a DOI

If your reference has a DOI, you can add it automatically using Zotero's magic wand tool: paste the DOI into the box, and it will populate a new item in the library.

![zotero_magic_wand](images/zotero_magic_wand.png)

The citation key will be auto-populated as well. 

2. References **without** a DOI

If your reference does **not** have a DOI, you need to manually enter it.

First, click the New Item button and select the item type.

![zotero_manual_entry](images/zotero_manual_entry.png)

> [!NOTE]
> On Nicole's version of Zotero, *web page* is not an option in this dropdown, but you can select it from the Item Type dropdown in the *info* sidebar once you have created the item.

Then, fill out the info in the metadata about the reference in the info tab. 

![zotero_info](images/zotero_info.png)

If the author is a government organization, group/entity, company, etc., please make sure it is formatted as such: 

![zotero_entity_author](images/zotero_entity_author.png)

If the author is a **person** (i.e. a human with a first and last name), it should be formatted slightly differently. 

![zotero_person_author](images/zotero_person_author.png)

This ensures that the author name(s) is formatted correctly on the website (i.e. “Cal Adapt” versus “Adapt, Cal”) 

**For manually entered references, you need to manually select a citation key**. This is important! This is what the website uses to grab info about the citation; you reference it inline in the Quarto file, and then the website pulls the reference from the references.bib file using the key name. Make sure it’s a name that is unique and identifiable! 

For example, for a webpage published by SalsaVida in 2026 on salsa dancing, you could have the key be: `salsavida-how-to-salsa-2026`. 

#### Better BibTex 

[Better BibTex](https://retorque.re/zotero-better-bibtex/) is plugin for Zotero that enables us to output the references from Zotero into a machine-readable file that can be easily parsed by the website, and used to format our citations. 

If you have it set up correctly in Zotero, it will auto-export the `references.bib` file to the appropriate location on your local machine— your local clone of the repo. 

![better_bibtex](images/better_bibtex.png)

#### Duplicate items 
Please avoid having duplicate references with different keys. You can merge duplicate references easily in Zotero in the *Duplicate Items* tab in the Group Library. 

