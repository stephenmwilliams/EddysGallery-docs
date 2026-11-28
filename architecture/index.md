---
title: Architecture
nav_order: 3
has_children: true
permalink: /architecture/
---

# Architecture
{: .no_toc }

How the Eddy's Gallery website is built. Written for developers. If you're Edwin, the [user guide](../user-guide/) is the place to start.

1. TOC
{:toc}

## Overview

The site is **one Node.js application**: a [Next.js](https://nextjs.org) (App Router) front end with [Payload CMS 3](https://payloadcms.com) installed inside it. Payload provides the admin UI at `/admin`, authentication, uploads, the REST and GraphQL APIs, and a typed **Local API** that the public pages call directly, with no HTTP round trip.

```mermaid
flowchart TB
  V["Visitors<br/>phone · desktop"] --> SITE
  E["Edwin<br/>browser · tablet"] --> ADMIN
  subgraph APP["Next.js app (one deploy)"]
    SITE["Public site<br/>src/app/(frontend)<br/>React Server Components"]
    ADMIN["Payload admin + API<br/>src/app/(payload)<br/>/admin · /api"]
    SITE -- "Local API (in-process)" --> PAYLOAD[("Payload core<br/>collections · access · hooks")]
    ADMIN --> PAYLOAD
  end
  PAYLOAD --> DB[("Postgres 17<br/>@payloadcms/db-postgres")]
  PAYLOAD --> FILES[("Uploads<br/>local ./media → R2 planned")]
  PAYLOAD -. "planned" .-> MAIL["Email adapter<br/>enquiry alerts"]
  PAYLOAD -. "later" .-> STRIPE["Stripe<br/>shop"]
  WP["Old WordPress site<br/>REST API"] -. "scripts/import-wp.ts" .-> PAYLOAD
```

## Stack

| Layer | Choice | Version | Notes |
|:------|:-------|:--------|:------|
| Runtime | Node.js | 24 LTS | `engines` allows 22.23+ |
| Framework | Next.js (App Router) | 16.4 | React 19.2, Turbopack in dev |
| CMS | Payload | 3.94 | Installed into the Next app via `withPayload` |
| Database | Postgres | 17 | `@payloadcms/db-postgres` (Drizzle). Schema is pushed automatically in dev; migrations are needed for production |
| Rich text | Lexical | via `@payloadcms/richtext-lexical` | Custom "Painting card" block |
| Images | sharp | 0.35 | Payload generates 400/800/1600/2400px WebP sizes; `next/image` serves responsive `srcset` |
| Package manager | pnpm | 10 | Pinned through `packageManager` in `package.json` |
| Fonts | Libre Caslon Display & Text, Figtree, IBM Plex Mono | | Self-hosted through `next/font/google` |

### Why Payload

The brief was React and Node, plus an admin that Edwin can use without help. Payload generates a polished admin UI and API from the content schema, so the effort went into the public site and the content model rather than CRUD screens. It runs inside the same Next.js app, is open source and self-hosted, and has an official ecommerce plugin with a Stripe adapter for the planned shop (still in beta at the time of writing).

## Repository layout

```text
src/
  app/
    (frontend)/        public site: pages, layout, styles.css, sitemap, robots
    (payload)/         Payload admin + API routes (generated, rarely edited)
  collections/         content model: one file per collection
  globals/             SiteSettings (home page text, contact details)
  blocks/              Lexical blocks (ArtworkCard)
  fields/              shared field builders (rich text with blocks)
  access/              access-control helpers
  hooks/               revalidation hooks
  components/          React components (public) and components/admin (dashboard, branding)
  lib/                 Local API helpers, formatting, nav links
  payload.config.ts    Payload configuration
  payload-types.ts     generated types (pnpm generate:types)
scripts/
  import-wp.ts         WordPress → Payload importer (entry point)
  wp/                  importer modules: helpers, paintings, restorations, albums, pages
  docs/                documentation screenshot tooling
docs/                  this documentation (GitHub Pages, Jekyll + Just the Docs)
```

## More detail

- [Content model](content-model.html): every collection and its fields
- [Rendering, access & SEO](rendering.html): routes, published-only reads, caching, images, redirects
- [WordPress migration](migration.html): how the importer works and the decisions it makes
- [Running & operating](operations.html): local setup, scripts, environment variables, deployment plan
