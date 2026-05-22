# Updating & channels

How to move between MediaKeeper releases, how the image tags work, and how to roll back if a release misbehaves.

> 📸 *Screenshot: admin "What's new" modal after a successful update.*

---

## The four image tags

| Tag | Points at | Moves when |
|---|---|---|
| `:latest` | the most recent **stable** release (`vX.Y.Z` with no hyphen) | each stable release ships |
| `:beta` | the most recent **pre-release** (`vX.Y.Z-rc.N`, `vX.Y.Z-beta.N`, …) | each pre-release ships |
| `:vX.Y.Z` | exactly that release | **never** — immutable for reproducible deployments |
| `:X.Y` | the latest patch of the `X.Y` minor series (e.g. `:1.0`) | each patch on that minor ships |

**Pick your channel once**, then update by pulling the same tag. Most operators run `:latest` (stable, recommended). Early adopters or contributors run `:beta`. Reproducible deployments (e.g. critical infrastructure) pin `:vX.Y.Z`.

---

## Updating a running instance

The procedure is identical regardless of which tag you follow.

```sh
# 1. Pull the latest image for your channel
docker compose -f docker-compose.prod.yml pull

# 2. Re-create the container on top of the new image
docker compose -f docker-compose.prod.yml up -d

# 3. Watch the boot logs to confirm migrations applied cleanly
docker compose -f docker-compose.prod.yml logs -f --tail=200 mediakeeper
```

The new container reuses your existing `mk_data` volume, so **settings, accounts, achievements, requests, news and uploads are preserved**. The startup runs Alembic migrations automatically — look for `alembic upgrade head` finishing without errors before you stop tailing the logs.

> [!IMPORTANT]
> The `MK_DB_SCHEMA_MODE=validate` default refuses to start if the migrations did not apply. If you see a `RuntimeError: Incomplete DB schema` line, **do not switch to `create_all`** — first read [[Troubleshooting]] → *Boot fails on a missing migration*.

---

## Pinning a specific version

For reproducible deployments, replace the floating tag in `docker-compose.prod.yml`:

```yaml
services:
  mediakeeper:
    image: ghcr.io/keeperd93/mediakeeper:v1.0.0-rc.3
```

The container will keep running that exact release across reboots. Manually bump the tag when you want to update.

---

## Switching between channels

### Stable → beta

```yaml
    image: ghcr.io/keeperd93/mediakeeper:beta
```

Then `docker compose pull && up -d`. The next pre-release will pull automatically.

### Beta → stable

```yaml
    image: ghcr.io/keeperd93/mediakeeper:latest
```

Same routine. Note that the **stable tag may be older than the beta** — the upgrade path is technically a "downgrade" of the version number, but as long as the schema migrations are compatible (they're designed to be) the data is preserved.

> [!WARNING]
> If the beta line introduced **new** schema tables/columns that the older stable doesn't have, downgrading to the stable will leave those columns unused but harmless. **Going the other way** (stable that's older than the schema on disk) is generally fine; the migrations are additive. As an operator, take a backup before any channel switch — [[Backup and restore]].

---

## What the "new version available" banner does

MediaKeeper checks GitHub releases every 6 hours (when enabled). When a newer version of your **current channel** is published, a discreet banner appears in the admin topbar. Clicking it shows the changelog of every release between yours and the latest.

The check is **double opt-out**:

- **Admin Settings → Updates** → toggle off. Hides the banner and stops the polling for everyone.
- **Environment variable** `MK_DISABLE_UPDATE_CHECK=true` — hard kill from the host, useful for air-gapped or paranoid deployments.

No telemetry is sent — the check is a vanilla `GET api.github.com/repos/KeeperD93/mediakeeper/releases/latest`.

---

## Rolling back

Something went wrong after an upgrade? Roll back to the previous tag:

```yaml
    image: ghcr.io/keeperd93/mediakeeper:v1.0.0-rc.2   # whatever you ran before
```

Then `docker compose up -d`. The container restarts on the older image.

> [!IMPORTANT]
> If the failed upgrade ran new migrations, **rolling back the image alone does not roll back the schema**. The older code may then fail to start ("unexpected column", "unknown table"). The supported recovery is:
>
> 1. Restore the most recent `mk_data` backup (taken **before** the upgrade) — see [[Backup and restore]] → *Restore procedure*.
> 2. Pull the older image.
> 3. Start.
>
> This is why you always take a backup before upgrading. The runbook detail is in [`docs/operations/runbook-incidents.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/runbook-incidents.md).

---

## Watching what changed

Every release ships its own changelog inside the app: **admin sidebar → Changelog** (or the modal that auto-opens once after each update). Two surfaces are tracked independently:

- **Admin interface** — every operator-visible change
- **User portal** — every viewer-visible change

Surfaces with no entries for a given release are hidden in the timeline, so empty sections don't clutter the view.

> 📸 *Screenshot: /changelog timeline showing v1.0.0-rc.3 with surface labels.*

---

## What to read next

- [[Backup and restore]] — take one before each upgrade
- [[Troubleshooting]] — boot warnings, failed migrations, lost admin password
- [Release notes on GitHub](https://github.com/KeeperD93/mediakeeper/releases) — full per-release detail
