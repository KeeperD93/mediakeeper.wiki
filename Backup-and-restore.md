# Backup & restore

The database, configuration, uploads and the Fernet encryption key all live under `/data/`. Back up that directory regularly and you can recover from anything.

> 📸 *Screenshot: admin Backups page with the scheduled job and the manual button.*

---

## What's in `/data/`

| Path | Content | Why it matters |
|---|---|---|
| `/data/pg/` | Embedded PostgreSQL cluster | Every user, request, achievement, profile, news, ticket, session, watchlist, audit log. |
| `/data/.pg_password` | DB password (auto-generated) | Needed to connect to the cluster after a restore. |
| `/data/.jwt_secret` | JWT signing key | Existing browser sessions are invalidated if you regenerate this. |
| `/data/.encryption_key` | Fernet key for encrypted settings | **Critical** — without it, every encrypted setting in the DB (API keys, webhook URLs) becomes unreadable. |
| `/data/logs/` | Rotating application logs | History of activity, useful for debugging incidents. |
| `/data/backups/` | The backup ZIPs themselves | Don't back up *into* this directory — use an external destination. |
| `/data/uploads/` | Custom avatars, etc. | User-supplied files. |

The takeaway: **back up the whole `/data/` directory** and you have everything.

---

## The built-in backup tool

MediaKeeper ships an admin **Backups** page that produces a portable ZIP. It includes:

- A **SQL dump** of the embedded PostgreSQL (full schema + data)
- The **Fernet encryption key** (so encrypted settings survive a restore)
- The **JWT secret**
- The **uploads** directory
- A manifest with version + timestamp + checksum

### Manual backup

1. **Admin → Backups → Create backup now**
2. Wait for the green check.
3. Download the ZIP, or pick it up from `/data/backups/` on the host.

The download is single-click — keep it somewhere off the host (your laptop, another NAS, S3, …).

### Scheduled backups

1. **Admin → Backups → Schedule**
2. Pick a cadence (daily / weekly / monthly).
3. Set the retention (number of backups to keep on `/data/backups/` — older ones get rotated out).
4. Set the destination if you want to push to a custom path.

The scheduler keeps running as long as the container is up.

> 📸 *Screenshot: scheduled backup configuration card.*

---

## Restoring from a backup

The supported path. Validated by an automated drill in CI (`MK_DRILL_ENABLED=1`) on every release.

### Restore on the same host

1. **Stop the container** — `docker compose down`.
2. **Wipe the data volume** — careful, this is destructive: `docker volume rm mediakeeper_mk_data`.
3. **Bring the container up empty** — `docker compose up -d`. It bootstraps a new (empty) `/data/`.
4. **Open the admin → Backups → Restore** → upload the ZIP.
5. The app shuts itself down, restores the DB and the encryption key, and restarts.
6. Sign back in with whatever password was active in the backup.

### Restore on a fresh host

Same procedure, just on the new host: pull the image, start empty, restore the ZIP.

> [!IMPORTANT]
> The restore process **requires the Fernet key embedded in the backup**. If you produced the backup with a version that didn't embed it (very old versions), make sure to also copy `/data/.encryption_key` from the source host alongside the ZIP. Newer backups (v0.9.9+) embed it automatically.

The detailed operator runbook lives at [`docs/operations/backup-restore.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/backup-restore.md) and [`docs/operations/runbook-incidents.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/runbook-incidents.md).

---

## Off-host backup strategy

A self-hosted backup that lives on the same host as the data is worth half what an off-host backup is worth. A non-exhaustive list of patterns:

- **Cold storage** — `rsync` `/data/backups/*.zip` to a separate machine on a cron.
- **Cloud sync** — `rclone copy` `/data/backups/` to S3 / B2 / Wasabi / Drive.
- **NAS Hyper Backup** — if you're on Synology, point Hyper Backup at `/volume1/docker/mediakeeper/backups/`. Schedule daily.
- **External USB** — for paranoid LAN-only setups, automated `rsync` to an encrypted USB plugged in once a week.

Pick whichever you're comfortable maintaining. The cheapest one you'll actually run beats the perfect one you'll forget about.

---

## Drill — test the restore before you need it

Once a quarter, perform a real restore test:

1. Spin up a **second, isolated container** (different port, different volume — never your prod).
2. Restore your most recent ZIP into it.
3. Sign in, confirm everything looks right (users, requests, achievements, scheduled tasks).
4. Tear it down.

Backups you've never restored are not backups — they're hopes. Run a drill.

---

## What to read next

- [[Updating and channels]] — always back up before an upgrade
- [[Troubleshooting]] → *Restore failed mid-way* — recovery shortcuts
- [`docs/operations/runbook-incidents.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/runbook-incidents.md) — the disaster-recovery runbook
