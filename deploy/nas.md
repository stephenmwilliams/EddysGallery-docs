---
title: Deploying to the NAS
nav_order: 5
permalink: /deploy/nas/
---

# Deploying the test site to the NAS
{: .no_toc }

This guide sets up the test site on the UGREEN NAS, step by step. When you've finished, **https://eddysgallery.stephenwilliams.net** shows the new website, and only Stephen and Edwin can open it.

The site runs as three Docker containers in a Portainer stack: the website, its database, and a small updater that installs new versions of the website by itself. The **cloudflared** already running on the NAS publishes it through your existing Cloudflare Tunnel, so no ports are opened on the router. **Cloudflare Access** asks visitors for an emailed one-time code before they reach the site.

For how the pieces fit together, see [Architecture → Test site on the NAS](../../architecture/nas.html).

1. TOC
{:toc}

---

## Before you start

You'll need:

- [ ] The **Build image** action has run successfully on GitHub (repo → **Actions** → *Build image*), so `ghcr.io/stephenmwilliams/eddysgallery:latest` exists. It runs on every push to `main`.
- [ ] Admin access to **Portainer** on the NAS.
- [ ] Access to the **Cloudflare dashboard** for `stephenwilliams.net`.
- [ ] The NAS's **home-network IP address**, for example `192.168.1.20`. Give it a fixed address (a DHCP reservation on the router), so the tunnel route stays valid.
- [ ] Stephen's and Edwin's **email addresses**, for the sign-in codes.
- [ ] On the Mac: the project checked out, and the local site's database running (Postgres 17), so its content can be exported.

Do the steps in order. Steps 1 to 7 happen at home, and the site isn't reachable from the internet until **step 9**. Step 8 locks the site before step 9 opens it up.

---

## Step 1: Create the folders on the NAS

1. Open the UGOS **Files** app.
2. In the shared folder you use for Docker (for example `docker`), create a folder called **`eddysgallery`**.
3. Inside it, create three empty folders:

   | Folder | Holds |
   |:-------|:------|
   | `postgres` | the database files |
   | `media` | every uploaded image |
   | `import` | the content export, used once in step 7 |

4. Find the folder's **absolute path**: right-click `eddysgallery` → **Properties**. It looks like `/volume1/docker/eddysgallery`. Write it down. This guide calls it **`DATA_DIR`**.

{: .warning }
`postgres` must be **empty** when the stack first starts, or the database won't initialise.

---

## Step 2: Copy the content to the NAS

On the Mac, in the project folder:

1. Export the database content and images:

   ```bash
   scripts/nas/export-data.sh ./export
   ```

   This creates `export/eddysgallery-data.sql` (a few MB) and `export/media/` (about 1.2 GB).

2. Connect to the NAS share. In Finder, choose **Go → Connect to Server** and enter `smb://<nas-ip>/docker`. It mounts at `/Volumes/docker`.

3. Copy the files across:

   ```bash
   rsync -rt --progress export/media/ /Volumes/docker/eddysgallery/media/
   cp export/eddysgallery-data.sql /Volumes/docker/eddysgallery/import/
   ```

   `-rt` copies files and their dates only. Owners and permissions don't carry over SMB, and the app sets them itself when it starts. The copy takes a few minutes over Wi-Fi. Dragging the folders in Finder works too. Copy the **contents** of `export/media` into `media`, not a `media` folder inside `media`.

4. Check: `/Volumes/docker/eddysgallery/media` should contain image files directly (`.jpg`, `.webp` …), and `import` should contain `eddysgallery-data.sql`.

---

## Step 3: Generate the stack settings

Still on the Mac, using the `DATA_DIR` from step 1:

```bash
scripts/nas/make-stack-env.sh /volume1/docker/eddysgallery
cat ~/.config/eddysgallery/stack.env
```

You'll see eight lines like this:

