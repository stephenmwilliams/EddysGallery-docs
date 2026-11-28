---
title: Running & operating
parent: Architecture
nav_order: 4
---

# Running and operating
{: .no_toc }

1. TOC
{:toc}

## Local setup (macOS)

```bash
brew install node@24 postgresql@17
export PATH="/opt/homebrew/opt/node@24/bin:$PATH"   # node@24 is keg-only
brew services start postgresql@17
createdb eddysgallery
cp .env.example .env          # fill in DATABASE_URL and PAYLOAD_SECRET
npx pnpm@10 install           # the template requires pnpm 9–11
pnpm dev                      # http://localhost:3000, admin at /admin
pnpm import:wp                # optional: pull content from the old site
```

The first visit to `/admin` asks for the first user.

## Environment variables

| Variable | Purpose |
|:---------|:--------|
| `DATABASE_URL` | Postgres connection string |
| `PAYLOAD_SECRET` | Signs auth tokens. Use a long random value (`openssl rand -hex 32`) |
| `NEXT_PUBLIC_SERVER_URL` | Public origin. Used by Payload's `serverURL`, metadata, sitemap and robots |

## Scripts

| Command | What it does |
|:--------|:-------------|
| `pnpm dev` | Dev server (Turbopack). Postgres schema changes are pushed automatically |
| `pnpm build` / `pnpm start` | Production build and serve |
| `pnpm generate:types` | Regenerate `src/payload-types.ts` after schema changes |
| `pnpm generate:importmap` | Regenerate the admin import map after adding admin components |
| `pnpm import:wp` | WordPress importer ([details](migration.html)) |
| `pnpm docs:screenshots` | Retake every screenshot in `docs/`. Needs the dev server running and Microsoft Edge installed (`BROWSER_CHANNEL=chrome` for Chrome) |
| `pnpm test` | Template integration and e2e tests (not yet adapted to this site) |

### How the documentation screenshots are made

`scripts/docs/fixtures.ts` creates a temporary admin user with a random password and one sample enquiry, and prints their IDs as JSON. `scripts/docs/screenshots.mjs` then drives Edge with Playwright: it logs in, visits each screen, outlines the relevant controls in orange and saves PNGs to `docs/*/images/`. Typing into a new journal post triggers autosave, so the script deletes that exact post afterwards. Finally the fixtures script runs again with `CLEANUP=1` to remove the user and the enquiry.

## Production checklist

{: .warning }
None of this is done yet. See [Status & next steps](../status/).

1. **Database:** managed Postgres (e.g. Neon or Supabase). Switch from dev schema push to Payload migrations (`pnpm payload migrate:create`, run `migrate` on deploy).
2. **Media storage:** `@payloadcms/storage-s3` pointed at Cloudflare R2. Add the bucket host to `images.remotePatterns`, then re-run the importer against production or copy `media/` across.
3. **Email:** an email adapter (e.g. Resend) so password resets work and an `afterChange` hook on `enquiries` can notify Edwin (`site-settings.notifyEmail`).
4. **Hosting:** Vercel, with environment variables set. Start on a staging subdomain such as `new.eddysgallery.co.uk`.
5. **DNS cutover:** lower the TTL beforehand, change only the web records (A/CNAME), and **leave the MX/SPF/DKIM records for info@ untouched**.
6. **Search:** submit `/sitemap.xml` in Google Search Console and check the redirects.

## Known technical debt

- `eslint.config.mjs` from the template imports `@eslint/eslintrc`, which isn't installed, so `pnpm lint` fails.
- `tests/` still contains the template's tests.
- No CI workflow yet.
