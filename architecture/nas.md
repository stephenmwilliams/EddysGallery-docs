---
title: Test site on the NAS
parent: Architecture
nav_order: 5
---

# Test site on the NAS
{: .no_toc }

The test site runs on a UGREEN NAS under Docker (managed with Portainer). It's published at **https://eddysgallery.stephenwilliams.net** through a Cloudflare Tunnel, behind Cloudflare Access, so only Stephen and Edwin can open it.

1. TOC
{:toc}

## How it fits together

```mermaid
flowchart LR
  U["Edwin / Stephen<br/>browser"] -- HTTPS --> CF["Cloudflare<br/>Access: email one-time code"]
  CF -- "existing Tunnel (outbound only,<br/>no router ports)" --> T
  subgraph NAS["UGREEN NAS"]
    T["cloudflared<br/>(already running,<br/>shared with other sites)"] -- "http://&lt;nas-ip&gt;:3080" --> A
    subgraph STACK["Portainer stack 'eddysgallery'"]
      A["app<br/>ghcr.io/stephenmwilliams/eddysgallery"]
      A --> D[("db<br/>Postgres 17")]
      W["updater<br/>(Watchtower)"] -. "every 5 min:<br/>new image? recreate app" .-> A
    end
    A --- M[("DATA_DIR/media")]
    D --- P[("DATA_DIR/postgres")]
  end
  GH["GitHub Actions<br/>build-image.yml"] -- "push :latest" --> R["GitHub Container Registry"]
  R -. "pull" .-> W
```

| Piece | Where |
|:------|:------|
| Docker image | `Dockerfile`: Next.js standalone server, runs as an unprivileged user. Built for `linux/amd64` by `.github/workflows/build-image.yml` on every push to `main`. |
| Stack | `deploy/nas/docker-compose.yml`: `db`, `app` and `updater`. The app listens on the NAS at port `LAN_PORT` (3080). `updater` ([Watchtower](https://github.com/nicholas-fedor/watchtower), label-scoped to `app`) polls the registry every 5 minutes and recreates `app` when `latest` changes. |
| Cloudflare | `scripts/nas/cloudflare.mjs`: adds the hostname to the **existing** tunnel's routes (others are kept), plus the DNS record and the Access policy |
| Secrets | `scripts/nas/make-stack-env.sh`: writes `~/.config/eddysgallery/stack.env` on the Mac, to paste into Portainer. Never committed. |
| Content | `scripts/nas/export-data.sh`: database (data only) and the media folder |

### Behaviour in production

- **Migrations** in `src/migrations/` run automatically when the app first starts (`prodMigrations`). In development the schema is still pushed automatically.
- **Pages are rendered on request** (`dynamic = 'force-dynamic'` in the frontend layout), so building the image needs no database. For a site this size the cost is negligible.
- **`SERVER_URL`** is read at runtime, so the same image works for the NAS and, later, production.
- **Media** lives in the mounted `/app/media` folder. On start the entrypoint gives the app user ownership of it, then drops root.

## Setting it up

The step-by-step instructions (folders, content, Portainer, Cloudflare Access and the tunnel route) are in **[Deploying to the NAS](../deploy/nas/)**. That page also covers updating, backups and troubleshooting.

## Updating

Push to `main`. The **Build image** action publishes `:latest`, and within 5 minutes the `updater` container pulls it and recreates `app`. Any new migrations run on start. Stack webhooks would be quicker, but in Portainer they are a Business Edition feature, and they would mean exposing Portainer to GitHub.
