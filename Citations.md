Citations are managed via Zotero, Better BibTex, [references.bib](https://github.com/cal-adapt/cal-adapt-guidance/blob/main/references.bib) and [citation-style.csl](https://github.com/cal-adapt/cal-adapt-guidance/blob/main/citation-style.csl). 

## Inline citations 
Once your references are added to Zotero and exported to references.bib, you can easily add inline citations using the following quarto syntax: 

For example: 
```
This sentence needs a reference [@crawleyRethinking2015]. 
This sentence needs several references [@crawleyRethinking2015; @crawleyShould2019; @bassFuture2020; @zengReview2025]. 
```

The reference list will auto-populate on the website! That’s all you have to do. 

## Permissions 

**Currently, the only people with permissions to add references to Zotero are Nicole and Justine**. If you need citations in your page or blog on the website (and you are not Justine or Nicole), you will need assistance in setting up appropriate inline citations. This is also because a Zotero plugin (Better BixTex; see section below) is used to manage the output of the `references.bib` file that holds all the reference info for the website. It’s just a lot of admin to get someone up to speed with the moving pieces for adding references via Zotero, and easy to mess up, so we have restrictive permissions at the moment. 

Additionally, the permissions are restrictive because **Zotero lacks true version control**; deleted items go to trash but can be permanently lost once trash is emptied, and there's no way to roll back to an arbitrary previous state of the library. Nicole is the admin and can add additional members as needed. 

## Citation Style

`citation-style.csl` is registered globally in `_quarto.yml` (`csl: citation-style.csl`). It applies site-wide to any page using Quarto's native citation system (`@citekey` pulling from `references.bib`) with an auto-generated bibliography.

This does **not** apply to hand-written reference lists (e.g. the "Related Resources" list on the co-production page).

### Format

**In-text:** Numeric, superscript, collapsed when adjacent (`¹,²` or `¹⁻³`).

**Bibliography** (numbered in citation order):

- Author names: last name + initials, comma-separated, `&` before the last author.
- Journal articles:
  `N. Author, A., Author, B. & Author, C. (Year). Title. *Journal* (abbreviated, italicized), *Vol* (italicized)(Issue), pages. https://doi.org/...`
- Book chapters / conference papers:
  `Author (Year). Title. In Editor (Ed.), *Container Title* (pages). Publisher.`
- Falls back to DOI-as-URL when no DOI-based link is available.
- `et-al-min="21"`, `et-al-use-first="19"` — truncates to "et al." only for works with 21+ authors; first author is spelled out.

> [!NOTE]
> This is a customized/forked **Nature**-style CSL, not stock Nature — stock Nature truncates at ~5 authors and doesn't spell out journal names in full. It's **numeric**, not author-date (APA).

## Zotero AE Group Library

We have a Group Library for this website that is **organized by website page**. 

The group library is here: <https://www.zotero.org/groups/6604908/cal_adapt_ae/library>

<img width="367" height="394" alt="group_library_tree" src="https://github.com/user-attachments/assets/f9239d00-af89-4b73-8e62-0cd9cefe4c3f" />


#### Adding a new citation to Zotero

1. References with a DOI

If your reference has a DOI, you can add it automatically using Zotero's magic wand tool: paste the DOI into the box, and it will populate a new item in the library.

<img width="570" height="122" alt="zotero_magic_wand" src="https://github.com/user-attachments/assets/24695986-f50f-4c12-9e54-dd0ddea5b697" />

The citation key will be auto-populated as well. 

2. References **without** a DOI

If your reference does **not** have a DOI, you need to manually enter it.

First, click the New Item button and select the item type.

<img width="171" height="256" alt="zotero_manual_entry" src="https://github.com/user-attachments/assets/82e23c51-4008-49f9-8d4f-8ed53863f8a6" />

> [!NOTE]
> On Nicole's version of Zotero, *web page* is not an option in this dropdown, but you can select it from the Item Type dropdown in the *info* sidebar once you have created the item.

Then, fill out the info in the metadata about the reference in the info tab. 

<img width="303" height="417" alt="zotero_info" src="https://github.com/user-attachments/assets/026f854f-3fff-4930-8667-dbe486f80ad8" />

If the author is a government organization, group/entity, company, etc., please make sure it is formatted as such: 

<img width="519" height="55" alt="zotero_entity_author" src="https://github.com/user-attachments/assets/2b83245f-8271-41d8-9140-eb66f5be253f" />

If the author is a **person** (i.e. a human with a first and last name), it should be formatted slightly differently. 

<img width="317" height="96" alt="zotero_person_author" src="https://github.com/user-attachments/assets/728aafe2-8139-4b22-a028-0a6b7c0a37c5" />

This ensures that the author name(s) is formatted correctly on the website (i.e. “Cal Adapt” versus “Adapt, Cal”) 

**For manually entered references, you need to manually select a citation key**. This is important! This is what the website uses to grab info about the citation; you reference it inline in the Quarto file, and then the website pulls the reference from the references.bib file using the key name. Make sure it’s a name that is unique and identifiable! 

For example, for a webpage published by SalsaVida in 2026 on salsa dancing, you could have the key be: `salsavida-how-to-salsa-2026`. 

#### Better BibTex 

[Better BibTex](https://retorque.re/zotero-better-bibtex/) is plugin for Zotero that enables us to output the references from Zotero into a machine-readable file that can be easily parsed by the website, and used to format our citations. 

If you have it set up correctly in Zotero, it will auto-export the `references.bib` file to the appropriate location on your local machine— your local clone of the repo. 

<img width="1046" height="302" alt="better_bibtex" src="https://github.com/user-attachments/assets/d0c918ba-f22c-4708-a8c3-9c8c62bc5aba" />

#### Duplicate items 
Please avoid having duplicate references with different keys. You can merge duplicate references easily in Zotero in the *Duplicate Items* tab in the Group Library. 