```bash
DATA_DIR=/volume1/docker/eddysgallery
SERVER_URL=https://eddysgallery.stephenwilliams.net
POSTGRES_PASSWORD=3f9c…        # generated
PAYLOAD_SECRET=a81e…           # generated
IMAGE_TAG=latest
LAN_PORT=3080
GHCR_USER=stephenmwilliams
GHCR_TOKEN=                    # fill in: see step 4
```

Keep this window open, because you'll paste these lines into Portainer in step 5.

{: .important }
The file holds passwords, so don't commit it or share it. Re-running the script keeps the same passwords. **Never change `POSTGRES_PASSWORD`** after the first deploy, or the app is locked out of its database.

If something else on the NAS already uses port 3080, change `LAN_PORT` to a free port and use that port number everywhere below.

---

## Step 4: Let Portainer pull the image

The image is private, like the repo, so Portainer needs a read-only GitHub token.

**Create the token on GitHub:**

1. Go to **github.com → your avatar → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**.
2. **Note:** `Portainer on NAS (read packages)`.
3. **Expiration:** your choice. When it expires, Portainer can't pull updates until you replace it.
4. Tick **only `read:packages`**.
5. Click **Generate token** and copy it. It starts with `ghp_`.

**Add it to Portainer:**

1. In Portainer, open **Registries** (under *Settings* in the left menu) → **Add registry**.
2. Choose **Custom registry**.
3. Fill in:

   | Field | Value |
   |:------|:------|
   | Name | `ghcr` |
   | Registry URL | `ghcr.io` |
   | Authentication | **on** |
   | Username | `stephenmwilliams` |
   | Password | the `ghp_…` token |

4. Click **Add registry**.

**Give the same token to the updater:** paste it after `GHCR_TOKEN=` in `stack.env` (step 3), or straight into Portainer in step 5. The updater container uses it to fetch new versions of the website.

---

## Step 5: Deploy the stack

