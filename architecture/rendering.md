---
title: Rendering, access & SEO
parent: Architecture
nav_order: 2
---

# Rendering, access and SEO
{: .no_toc }

1. TOC
{:toc}

## Public routes

All public routes live in `src/app/(frontend)/` and are React Server Components that query Payload through the Local API (`getPayloadClient()` in `src/lib/payload.ts`).

| Route | Source | Notes |
|:------|:-------|:------|
| `/` | `page.tsx` | Hero from `site-settings`; three "strands"; latest two posts |
| `/paintings` | `paintings/page.tsx` | Filters via `?category=<slug>&available=1`; chips are plain links (no client JS); masonry with CSS columns |
| `/paintings/[slug]` | `paintings/[slug]/page.tsx` | `generateStaticParams`, Open Graph image, JSON-LD `VisualArtwork`, related paintings from the first place category |
| `/restoration`, `/restoration/[slug]` | | Before/after slider (`components/BeforeAfter.tsx`, a client component) or a combined image |
| `/photography`, `/photography/[slug]` | | Albums and photo grid |
| `/journal`, `/journal/[slug]` | | |
| `/guides`, `/guides/[slug]` | | Ordered by `order` |
| `/contact` | `contact/` | `?subject=&artwork=` pre-fill; server action `sendEnquiry` |
| `/[slug]` | `[slug]/page.tsx` | Payload `pages` (`/about`, `/workshops`) |
| `/sitemap.xml`, `/robots.txt` | `sitemap.ts`, `robots.ts` | `robots` disallows `/admin` and `/api` |

## Published-only reads

{: .warning }
Payload's Local API **bypasses access control by default**. Every public query passes `overrideAccess: false`, so the collection's `read` access applies.

Draft-enabled collections use `publishedOrAuthenticated` (`src/access/index.ts`). Anonymous requests get a `where: { _status: { equals: 'published' } }` constraint; signed-in users can read drafts. `enquiries` is admin-only for every operation. The contact server action writes with the Local API's default override, after validating the input itself (required fields, email format, a length cap, and a honeypot field called `website`).

## Caching and revalidation

Pages are rendered on the server and cached by Next.js. Every content collection and the global have **`afterChange` and `afterDelete` hooks** (`src/hooks/revalidate.ts`) that call `revalidatePath('/', 'layout')`. The site is small, so any edit simply invalidates every page. Scripts that run outside Next.js pass `context.disableRevalidate`, and the hook also swallows the error when `next/cache` isn't available.

## Images

`components/Img.tsx` wraps `next/image`:

- It uses the **2400px WebP** rendition as the source when one exists, so the Next optimiser never resizes a 5,000px original on demand.
- Payload returns absolute URLs once `serverURL` is set. For locally stored files the component strips the origin, so `images.localPatterns` (`/api/media/file/**`) applies. When storage moves to R2, add the bucket's host to `images.remotePatterns`.
- `crop` applies the focal point set in the admin, and `position` overrides it (used to show the "after" half of a combined restoration image).

## SEO and redirects

- Per-page `generateMetadata` (title template `%s · Eddy's Gallery`, description, Open Graph image for paintings and posts).
- JSON-LD `VisualArtwork` on painting pages.
- **301 redirects** from every old WordPress URL in `next.config.ts`:

| Old URL | New URL |
|:--------|:--------|
| `/painting-and-drawing-gallery` | `/paintings` |
| `/travels-with-my-camera` | `/photography` |
| `/photo-restoration-and-colourising` | `/restoration` |
| `/about-me` | `/about` |
| `/watercolour-tools-and-techniques` | `/guides` |
| `/<guide-slug>` (6 guides) | `/guides/<guide-slug>` |
| `/events/*` | `/workshops` |
| `/home` | `/` |

`/wp-content/uploads/*` image URLs aren't redirected yet. See [status](../status/).

## Admin customisation

- `admin.components.beforeDashboard` → `components/admin/Welcome.tsx`: a greeting, three quick actions, and counts of new enquiries, paintings that need checking and draft posts (server component using `payload.count`).
- `admin.components.graphics.Icon/Logo` → `components/admin/Brand.tsx`: the watercolour blot and wordmark.
- Collections are grouped as **Content**, **Inbox** and **Settings**, with descriptions and field help text written for Edwin. Importer-only fields are `admin.hidden`.
- `admin.preview` on each draft-enabled collection links to the public URL. Draft preview isn't wired up yet, so previewing a never-published document returns 404.
