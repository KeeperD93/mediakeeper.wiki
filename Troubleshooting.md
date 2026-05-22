# Troubleshooting

Top issues operators hit, with the fix or the workaround for each. Search the page (`Ctrl+F`) for the message you're seeing.

> 📸 *Screenshot: container logs panel with a typical warning highlighted.*

---

## 1. I lost the initial admin password

The first-boot banner prints the admin password once on `stdout` and never persists it. If you missed the capture, the supported recovery is a CLI helper.

### Reset from the host

```sh
docker exec -w /app/backend mediakeeper \
    python -m scripts.reset_admin --username admin
```

You get a fresh random password printed on stdout. The new password forces a password change on the next login and **invalidates every existing JWT session** for that account.

Exit codes:

| Code | Meaning |
|---|---|
| `0` | Reset succeeded. New password on stdout. |
| `1` | User does not exist. Check the spelling. |
| `2` | User exists but is not a backoffice admin. |

Full procedure: [`docs/operations/admin-recovery.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/admin-recovery.md).

---

## 2. `COOKIE_SECURE is unset and TRUSTED_PROXIES is empty` warning at boot

You're in production-like mode without a TLS signal. Three options:

| Situation | Fix |
|---|---|
| **Reverse proxy with HTTPS in front** | Set both `TRUSTED_PROXIES=<your-proxy-cidr>` and `COOKIE_SECURE=true`. Restart. |
| **HTTP-only on a trusted LAN** | Set `COOKIE_SECURE=false` explicitly. Acknowledges the trade-off and silences the warning. Don't use this on any host reachable from the public internet. |
| **Dev/local** | Set `MK_DEBUG=true`. Also silences the warning, plus enables verbose logs. |

Detail in [`docs/operations/tls-deployment.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/tls-deployment.md).

---

## 3. Boot fails on a missing migration

```
RuntimeError: Incomplete DB schema. Missing tables: ...
```

The `MK_DB_SCHEMA_MODE=validate` default refuses to start when the schema is incomplete. Causes:

- You upgraded to a version whose migrations did not apply (interrupted boot, container killed mid-migration, …).
- You restored an old DB into a newer image without running migrations first.

### Recovery

```sh
docker compose -f docker-compose.prod.yml logs --tail=200 mediakeeper | grep -i alembic
```

Look at the **last successful** migration line. If a migration failed, you'll see the error. From there:

1. **Take a backup of `/data/`** (the embedded Postgres) — don't try to fix anything without one.
2. Run the migration manually inside the container:
   ```sh
   docker exec -it mediakeeper bash -lc 'cd /app/backend && alembic upgrade head'
   ```
3. Restart the container.

Do **not** switch to `MK_DB_SCHEMA_MODE=create_all` as a "quick fix" — that mode regenerates from the SQLAlchemy models and can silently lose data on existing tables. The `validate` default is the safe choice.

---

## 4. Login error shows `[object Object]`

Fixed in `v1.0.0-rc.2`. If you still see this, you're on an older version — pull the latest `:beta` or `:latest`. The error renderer now extracts a readable code (e.g. `validation_failed`, `invalid_credentials`) from Pydantic 422 responses.

---

## 5. Onboarding wizard refuses to complete with `folders_not_configured`

Fixed in `v1.0.0-rc.3`. Media folders are now optional at completion time — you can finish the wizard with zero folders configured and declare them later via Settings → Folders.

If you're on an older version: open the **Folders** step of the wizard, add at least one entry (any path — `/data` works), and click **Next**. Then the **Launch MediaKeeper** button finishes the wizard.

---

## 6. Onboarding wizard opens on top of the forced password change screen

Fixed in `v1.0.0-rc.3`. The wizard now only mounts once `must_change_password` is cleared, so the password change screen owns the screen first.

If you're on an older version, run the SQL workaround from inside the container:

```sh
docker exec mediakeeper bash -lc 'export PGPASSWORD=$(cat /data/.pg_password); psql -h localhost -U mediakeeper -d mediakeeper_db -c "UPDATE users SET must_change_password=false WHERE username='\''admin'\'';"'
```

Then refresh the browser and change the password manually from **Settings → Account → Change password**.

---

## 7. Port `8888` is already in use

```
Error: bind: address already in use
```

Edit `docker-compose.prod.yml`:

```yaml
ports:
  - "8889:8888"   # left: host port (change this) — right: container port (leave alone)
```

`docker compose up -d` again. MediaKeeper is then reachable on `http://<host>:8889/`.

---

## 8. The portal shows old data even after a library change in Emby

MediaKeeper caches Emby data (sessions, library counts, posters) to keep the dashboard snappy. The cache is refreshed every few minutes. Force a sync:

- **Settings → Scheduler → Emby periodic sync** → **Run now**
- Or restart the container — every cache is rebuilt at boot.

If the data is **still** stale after a sync, the Emby integration is probably misconfigured (URL or API key) — re-test the connection from **Settings → Tools → Emby**.

---

## 9. Emby connection test passes but no library appears

Usually one of two things:

- **The API key has insufficient permissions.** Recreate it in Emby with admin scope.
- **The container can't reach Emby on the URL you set.** Sanity check from inside the container:

  ```sh
  docker exec mediakeeper curl -sI http://<your-emby-host>:8096/System/Info | head -5
  ```

  If that fails, fix the network reachability (Docker network, firewall, hostname resolution) before troubleshooting in the UI.

---

## 10. Browser blocks images / scripts with a Content-Security-Policy violation

The shipped CSP allows: `'self'` plus YouTube IFrame API for scripts, `'self'` plus Google Fonts for styles, `'self'` plus TMDB / Imgur for images. Any custom integration that loads from other origins will be blocked.

Workflow:

1. Set `MK_CSP_MODE=report-only` and restart.
2. Open the browser console, reload the page, observe the blocked origins.
3. Add the missing origins to the CSP (custom policy via `MK_CSP_EXTRA_*` env vars — see [`docs/operations/tls-deployment.md`](https://github.com/KeeperD93/mediakeeper/blob/main/docs/operations/tls-deployment.md)).
4. Switch back to enforced mode (`MK_CSP_MODE=enforce`).

---

## 11. The container is healthy but the web UI hangs

Check the worker process — MediaKeeper splits the web request handler and the scheduler into two processes:

```sh
docker exec mediakeeper ps aux | grep -E '(uvicorn|worker)'
```

You should see two `mkuser` processes. If only one is running, set `MK_SEPARATE_BACKGROUND_WORKER=false` temporarily as a workaround and report the issue — that split is the production default.

---

## 12. Backup restore fails with `Decryption error`

The backup ZIP requires the **Fernet encryption key** to decrypt the stored settings during restore. The key is auto-embedded in the ZIP for backups produced after v0.9.9. Older backups don't embed it — you must also copy `/data/.encryption_key` from the original host before restoring.

Detail in [[Backup and restore]] → *Restore procedure*.

---

## When all else fails

- **Open an issue** — https://github.com/KeeperD93/mediakeeper/issues
- **Ask on Discussions** — https://github.com/KeeperD93/mediakeeper/discussions
- Attach: the container logs (`docker compose logs --tail=500 mediakeeper > log.txt`), your `docker-compose.prod.yml` (redact secrets), the MediaKeeper version (from the admin About page or `docker exec mediakeeper cat /app/backend/api/changelog.py | grep APP_VERSION`).
