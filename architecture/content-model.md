---
title: Content model
parent: Architecture
nav_order: 1
---

# Content model
{: .no_toc }

Each content type is a Payload **collection** in `src/collections/`, plus one **global** in `src/globals/`. The admin labels were chosen for Edwin, so they don't always match the slugs (for example, the `artworks` collection is labelled *Paintings*).

1. TOC
{:toc}

## Relationships

```mermaid
erDiagram
  ARTWORKS }o--o{ CATEGORIES : "categories"
  ARTWORKS }o--|{ MEDIA : "images (ordered)"
  RESTORATIONS }o--o| MEDIA : "before / after / combined"
  RESTORATIONS }o--o{ MEDIA : "progress"
  PHOTO_ALBUMS ||--o{ ALBUM_PHOTO : "photos[]"
  ALBUM_PHOTO }o--|| MEDIA : "image"
  POSTS }o--o| MEDIA : "cover"
  POSTS }o--o{ ARTWORKS : "artworkCard blocks in body"
  GUIDES }o--o{ MEDIA : "upload nodes in body"
  PAGES }o--o| MEDIA : "image"
  ENQUIRIES }o--o| ARTWORKS : "artwork"
  SITE_SETTINGS }o--o| ARTWORKS : "heroArtwork"
```

## Collections

Drafts mean `versions.drafts` is on: documents have a `_status` of `draft` or `published`, and every publish keeps a version that can be restored.

| Collection (slug) | Admin label | Drafts | Purpose |
|:------------------|:------------|:------:|:--------|
| `artworks` | Paintings | ✓ | Paintings and drawings |
| `categories` | Categories | | Place and subject filters for paintings |
| `restorations` | Restorations | ✓ | Restored and colourised photographs |
| `photo-albums` | Photo albums | ✓ | Travel photography, one album per trip or place |
| `posts` | Journal | ✓ (autosave) | Blog posts |
| `guides` | Guides | ✓ | Watercolour technique guides |
| `pages` | Pages | ✓ | Standalone pages: `about`, `workshops` |
| `media` | Images | | Every uploaded image |
| `enquiries` | Enquiries | | Contact form submissions |
| `users` | Users | | Admin accounts (auth collection) |

### artworks (Paintings)

| Field | Type | Notes |
|:------|:-----|:------|
| `title` | text, required | |
| `images` | upload → media, hasMany, min 1 | The first image is the primary |
| `place`, `year` | text, number | |
| `medium` | select | Watercolour, Pen and wash, Pencil, Ink, Acrylic, Mixed media, Other |
| `widthCm`, `heightCm` | number | |
| `categories` | relationship → categories, hasMany | |
| `story` | rich text | "About this painting" |
| `status` | select (`available`, `sold`, `nfs`) | Labelled *Availability*. Uses `enumName: enum_artworks_availability` so it doesn't clash with the `_status` drafts enum |
| `price` | number | Shown only when available |
| `featured`, `needsReview` | checkbox | `needsReview` flags imported records |
| `slug` | `slugField()` | Generated from the title |
| `wpSourceUrl` | text, hidden | Importer idempotency key |

### restorations

`title`, `place`, `originalDate` (free text, e.g. "Early 1900s"), `before`, `after`, `combined`, `progress[]`, `story`, `featured`, `needsReview`, `slug`, `wpSourceUrl` (hidden).

The public page shows a **before/after slider** when both `before` and `after` are set. Otherwise it shows `after`, or the `combined` side-by-side image full width. List thumbnails crop a combined image to its right ("after") half.

### photo-albums

`title`, `place`, `date` (month picker), `intro`, `photos[]` (array of `{ image, caption }`), `cover` (defaults to the first photo), `slug`.

### posts (Journal)

`title`, `excerpt` (max 240 characters), `cover`, `body` (rich text with blocks), `topics` (select, hasMany: new-work, workshops, restoration, travels, news), `publishedAt` (set on first publish by a `beforeChange` hook), `slug`. Autosave is every 2 seconds.

### guides, pages

**guides:** `title`, `summary`, `quote`, `quoteAuthor`, `cover`, `body`, `order`, `slug`.

**pages:** `title`, `intro`, `image`, `body`, `slug`. Rendered by the catch-all `/[slug]` route.

### media (Images)

Upload collection limited to `image/*`, with a focal point. `alt` is required and labelled *Describe the image*; `credit` is optional. `sourceUrl` is hidden and used by the importer. The uploaded original is kept untouched; resized copies are WebP:

| Size | Width |
|:-----|------:|
| `thumbnail` | 400 |
| `card` | 800 |
| `large` | 1600 |
| `xlarge` | 2400 |

### enquiries

`name`, `email`, `subject` (painting, restoration, workshop, general), `artwork` (optional relationship), `message`, `status` (new, replied, closed). Admin-only access. The public form writes through a server action.

## Global: `site-settings`

Labelled *Home page & settings*. **Home page** tab: `heroEyebrow`, `heroHeading`, `heroText`, `heroArtwork`, `quote { text, author }`. **Contact & footer** tab: `contactEmail`, `notifyEmail` (not yet used), `footerNote`, `socials[]`.

## Rich text and blocks

Posts, guides and pages use `richTextWithBlocks()` (`src/fields/richText.ts`): Lexical's default features plus a `BlocksFeature` with one block, **`artworkCard`**, which references a painting. `src/components/RichText.tsx` renders Lexical JSON to JSX, with custom converters for uploads (through `next/image`) and the painting card.