1. In Portainer, choose your environment (usually **local**) → **Stacks** → **Add stack**.
2. **Name:** `eddysgallery`.
3. **Build method:** **Web editor**.
4. Paste the whole of [`deploy/nas/docker-compose.yml`](https://github.com/stephenmwilliams/EddysGallery/blob/main/deploy/nas/docker-compose.yml) into the editor.
5. Scroll down to **Environment variables** and click **Advanced mode**. Paste the eight lines from `stack.env` (step 3), with `GHCR_TOKEN` filled in. Switch back to **Simple mode** to check that eight variables appear.
6. Click **Deploy the stack**.

Portainer pulls `postgres:17.11-alpine` and the site image, then starts both containers.

7. Go to **Containers**. Within about a minute you should see:

   | Container | State |
   |:----------|:------|
   | `eddysgallery-db-1` | running, **healthy** |
   | `eddysgallery-app-1` | running, **healthy** |
   | `eddysgallery-updater-1` | running |

   On its first start the app creates the database tables, which takes a few seconds. To watch it, click `eddysgallery-app-1` → **Logs**.

8. **Check the folders are the right ones.** Look in the NAS's `eddysgallery/postgres` folder, in UGOS Files or Finder. It should now contain database files (`PG_VERSION`, `base`, …). If it's still **empty**, `DATA_DIR` doesn't match the folder's real path. Docker quietly created new, empty folders at the wrong path instead. Fix `DATA_DIR` (see *Troubleshooting*) before going on.

{: .note }
If deploying fails with *pull access denied* or *unauthorized*, the registry from step 4 isn't being used. Check the token has `read:packages`, and that the Registry URL is exactly `ghcr.io`.

---

## Step 6: Check it on the home network

On any device at home, open **`http://<nas-ip>:3080`**, for example `http://192.168.1.20:3080`.

The new home page should load. It will be **empty**, with no paintings, because the content goes in at the next step. That's expected.

Don't sign in or create an account yet.

---

## Step 7: Load the content (once only)

{: .warning }
Do this while the site is still empty: **before** anyone signs in or creates an account on the NAS site. Loading into tables that already have rows fails with "duplicate key" errors.

1. In Portainer → **Containers**, click **`eddysgallery-db-1`**.
2. Click **Console** (the `>_` icon).
3. **Command:** `/bin/sh`. **User:** leave as `root`. Click **Connect**.
4. Paste this line and press Enter:

   ```bash
   psql -U eddysgallery -d eddysgallery -v ON_ERROR_STOP=1 -f /import/eddysgallery-data.sql
   ```

   It prints a list of `SET`, `COPY 82` (and so on) lines, and ends without an `ERROR`.

5. Check the counts:

   ```bash
   psql -U eddysgallery -d eddysgallery -c "select (select count(*) from artworks) paintings, (select count(*) from restorations) restorations, (select count(*) from media) images;"
   ```

   You should see **82** paintings, **48** restorations and **312** images, matching the Mac.

6. Type `exit` and click **Disconnect**.
7. Go to **Containers**, tick **`eddysgallery-app-1`** and click **Restart**.
8. Reload `http://<nas-ip>:3080`. The paintings, restorations and photo albums should all appear, with images.
9. Sign in at `http://<nas-ip>:3080/admin` with **the same email and password as on the Mac** (your account came across with the content).

If something went wrong, you can start again from empty. Stop the stack, delete everything inside `postgres`, start the stack, then repeat steps 6 and 7.

---

## Step 8: Lock the site with Cloudflare Access

Do this **before** step 9, so the site is never open to the public, not even for a minute.

### 8a. Turn on Zero Trust (first time only)

1. In the Cloudflare dashboard, open **Zero Trust** from the left menu.
2. If it asks you to set up, pick a **team name** (anything, for example `stephenwilliams`) and the **Free** plan. The Free plan covers up to 50 users, and adding a payment method isn't necessary for it.

### 8b. Check the email-code login is available

1. Go to **Zero Trust → Settings → Authentication**.
2. Under **Login methods**, check that **One-time PIN** is listed. If it isn't, click **Add new → One-time PIN**.

### 8c. Create the policy (who's allowed in)

1. Go to **Zero Trust → Access → Policies → Add a policy**.
2. Fill in:

   | Field | Value |
   |:------|:------|
   | Policy name | `Eddy's Gallery family` |
   | Action | **Allow** |
   | Session duration | **30 days** (how long before the code is needed again) |
   | Include → Selector | **Emails** |
   | Include → Value | Stephen's email, then Edwin's email (press Enter after each) |

3. Click **Save**.

### 8d. Create the application (what's protected)

1. Go to **Zero Trust → Access → Applications → Add an application → Self-hosted**.
2. **Application name:** `Eddy's Gallery (test site)`.
3. **Add public hostname:** subdomain `eddysgallery`, domain `stephenwilliams.net`, path left empty. Leaving the path empty protects the **whole** site, including `/admin`.
4. **Policies:** click **Select existing policies** and tick **Eddy's Gallery family**.
5. **Login methods:** make sure **One-time PIN** is enabled. Turn on **Instant Auth** if it's offered, so visitors go straight to the email-code page.
6. Leave the other settings at their defaults, click through to the end, and **Save**.

---

## Step 9: Add the route to your existing tunnel

1. Go to **Zero Trust → Networks → Tunnels**.
2. Click the tunnel your NAS's cloudflared uses. Its status should be **Healthy**. Then choose **Edit** (or **Configure**).
3. Open the **Public Hostname** tab. In newer dashboards it's called **Published application routes**. Click **Add a public hostname** (or **Add a published application route**).
4. Fill in. Newer dashboards show a single **Service URL** box, older ones a **Type** list plus a **URL** box:

   | Field | Value |
   |:------|:------|
   | Subdomain | `eddysgallery` |
   | Domain | `stephenwilliams.net` |
   | Path | *(empty)* |
   | Service URL | `http://192.168.1.2:3080`. Older dashboards: Type **HTTP**, URL `192.168.1.2:3080` |

   Type the Service URL by hand, with **no `/` at the end and no trailing space**. If you get *"Bad Configuration: … is an invalid address, ingress rules don't support proxying to a different path"*, the box contains something after the port: clear it completely and retype it.

5. Click **Add route** (older dashboards: **Save hostname**). Cloudflare creates the `eddysgallery` DNS record for you, and your other routes are unaffected.

{: .note }
**Which address to use.** Use the NAS's home-network address, not `localhost`. Inside the cloudflared container, `localhost` means that container, not the NAS. The one exception is a cloudflared container that runs with **host networking**: then `localhost:3080` works too.

{: .note }
**If the tunnel says it's managed locally** (there's no Public Hostname tab, or there's a notice about a configuration file), cloudflared is reading a `config.yml` on the NAS. Add these two lines to its `ingress:` list, **above** the final `- service: http_status:404` line, then restart the cloudflared container:
```yaml
  - hostname: eddysgallery.stephenwilliams.net
    service: http://192.168.1.20:3080
```
Then add the DNS record yourself: **DNS → Records → Add record**, type **CNAME**, name `eddysgallery`, target `<tunnel-id>.cfargotunnel.com`, **Proxied** on.

### Shortcut: let the script do steps 8 and 9

`scripts/nas/cloudflare.mjs` does 8b to 9 in one go through the Cloudflare API. It only adds the new route and keeps every existing one.

1. Create a Cloudflare API token (**My Profile → API Tokens → Create Token → Custom token**) with these permissions:
   - **Account → Cloudflare Tunnel → Edit**
   - **Account → Access: Apps and Policies → Edit**
   - **Account → Access: Organizations, Identity Providers, and Groups → Edit**
   - **Zone → DNS → Edit**, limited to `stephenwilliams.net`
2. Save `~/.config/eddysgallery/cloudflare.env` (then `chmod 600` it):

   ```bash
   CLOUDFLARE_API_TOKEN=...
   CLOUDFLARE_ACCOUNT_ID=...                # dashboard → any domain → Overview, right-hand column
   ACCESS_EMAILS=stephen@...,edwin@...
   ORIGIN_SERVICE=http://192.168.1.20:3080
   TUNNEL_NAME=...                          # only if the account has more than one tunnel
   ```

3. Run it as a dry run first. This prints the tunnel's current routes and what they'll become:

   ```bash
   DRY_RUN=1 node scripts/nas/cloudflare.mjs
   node scripts/nas/cloudflare.mjs
   ```

Delete the token afterwards if you like. It's only needed again if the route or the allowed emails change.

---

## Step 10: Test from outside

Use a phone with **Wi-Fi turned off** (mobile data), or a private browser window:

1. Open **https://eddysgallery.stephenwilliams.net**.
2. You should see a **Cloudflare sign-in page**, not the website. Enter your email and click **Send me a code**.
3. Enter the 6-digit code from the email. The home page opens, with paintings.
4. Open **/admin** and sign in with your website password.
5. **Check the lock works:** in another private window, try an email that isn't on the list. No code should arrive, and the site must not open.
6. **Check uploads work:** in the admin, add a test image under **Images**, check it appears, then delete it.

---

## Step 11: Give Edwin access

1. In the admin, go to **Users → Create new**.
2. Enter Edwin's **name**, **email** (the same one as in the Access policy) and a **password**, then **Save**.
3. Send him the link **eddysgallery.stephenwilliams.net/admin**, his password, and the [Getting started](../../user-guide/getting-started.html) guide. It explains the email code and then the password.

---

## Updating the site later

Updates install themselves:

1. Push changes to `main` on GitHub.
2. **Actions → Build image** builds a new image (about 4 minutes).
3. Within 5 minutes after that, the `updater` container notices the new image, pulls it and restarts the website with it. The site is unavailable for a few seconds while it restarts.

Content and images aren't touched. Any new database migrations run automatically when the app starts.

To see what it did, open Portainer → **Containers → eddysgallery-updater-1 → Logs**. To update straight away, use Portainer → **Stacks → eddysgallery → Update the stack** with **Re-pull image and redeploy** turned on.

{: .note }
The updater only ever updates the `app` container, which carries the label `com.centurylinklabs.watchtower.enable`. It doesn't touch the database, cloudflared or anything else on the NAS. It needs Docker's control socket to do its job, which gives it the same power over Docker as Portainer has.

{: .warning }
**Don't re-run step 7** on a site that's in use. It would clash with the content already there. To refresh the NAS from the Mac again, start from an empty `postgres` folder, as described at the end of step 7.

## Backups

All the data lives in `DATA_DIR`:

- **Database:** from the `db` console (as in step 7), run `pg_dump -U eddysgallery eddysgallery > /var/lib/postgresql/data/backup.sql`. The file appears as `postgres/backup.sql` in `DATA_DIR`.
- **Images:** `media/`.

Including `DATA_DIR` in the NAS's own backup or snapshot schedule is simplest. Stop the stack first for a guaranteed-consistent database copy.

## Troubleshooting

| What you see | What to check |
|:-------------|:--------------|
| **Cloudflare error 502 / Bad gateway** | cloudflared can't reach the app. Open `http://<nas-ip>:3080` at home. If that works, the route's Service URL is wrong (step 9), or the NAS firewall blocks port 3080. |
| **Cloudflare error 1033** | The NAS's cloudflared connector is down. In Portainer, check its container is running. |
| **Site opens with no email-code page** | The Access application (step 8d) doesn't match the hostname exactly. It must be `eddysgallery.stephenwilliams.net` with an empty path. |
| **No code arrives** | The email isn't in the policy (step 8c), or it's in the spam folder. Codes come from Cloudflare (`noreply@notify.cloudflare.com`). |
| **`app` keeps restarting / never healthy** | `app` logs. *password authentication failed* means `POSTGRES_PASSWORD` was changed after the first start. *ENOENT* or permission errors mean `DATA_DIR` isn't an absolute path, or the folders don't exist. |
| **`db` won't start: *could not change permissions* / *directory not empty*** | `postgres` wasn't empty, or the shared folder blocks permission changes. Use an empty folder, and check the share isn't restricted to a single user. |
| **Pages load but images are broken** | `media` was copied one level too deep (`media/media/…`), see step 2.4. Or the media folder isn't writable: check the `app` logs for the entrypoint's ownership warning. |
| **Images give *500* errors** (`/api/media/file/...`) | The NAS folder's own permissions (ACLs) refuse the app's user. Images built after 28 Nov 2026 detect this and run as root inside the container instead: the `app` logs say *running as root inside the container instead*. Re-pull the image (**Update the stack** with **Re-pull image**). |
| **Uploading images fails in the admin** | Same as above: `media` must be writable. Restart `app` so the entrypoint can fix its ownership. |
| **Step 7: `/import/eddysgallery-data.sql: No such file or directory`**, or the site has no images, or the NAS's `postgres` folder stays empty | `DATA_DIR` isn't the folder's real path, so Docker created empty folders somewhere else. Find the real path: in UGOS Files, right-click the folder → **Properties**, or in Portainer look at another container's **Volumes** that use the same shared folder. Then go to **Stacks → eddysgallery → Editor**, correct `DATA_DIR` under *Environment variables*, and click **Update the stack**. The database starts fresh in the right folder, so carry on from step 6. |
| **Step 7 fails with *duplicate key*** | Someone signed in or created content first. Reset as described at the end of step 7. |
| **Portainer: *pull access denied*** | Step 4: the registry entry and its `read:packages` token. Or the Build image action hasn't run yet. |
| **A new version doesn't appear** | Check **Actions → Build image** finished green, then `eddysgallery-updater-1` → **Logs**. *unauthorized* or *denied* means `GHCR_TOKEN` is missing or wrong (same token as step 4). |
| **Need the site without Cloudflare** | `http://<nas-ip>:3080` always works on the home network. |
