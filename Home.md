# MediaKeeper Wiki

Welcome! MediaKeeper is the **self-hosted companion** that turns an Emby instance into a polished product for both you (the operator) and the people you share it with.

> 📸 *Screenshot: hero composite — admin dashboard left, portal viewer right.*

---

## What is MediaKeeper?

A **single Docker container** that runs alongside your Emby server and adds two surfaces in one app:

- **🛠️ Admin back-office** — manage your library, spot duplicates, watch activity, handle subtitles, run health checks, ship requests, see statistics.
- **🎬 Portal viewer** — a friendly, gamified browser for the people you share Emby with: catalogue, requests, achievements, lists, daily digests, shared movie nights.

Embedded PostgreSQL 16, no external database to manage, no SaaS dependency.

---

## Why this wiki?

The [README](https://github.com/KeeperD93/mediakeeper#readme) tells you *what* MediaKeeper is. This wiki tells you *how to live with it* — from the first `docker compose up` to keeping it healthy in production.

If you're new, start with **[Quickstart](Quickstart)**. If you want every option, jump to the **[Installation guide](Installation-guide)**.

> 📸 *Screenshot: wiki landing visual — admin sidebar overview.*

---

## I want to…

| Goal | Where to go |
|---|---|
| 🚀 Get it running right now | [[Quickstart]] |
| 🧩 Pick between Synology / bare Linux / reverse proxy setups | [[Installation guide]] |
| 🎛️ Configure the `.env`, ports, volumes, theming | [[Configuration]] |
| 🎉 Connect Emby & TMDB after a fresh install | [[First steps after install]] |
| 📦 Upgrade to a new release or roll back | [[Updating and channels]] |
| 💾 Back up & restore the database and uploads | [[Backup and restore]] |
| 🐛 Something is broken | [[Troubleshooting]] |
| ❓ Quick question | [[FAQ]] |
| 🤝 Talk to the community / contribute | [[Contributing and community]] |

---

## Current release line

MediaKeeper is on its **`v1.0.0-rc.x`** pre-release line, just ahead of the first stable `v1.0.0`.

- **Stable channel** (`:latest`) — published once the rc.x line is locked in. Recommended for most users when it lands.
- **Pre-release channel** (`:beta`) — every `v1.0.0-rc.x` release. Use it today to try the upcoming version.
- **Pinned** (`:vX.Y.Z`) — immutable. Pin this for reproducible deployments.

Detail on channels & how to switch between them: [[Updating and channels]].

---

## Architecture in one diagram

```
┌──────────────────────────┐         ┌──────────────────────────┐
│        Browsers          │         │     Emby (your server)   │
│  (admin + portal users)  │ ◀────▶ │   any reachable instance │
└────────────┬─────────────┘         └────────────┬─────────────┘
             │                                      │
             ▼                                      │
┌────────────────────────────────────────────────────┴────────┐
│                MediaKeeper container                         │
│   ┌──────────────────┐   ┌──────────────────┐                │
│   │ FastAPI backend  │ ◀ │ Vue 3 SPA bundle │                │
│   │  + Vue served    │   │  (built-in /app) │                │
│   │  on port 8888    │   └──────────────────┘                │
│   └──────────┬───────┘                                       │
│              ▼                                               │
│   ┌──────────────────┐                                       │
│   │ PostgreSQL 16    │ ← /data volume (DB, logs, backups)    │
│   └──────────────────┘                                       │
└──────────────────────────────────────────────────────────────┘
```

One container, one volume, one port. Reverse-proxy with TLS in front if you expose it on the public internet (see [[Installation guide]] → "Reverse proxy & TLS").
