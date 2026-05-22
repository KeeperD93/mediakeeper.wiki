# FAQ

Quick answers. If you don't see your question, try [[Troubleshooting]] for problem-shaped questions or open a thread on [Discussions](https://github.com/KeeperD93/mediakeeper/discussions).

> 📸 *Screenshot: the about page with version and stack info.*

---

## General

### Is MediaKeeper a replacement for Emby?

**No.** MediaKeeper is a *companion*. It needs an existing Emby instance to be useful. Think of it as an admin back-office and a viewer portal that sits in front of your Emby server.

### Does it work with Jellyfin or Plex?

Currently **Emby only**. Jellyfin is API-compatible enough that some flows would work, but it isn't a supported target — you'd hit edge cases on the streaming integration, the watchlist scan and the deep-links. Plex is not on the radar.

If Jellyfin support matters to you, [open an issue](https://github.com/KeeperD93/mediakeeper/issues) — the community is the best signal for prioritisation.

### Can I run it without an Emby server at all?

Technically yes, but you lose ~half the features (statistics, sessions, watchlist, library health). The Portal (requests, achievements, lists, daily digest, news, tickets, movie nights, chat) still works.

### What's the deal with the achievements / XP system?

A gamification layer for the people you share your server with. 160+ trophies across families (community, watching, marathons, secrets, milestones, lists), levels up to 50, a monthly leaderboard. Fully turn-key — you don't configure anything, your viewers earn XP as they use the Portal.

---

## Privacy & data

### Does MediaKeeper send any telemetry?

**No.** Outside the optional update check (`api.github.com/repos/.../releases/latest`, double opt-out — see [[Updating and channels]]), MediaKeeper makes zero outbound calls except to the services you configure explicitly (Emby, TMDB, OpenSubtitles, your own webhooks). No analytics, no SaaS, no phone home.

### Is MediaKeeper GDPR-friendly?

Yes — there's a built-in GDPR module:

- **Privacy text** — editable inline by the admin (FR + EN, TipTap rich text)
- **Per-user export** — JSON dump of every personal data the user owns
- **Self-service deletion request** — two-step process (request + grace period + admin confirmation)
- **Audit log** — every admin action on personal data is logged

The module is **opt-in** — disabled by default. **Settings → GDPR** to enable. Once enabled, the privacy tab appears in every user's Portal settings.

### Where does my data live?

Entirely in the `/data/` directory on your host (or named volume). The embedded PostgreSQL stores everything except files-on-disk (avatars, uploads). Nothing leaves the host except outbound calls you configured (Emby, TMDB, …).

---

## Operations

### How big does `/data/` get?

A typical install (small library + 20 viewers + 6 months of activity) sits between **500 MB and 2 GB**. The PostgreSQL cluster is the bulk of it; logs and backups are bounded by the rotation settings.

### What's the resource footprint?

Tested in production on a Synology DS920+ (4-core Celeron, 8 GB RAM). At idle: ~150 MB RAM, < 1% CPU. Under load (library scan, watchlist refresh, multiple sessions): peaks at 600 MB RAM, ~10% CPU. Multi-arch image runs on `linux/amd64` and `linux/arm64` (Raspberry Pi 4 / 5 work fine).

### How often should I back up?

**Daily** if you have active viewers. **Weekly** if you're the only operator and changes are rare. Always **before an upgrade**. See [[Backup and restore]].

### Can I run multiple replicas behind a load balancer?

Not currently. The embedded PostgreSQL ties the app to a single container. If horizontal scaling matters for you, the architecture would need an externalised DB — open an issue to discuss the use case.

### Does it support SSO / LDAP / OIDC?

Not directly. The auth model is currently:

- **Backoffice admin** — local username + password (single account by default; multi-admin via `MK_ADMIN_USERS`).
- **Portal viewer** — imported from Emby (Emby credentials) or created locally.

If you have a strong OIDC use case, open an issue.

---

## Versions & releases

### What's the difference between `:latest`, `:beta` and `:vX.Y.Z`?

See [[Updating and channels]]. Short version:

- `:latest` — most recent **stable** release. Default and recommended.
- `:beta` — most recent **pre-release**. Bleeding edge, expect rougher edges.
- `:vX.Y.Z` — exact, immutable. Pin this for reproducible deployments.

### How often are releases shipped?

Stable cadence is **roughly monthly** for now (pre-1.0 phase). Pre-releases (rc.N / beta.N) ship whenever a notable batch of fixes/features is ready — usually a few per month.

### Is there a public roadmap?

The [GitHub Discussions → Roadmap category](https://github.com/KeeperD93/mediakeeper/discussions/categories/roadmap) is the source of truth. Everything else (feature requests, in-flight work) is on the [Issues board](https://github.com/KeeperD93/mediakeeper/issues).

### Will MediaKeeper always be free?

**Yes.** GPL v3+ licensed. No paid tier, no enterprise edition, no "premium features" gated. The project is community-funded (donations welcome but never required).

---

## Customisation

### Can I theme the admin / portal?

**Themes** — yes, 11 built-in themes (dark / light / amoled / slate / nord / mocha / aurora / cinema / cassette / obsidian / sakura), 12 accent colours, per-user persisted. Set via **Avatar menu → Appearance**.

**Beyond themes** — custom CSS is not officially supported. You can fork the repo and modify the SPA, but you lose the auto-update path.

### Can I rebrand it?

Logos, name, banner are in `frontend/public/assets/icons/`. You can fork and swap them. The product name "MediaKeeper" itself appears in i18n strings (`mediakeeper.app`, `MediaKeeper` brand mentions) — search & replace if you really need to rename it. The GPL v3+ license allows commercial forks.

### Can I disable features I don't want?

Most features have an admin toggle in **Settings**:

- **GDPR** — off by default.
- **Achievements / XP** — partial toggles per family.
- **Chat** — global on/off, plus per-user permission.
- **Requests** — maintenance mode locks down the request system temporarily.
- **Onboarding wizard** — can be re-armed (`POST /api/onboarding/reset` from a logged-in admin).

A few are baked in (statistics, library health, watchlist) — those drive the dashboard widgets you can still hide if you don't want them visible.

---

## Stack details (for the curious)

### What's it built with?

- **Backend** — FastAPI (Python 3.12), SQLAlchemy 2.x async, Alembic, PyJWT, asyncpg
- **Frontend** — Vue 3.5, Vue Router 5, vue-i18n 11, Vite, PrimeVue, lucide-vue-next, TipTap, Chart.js
- **Database** — PostgreSQL 16 (embedded)
- **Container** — multi-arch Debian-based, `linux/amd64` + `linux/arm64`
- **CI** — GitHub Actions (pytest + vitest + ESLint + ruff + bandit + semgrep + pip-audit + npm audit + Playwright e2e)

### Where do I find the source?

https://github.com/KeeperD93/mediakeeper. Single repo, single container.

### Is the codebase AI-assisted?

Yes — the README badge says it. The architecture, decisions and review are operator-driven; code generation and refactor passes are AI-assisted. Every change goes through human review before merge.

---

## What to read next

- [[Quickstart]] — running in 5 minutes
- [[First steps after install]] — the 15-minute guided tour
- [[Contributing and community]] — Discord, Discussions, contributions
