# Installation guide

A detailed walkthrough for every supported deployment shape. Pick the path that matches your environment.

> 📸 *Screenshot: install paths overview — Synology DSM, Linux bare, reverse-proxy diagram.*

---

## Prerequisites

| Requirement | Notes |
|---|---|
| **Docker Engine ≥ 24** | with the Compose plugin (`docker compose`, not the legacy `docker-compose`). |
| **A volume for `/data/`** | the embedded PostgreSQL database, logs and profile pictures live there. Backups need their own host folder (`BACKUP_PATH`). Plan for ≥ 5 GB. |
| **Port `8888/tcp` reachable** | from wherever the operator browser is. Reverse-proxy with TLS in front if you expose it on the public internet. |
| **An Emby server (or compatible)** | reachable from inside the container. MediaKeeper does not run Emby — it talks to your existing instance. |
| **Architecture** | `linux/amd64` or `linux/arm64`. Multi-arch image; `armv7` is **not** built. |

That's it. Nothing else to install.

---

## Path A — Linux bare or NAS with Docker

The default shape. Works on Ubuntu, Debian, Alpine, Synology DSM (with the Container Manager package), Unraid, etc.

### A.1 Get the compose file

```sh
mkdir -p /opt/mediakeeper && cd /opt/mediakeeper
curl -O https://raw.githubusercontent.com/KeeperD93/mediakeeper/main/docker-compose.prod.yml
```

### A.2 Review the defaults

Open `docker-compose.prod.yml`. Out of the box it ships with:

- Image `ghcr.io/keeperd93/mediakeeper:beta` (`:latest` is published from v1.0.0 on)
- Port `8888:8888`
- Volume `mk_data:/data` (named volume — managed by Docker)
- `TZ=Europe/Paris`, `PUID=1024`, `PGID=100`
- `MK_DB_SCHEMA_MODE=validate` (refuses to start if migrations did not apply cleanly)
- Healthcheck pointing at `/api/health`

All sensitive variables (`JWT_SECRET_KEY`, `MK_ADMIN_USERS`, `FRONTEND_ORIGIN`, `COOKIE_SECURE`, `TRUSTED_PROXIES`, `TMDB_API_KEY`, …) ship **commented out**. See [[Configuration]] for what each does.

### A.3 Start

```sh
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml logs -f --tail=200 mediakeeper
```

Capture the admin password from the first-boot banner (see [[Quickstart]]).

### A.4 Volumes & media paths

If you plan to use the Media Manager (rename, dedupe, browse files on disk) or the subtitles pipeline, mount your media directory **with the same path inside the container**:

```yaml
services:
  mediakeeper:
    volumes:
      - mk_data:/data
      - /volume1/medias:/volume1/medias            # Synology
      # - /mnt/medias:/mnt/medias                   # generic Linux
      # - /srv/media:/srv/media                     # bare server
```

Then point MediaKeeper at the visible roots (still optional):

```yaml
    environment:
      - MEDIAKEEPER_PATH_ROOTS=/volume1/medias
```

If you don't need disk-side features, **skip this step entirely**. The portal, requests, achievements, statistics, watchlist, GDPR and all admin operations work without any media volume mounted.

---

## Path B — Synology DSM (Container Manager)

DSM 7.2+ ships **Container Manager** which understands `docker-compose.yml` directly.

1. **File Station** → create `/volume1/docker/mediakeeper/` and drop the `docker-compose.prod.yml` from the repo into it. Rename it to `docker-compose.yml`.
2. **Container Manager → Project** → *Create* → *Set path* to `/volume1/docker/mediakeeper`.
3. Set the project name (e.g. `mediakeeper`) and confirm.
4. Hit *Start*. The first run pulls the image (~700 MB compressed), bootstraps the DB and starts the app.
5. Tail the logs from Container Manager UI and capture the admin password.

> 📸 *Screenshot: DSM Container Manager project view with mediakeeper running.*

DSM particularities:

- **PUID/PGID** — adjust `PUID` to match the UID of your DSM user that owns `/volume1/medias` if you mount media. `id <user>` from SSH tells you the value.
- **Persistent encryption key** — DSM occasionally re-creates volumes on upgrades. Bind-mount the `/data` directory to a host path (e.g. `/volume1/docker/mediakeeper/data:/data`) instead of using a named volume — much safer for backups too.
- **Reverse proxy** — DSM ships its own. See [`docs/deployment/synology-dsm.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/deployment/synology-dsm.md) for the exact header/websocket configuration.

---

## Path C — Reverse proxy & TLS

Mandatory when MediaKeeper is reachable from outside your trusted LAN. Optional for LAN-only deployments (see [[Troubleshooting]] → *COOKIE_SECURE warning at boot*).

Pre-canned guides:

- **Caddy** — [`docs/deployment/caddy.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/deployment/caddy.md) — automatic Let's Encrypt, simplest
- **Nginx Proxy Manager** — [`docs/deployment/nginx-proxy-manager.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/deployment/nginx-proxy-manager.md) — GUI-driven, NAS-friendly
- **Traefik** — [`docs/deployment/traefik.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/deployment/traefik.md) — label-driven, cohabits well with other containers
- **Direct LAN (HTTP-only)** — [`docs/deployment/direct-lan.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/deployment/direct-lan.md) — trusted LAN, no TLS

Two environment variables drive the proxy integration:

```env
TRUSTED_PROXIES=127.0.0.1,172.18.0.0/16
COOKIE_SECURE=true
```

Detail in [[Configuration]] → *Reverse proxy* and in [`docs/operations/tls-deployment.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/tls-deployment.md).

---

## Path D — Build from source

For developers, custom forks, or testing pre-release branches.

```sh
git clone https://github.com/KeeperD93/mediakeeper.git
cd mediakeeper
docker compose up -d --build
```

The repo also ships `docker-compose.yml` (without `.prod`) which builds the image locally instead of pulling from GHCR. Use that file if you want to iterate on the source.

See [[Contributing and community]] for the development setup (Node 22, Python 3.12, pytest + vitest gates).

---

## What's next

- [[Configuration]] — every environment variable, with examples
- [[First steps after install]] — Emby, TMDB, viewers, watchlist
- [[Updating and channels]] — `:latest`, `:beta`, pinning
