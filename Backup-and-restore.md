# Backup & restore

The database, configuration and the Fernet encryption key all live under `/data/`. Use the built-in backup, and keep a copy off the host.

> 📸 *Screenshot: admin Backups page with the scheduled job and the manual button.*

---

## What's in `/data/`

| Path | Content | Why it matters |
|---|---|---|
| `/data/pg/` | Embedded PostgreSQL cluster | Every user, request, achievement, profile, news, ticket, session, watchlist, audit log. |
| `/data/.pg_password` | DB password (auto-generated) | Used by the application to connect to the cluster. |
| `/data/.jwt_secret` | JWT signing key | Existing browser sessions are invalidated if you regenerate this. |
| `/data/.encryption_key` | Fernet key for encrypted settings | **Critical** — without it, every encrypted setting in the DB (API keys, webhook URLs) becomes unreadable. |
| `/data/logs/` | Rotating application logs | History of activity, useful for debugging incidents. |
| `/data/avatars/` | Profile pictures | User-supplied files. **Not included in the backup ZIP.** |

Never delete this volume to fix a problem: it holds everything above.

---

## The built-in backup tool

**Settings → Backups** produces a portable ZIP. It includes:

- A **SQL dump** of the embedded PostgreSQL (full schema + data)
- Settings, preferences, scheduled tasks and the watchlist as JSON
- The **Fernet encryption key**, so treat the ZIP as a secret
- Log files, optionally
- A manifest with the version and the list of included parts

The JWT secret and profile pictures are not included.

### Where backups go

Backups need a destination outside the data volume: mount a host folder and set `BACKUP_PATH` to it (see `docker-compose.prod.yml`). Without it, creating a backup fails.

### Manual backup

1. **Settings → Backups → Create backup now**
2. Wait for it to finish.
3. Download the ZIP, or pick it up from your `BACKUP_PATH` folder.

Keep a copy somewhere off the host (your laptop, another NAS, …).

### Scheduled backups

Automatic backups are **off by default**. Turn on the backup task in **Settings → Scheduler**: it runs every 24 hours. Set the retention in **Settings → Backups**.

> 📸 *Screenshot: scheduled backup configuration card.*

---

## Restoring from a backup

> [!WARNING]
> Do not delete your data volume to restore a backup, and do not rely on the Restore button alone: it would leave you with an empty database.

A restore has two separate layers:

- **Import & restore** in **Settings → Backups** brings back settings, preferences, scheduled tasks and the watchlist. It does **not** restore the database or the encryption key.
- **The database** (accounts, requests, achievements, …) is restored by hand, by replaying `pg_dump.sql` from the ZIP.

Follow the operator runbook: [`docs/operations/backup-restore.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/backup-restore.md). Do not run its section 5 on a running instance: it is being rewritten. If you are unsure, ask on Discord before touching anything.

On a new host, the encryption key from the ZIP must be in place **before the first start**, or encrypted settings stay unreadable. The runbook explains how.

---

## Off-host backup strategy

A backup that lives on the same host as the data is worth half what an off-host backup is worth. A non-exhaustive list of patterns:

- **Cold storage** — `rsync` your backup folder to a separate machine on a cron.
- **Cloud sync** — `rclone copy` your backup folder to S3 / B2 / Wasabi / Drive.
- **NAS Hyper Backup** — if you're on Synology, point Hyper Backup at your backup folder. Schedule daily.
- **External USB** — for LAN-only setups, automated `rsync` to an encrypted USB plugged in once a week.

Pick whichever you're comfortable maintaining. The cheapest one you'll actually run beats the perfect one you'll forget about.

---

## Drill — test the restore before you need it

Once a quarter, replay your most recent ZIP into a disposable PostgreSQL container, as described in section 4 of the [runbook](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/backup-restore.md). It never touches your running instance.

Backups you've never restored are not backups — they're hopes. Run a drill.

---

## What to read next

- [[Updating and channels]] — always back up before an upgrade
- [`docs/operations/runbook-incidents.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/runbook-incidents.md) — the disaster-recovery runbook
