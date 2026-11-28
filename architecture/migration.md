---
title: WordPress migration
parent: Architecture
nav_order: 3
---

# WordPress migration
{: .no_toc }

Content was moved from the old WordPress + Elementor site by a re-runnable importer: `scripts/import-wp.ts`, with modules in `scripts/wp/`.

1. TOC
{:toc}

## Sources

| Content | Where it lives in WordPress | How it's read |
|:--------|:----------------------------|:--------------|
| Paintings | `<figure>`/`<figcaption>` in the gallery page's `content.rendered` | REST `/wp/v2/pages?slug=painting-and-drawing-gallery` |
| Restorations | Elementor gallery widget (not in `content.rendered`) | Public HTML of `/photo-restoration-and-colourising/` → `e-gallery-item` links |
| Travel photos | Elementor gallery widget | Public HTML of `/travels-with-my-camera/` |
| Captions for both galleries | WordPress media library | REST `/wp/v2/media` (all pages), matched on `source_url` |
| Guides, About, Workshops | Elementor text and image widgets | REST page `content.rendered` → Lexical |

## Pipeline

```mermaid
flowchart LR
  A["WP REST API<br/>+ public HTML"] --> B["Parse<br/>figures · gallery links · page HTML"]
  M["/wp/v2/media<br/>titles + captions"] --> B
  B --> C["Infer fields<br/>title · year · place · categories"]
  C --> D["upsertMedia<br/>download original · dedupe on sourceUrl"]
  D --> E["payload.create<br/>skip if wpSourceUrl / slug exists"]
  E --> F[("Postgres + media/")]
```

### Idempotency

- **Images** are keyed on the original URL (`media.sourceUrl`). WordPress thumbnails (`-300x200`) are mapped back to the original, and `-scaled` variants are tried as fallbacks.
- **Paintings and restorations** are keyed on `wpSourceUrl`. **Albums, guides and pages** are keyed on `slug`.
- Existing records are **never updated**, so the importer can't overwrite Edwin's edits. To re-import a record, delete it first.

### Inference rules

- **Paintings:** a trailing date is split off the caption ("Ravenglass looking south – 2015" → year 2015). An ordered list of place regexes assigns a display place and a place category, and subject regexes add *People*, *Flora & still life*, *Sketches* or *Commissions & gifts*. Captions describing photos rather than paintings (charity raffle, "photograph taken…") are imported as drafts. Everything gets `status: nfs` (no public badge) and `needsReview: true`.
- **Restorations:** dates such as `23/12/1904`, `late 1930's early 1940's` and `pre 1890` are extracted and normalised ("23 December 1904", "Late 1930s early 1940s"). Place is inferred for Preston, Blackpool, Lancashire and the Isle of Man. Every old restoration is a side-by-side composite, so they go into `combined`.
- **Albums:** the single 147-photo gallery is split into seven albums by caption regex, with a catch-all *Around Britain*.
- **Guides and pages:** `htmlToRichText()` tidies the Elementor markup and converts it to Lexical:
  - bold-only short paragraphs become `<h2>` (the old site's de facto headings)
  - `span`/`font` wrappers and all attributes except `href`, `src` and `alt` are stripped
  - each `<img>` is uploaded and inserted as a Lexical `upload` node
  - an opening "quotation" plus attribution line becomes `quote`/`quoteAuthor`
  - the old "Watercolour Tools and Techniques" hub page isn't imported (it redirects to `/guides`)

## Results

| Content | Imported |
|:--------|---------:|
| Paintings | 82 (78 published, 4 drafts) |
| Categories | 8 (4 places, 4 subjects) |
| Restorations | 48 |
| Photo albums | 7 (147 photos) |
| Guides | 6 (30 inline images) |
| Pages | 2 (About, Workshops) |
| Images | 312 originals, about 1.2 GB |

Not migrated: the Events Calendar (0 events), the unused "sport" category, `new-dummy-page`, the 404 page, the one `.pptx` in the media library, and the empty video embed on the gallery page.

## Running it

```bash
DRY_RUN=1 pnpm import:wp                 # print what would be imported
pnpm import:wp                           # everything
ONLY=restorations,albums pnpm import:wp  # parts: paintings, restorations, albums, guides, pages
```

{: .note }
`payload run` doesn't pass CLI flags through to the script, which is why the options are environment variables.
