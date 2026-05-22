# First steps after install

You signed in, changed the password, walked through the onboarding wizard, you're on the dashboard. Now what? This page is the 15-minute guided tour to turn a blank install into something useful.

> 📸 *Screenshot: dashboard right after install — services panel showing Emby disconnected.*

---

## 1. Connect Emby

MediaKeeper is built around your existing Emby server. Until Emby is connected, half the surfaces (stats, watchlist, sessions, dashboard panels) show "not configured" placeholders.

1. **Settings → Tools → Emby**
2. Fill in:
   - **URL** — `http://emby.local:8096` or whichever LAN IP your Emby server listens on, e.g. `http://<emby-host>:8096`. Use the hostname or IP that the **container** can reach, not necessarily the one your browser uses.
   - **API key** — generated from Emby itself: *Dashboard → Advanced → API Keys → New API Key*. Name it `mediakeeper`.
3. Click **Test connection** — you should see a green check with the Emby version and a few stats.
4. Click **Save**.

> 📸 *Screenshot: Emby settings page with successful test.*

What happens next:

- The first **library sync** runs in the background (a few seconds to a few minutes depending on library size).
- The **dashboard** widgets start populating live data on the next refresh.
- The **statistics** view rebuilds the per-user / per-library aggregates.
- The **watchlist** scanner discovers your series and detects missing episodes.

---

## 2. Add the TMDB API key

If you skipped it in the onboarding, do it now.

1. **Settings → Tools → TMDB**
2. Paste the key. Free tier from https://www.themoviedb.org/settings/api works perfectly.
3. **Test** → **Save**.

You unlock:

- Posters in every list, hero, request, recommendation.
- The Portal's full discover catalogue (Trending, Popular, Top-rated, by Provider, …).
- The Media Manager's TMDB search & rename flow.
- The Daily Digest's curated visuals.

Without TMDB, the Portal still works but is mostly text. You really want this set.

---

## 3. (Optional) Add OpenSubtitles

For the subtitles batch download feature.

1. **Settings → Tools → OpenSubtitles**
2. Paste your API key (https://www.opensubtitles.com/en/consumers — free tier is sufficient).
3. **Test** → **Save**.

This is the only tool you can also manage from the regular Settings page later — no rush during onboarding.

---

## 4. Import your viewers (the people you share Emby with)

The Portal viewer surface needs registered users. Two paths:

### Option A — Import from Emby (recommended)

If your viewers already have Emby accounts:

1. **Users → Import users**
2. Select the Emby users you want to bring into MediaKeeper (you can skip the ones you don't want).
3. Confirm. MediaKeeper creates portal profiles linked to their Emby accounts. They sign in to the Portal with their **Emby credentials** — no extra password.

### Option B — Create local-only accounts

For viewers without Emby accounts (rare on a media-companion stack, but supported):

1. **Users → New user**
2. Pick a username, an initial password, set the access window if you want time-limited access.
3. They sign in with the username + password you just set.

> 📸 *Screenshot: Users admin page with a few imported viewers.*

---

## 5. Configure the watchlist scan (optional)

The watchlist detects missing seasons & episodes across your library. Defaults are reasonable; tune them only if you have a very large library.

1. **Watchlist → Tracking** → confirm the discovered series list.
2. **Settings → Scheduler** → review the **Watchlist scan** task cadence (default daily).

The first scan can take a while — the in-progress badge on the dashboard tells you when it's done.

---

## 6. Pick your theme (optional)

Operator-only — viewers pick their own theme in their Portal account.

1. **Avatar menu → Appearance**
2. Choose between dark / light / amoled / slate / nord / mocha / aurora / cinema / cassette / obsidian / sakura.
3. Set the accent colour (indigo is the default).
4. Toggle particles & glow effects.

Settings persist per-user, server-side.

> 📸 *Screenshot: theme picker with a mosaic of theme previews.*

---

## 7. (Optional) Customise the dashboard

The dashboard layout is fully editable.

1. Click **Customize** in the topbar (mobile) or drag widgets directly (desktop).
2. Pin, hide, reorder. Settings persist per-user.

---

## You're set

At this point MediaKeeper is wired up. Things to explore next:

- **Portal `/portal/`** — the viewer surface. Log in as one of your imported viewers in an incognito window to see what they see.
- **Achievements (Portal Settings → Trophies)** — 160+ unlockables; check what's possible and which ones your viewers are likely to chase.
- **News (admin)** — write your first announcement, schedule it.
- **Movie nights** — schedule your first shared cinema event.

For everything else: [[Configuration]] for advanced env vars, [[Backup and restore]] before you grow the install, [[Troubleshooting]] if something doesn't look right.
