# Quickstart — running in 5 minutes

Three commands and you have MediaKeeper up. This page assumes you have **Docker** and **Docker Compose** already installed on a Linux host (any distribution), a NAS (Synology DSM is supported and detailed in the [[Installation guide]]) or a desktop.

> 📸 *Screenshot: terminal pulling the GHCR image + admin dashboard opening.*

---

## 1. Grab the compose file

The repository ships a ready-to-use compose file that consumes the published GHCR image.

```sh
curl -O https://raw.githubusercontent.com/KeeperD93/mediakeeper/main/docker-compose.prod.yml
```

Or, if you cloned the repo, you already have `docker-compose.prod.yml` at the root.

---

## 2. Pull and start

```sh
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
```

On the first boot MediaKeeper auto-generates **everything sensitive** under `/data/`:

- the PostgreSQL password
- the JWT secret (≥ 32 bytes)
- the Fernet encryption key for secrets stored in the database
- an initial **admin** account with a random password printed **once** in the container logs

Tail the logs to capture the admin password immediately:

```sh
docker compose -f docker-compose.prod.yml logs -f mediakeeper | grep -A 6 "ADMIN ACCOUNT CREATED"
```

> [!IMPORTANT]
> The initial password is printed **once** and never persisted. Copy it now. If you miss it, you can regenerate one via the supported recovery CLI — see [[Troubleshooting]] → *Lost admin password*.

You should see something like:

```
============================================================
  ADMIN ACCOUNT CREATED
  Username: admin
  Password: <random-22-char-token>
  You MUST change this password on first login.
  CAPTURE THIS NOW — it is not written to /data and
  cannot be recovered from disk later.
  Lost it? See docs/operations/admin-recovery.md
  (run scripts/reset_admin from a host docker exec).
============================================================
```

---

## 3. Open the admin

Browse to **http://&lt;your-host&gt;:8888**, log in with `admin` + the password you just captured.

You will be:

1. Forced to change the password on first login.
2. Walked through a short onboarding wizard (Emby URL, TMDB API key, OpenSubtitles key, optional media folders).
3. Dropped on the dashboard.

> 📸 *Screenshot: forced password change screen, then onboarding step 1 (welcome).*

You are done. From here:

- [[First steps after install]] — connecting Emby & TMDB properly, importing your first viewers
- [[Configuration]] — `.env` variables, ports, volumes, theming
- [[Updating and channels]] — pinning a version, switching between stable & beta

---

## What's *not* in this quickstart

The compose file ships with the **media bind-mounts commented out**. MediaKeeper does not need them to run — you only mount your media directories if you plan to use the Media Manager (rename, dedupe, browse files on disk) or the subtitles pipeline. See [[Installation guide]] → *Volumes & media paths*.

Reverse-proxy with TLS is also optional — fine for trusted-LAN deployments, mandatory if you expose MediaKeeper on the public internet. See [[Installation guide]] → *Reverse proxy & TLS*.
