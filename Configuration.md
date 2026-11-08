# Configuration

Every environment variable that MediaKeeper reads at boot, with the context an operator needs to choose a value. Grouped by intent so you can scan to the section that matches your situation.

> 📸 *Screenshot: a populated `.env` file alongside `docker-compose.prod.yml`.*

---

## How to set values

MediaKeeper reads `os.environ` at container startup. Three ways to feed it:

1. **`environment:` block in compose** — convenient, but checks into git.
2. **`env_file:` in compose** — keep secrets out of git, recommended for production.
3. **`docker run -e KEY=value`** — for one-shots.

Example of option 2:

```yaml
services:
  mediakeeper:
    image: ghcr.io/keeperd93/mediakeeper:beta
    env_file: /etc/mediakeeper.env
    # ...
```

The `.env` file then sits at `/etc/mediakeeper.env`, owned `root:root` `0600`. The container reads what it needs and ignores the rest.

---

## Core (always set)

These ship with sensible defaults but you may want to override them.

| Variable | Default | What it does |
|---|---|---|
| `TZ` | `Europe/Paris` | Timezone for logs and scheduled tasks. Standard tz names (`America/New_York`, `Asia/Tokyo`, …). |
| `PUID` | `1024` | UID the container's user is remapped to. Match it to the host user that owns your media volume. |
| `PGID` | `100` | GID the container's user is remapped to. |
| `MK_DB_SCHEMA_MODE` | `validate` (`create_all` for dev) | `validate` refuses to start if migrations did not apply cleanly. `create_all` regenerates from the SQLAlchemy models — **dev only**, never in production. |
| `MK_SEPARATE_BACKGROUND_WORKER` | `true` | Splits the web request handler and the scheduler/worker into two processes inside the container. Keep `true` in production. |

---

## Secrets (auto-generated, override if needed)

MediaKeeper auto-generates these on first boot and persists them under `/data/`. You only set them explicitly if you need:

- to roll a secret (e.g. compromised JWT key),
- to share a secret across multiple replicas (single-container deployments don't need this),
- to align with an organisation-wide secrets manager.

| Variable | Default | Persisted at | Notes |
|---|---|---|---|
| `JWT_SECRET_KEY` | auto-generated 64 bytes | `/data/.jwt_secret` | Used to sign session cookies. ≥ 32 bytes required. |
| `MEDIAKEEPER_ENCRYPTION_KEY` | auto-generated Fernet key | `/data/.encryption_key` | Encrypts sensitive settings in the DB (API keys, webhook URLs). **Back this up with your DB** — losing it means losing access to all encrypted settings. |
| `MK_ADMIN_USERS` | `admin` | not persisted | CSV of usernames allowed on the backoffice scope. The bootstrap user `admin` is on it by default. |

---

## Reverse proxy & TLS (set when behind a proxy)

Two switches drive proxy trust. Both are read once at startup; restart the container after changing them.

| Variable | Default | What it does |
|---|---|---|
| `TRUSTED_PROXIES` | empty | CSV of CIDRs or IPs allowed to set `X-Forwarded-*` headers. Empty = headers ignored (failsafe). |
| `COOKIE_SECURE` | unset | `true` forces the `Secure` flag on cookies. `false` acknowledges an intentional HTTP-only LAN deployment and silences the boot warning. Unset = auto (detected via `X-Forwarded-Proto`). |
| `COOKIE_SAMESITE` | `lax` | `lax`, `strict` or `none`. Use `none` only if you embed MediaKeeper as an iframe in a different domain. |
| `FRONTEND_ORIGIN` | auto-derived | Required only if your CORS allow-list needs to mention a specific origin. Most setups don't. |
| `VERIFY_SSL` | `true` | Whether outbound HTTPS clients (Emby, TMDB, webhooks…) verify TLS certificates. Set `false` only for short-lived debug sessions on self-signed setups. |

Detailed proxy guides: [[Installation guide]] → *Reverse proxy & TLS*.

---

## Application integrations

Optional. MediaKeeper degrades gracefully when these are missing — the corresponding feature is hidden or marked as "not configured".

| Variable | Notes |
|---|---|
| `TMDB_API_KEY` | Required for posters, search suggestions and metadata. Free tier covers a self-hosted install easily. Set it once during the onboarding wizard or via `.env`. |
| _(OpenSubtitles & Emby URL/key)_ | Set via the **Settings → Tools** admin page, persisted in the encrypted settings table. Not via env vars. |

---

## Media paths

Optional, except `BACKUP_PATH`: without it, backups fail. The others are required only if you use the Media Manager or subtitles pipeline (files-on-disk features).

| Variable | Example | Notes |
|---|---|---|
| `MEDIAKEEPER_PATH_ROOTS` | `/volume1/medias;/volume1/docker/mediakeeper/backups` | Semicolon- or comma-separated list of host paths visible to MediaKeeper. The path **must be mounted into the container at the same path** (`/volume1/medias:/volume1/medias`). Anything outside these roots is invisible to the Media Manager and the subtitles browser. |
| `BACKUP_PATH` | `/volume1/docker/mediakeeper/backups` | Required for backups: there is no default destination in the container. Must be a writable host folder, mounted at the same path. |

---

## Bootstrap & debug

Edge-case knobs you only set when you know why.

| Variable | Default | Notes |
|---|---|---|
| `MK_DEBUG` | `false` | Enables verbose logging and disables a handful of production-mode boot warnings. Never in production. |
| `MK_DISABLE_UPDATE_CHECK` | `false` | Opt out of the in-app "new version available" check. The check is also opt-out from the admin Settings, so set this only if you don't trust the admin UI to respect the toggle. |
| `DATABASE_URL` | derived from `/data/.pg_password` | Override the connection string. Useful only for multi-container deployments where the DB runs as a sibling. |

---

## Theming (in-app, no env var)

Theme, accent colour, sidebar density, particles, glow, etc. all live in the **admin Settings → Appearance** panel. Operator and viewer themes are independent. Nothing to configure here at install time.

---

## Example `.env`

A reasonable starting point for a Synology + Caddy production setup behind `mediakeeper.example.com`:

```env
# Core
TZ=Europe/Paris
PUID=1024
PGID=100

# Behind a Caddy reverse proxy listening on 443
TRUSTED_PROXIES=172.18.0.0/16
COOKIE_SECURE=true
FRONTEND_ORIGIN=https://mediakeeper.example.com

# TMDB integration
TMDB_API_KEY=your_tmdb_key_here

# Media visible to the Media Manager
MEDIAKEEPER_PATH_ROOTS=/volume1/medias

# Backup folder on the host, mounted at the same path
BACKUP_PATH=/volume1/docker/mediakeeper/backups
```

For an HTTP-only LAN deployment, drop the proxy / origin lines and acknowledge the cookies trade-off:

```env
TZ=Europe/Paris
PUID=1024
PGID=100
COOKIE_SECURE=false
TMDB_API_KEY=your_tmdb_key_here
```

---

## What to read next

- [[First steps after install]] — Emby URL, TMDB key, importing viewers
- [[Updating and channels]] — `:latest`, `:beta`, pinning
- [[Troubleshooting]] — common boot warnings and how to silence them
