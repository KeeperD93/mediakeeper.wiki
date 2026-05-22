# Security hardening

MediaKeeper is a self-hosted application that handles your media library,
your users, and a handful of credentials for upstream services
(TMDB, Emby, OpenSubtitles, Discord webhooks). The defences below run
by default — you do not need to enable them. They are documented here
so operators know what the application is doing for them and how to
spot a regression in the logs.

For coordinated vulnerability disclosure, see
[SECURITY.md](https://github.com/KeeperD93/mediakeeper/blob/main/SECURITY.md).

---

## 1. Authentication and session

- **Password hashing**: bcrypt with a cost factor of 12 by default.
- **JWT signing key**: must be at least 32 bytes. The application
  refuses to start with a shorter or missing key — see
  [Configuration](Configuration) for the `JWT_SECRET_KEY` variable.
- **Login rate limiting**: failed attempts are tracked in a dedicated
  table; brute-force tracking is case-insensitive on the username.
- **CSRF protection**: double-submit cookie pattern on every
  state-changing route. The CSRF cookie lifetime is mirrored on the
  JWT cookie so a valid session always has a matching CSRF token.

## 2. Stored secrets

- API keys, webhook URLs and OAuth tokens stored in the database are
  encrypted at rest with Fernet.
- The Fernet master key is loaded once at startup. With no persistent
  key configured the application falls back to a process-local random
  buffer so signatures are still well-formed in dev/test — but
  encrypted values do not survive a restart in that mode. See
  [Configuration](Configuration) for `MEDIAKEEPER_ENCRYPTION_KEY`.

## 3. Outbound HTTP (SSRF defence)

Server-side outbound HTTP — TMDB, OpenSubtitles, Discord webhooks,
the image cache — routes through a DNS-pinned transport that pushes
DNS resolution and validation **into** the connect path. For every
outbound request:

1. The hostname is resolved to its IP literals **inside** the
   connect, not earlier.
2. Every resolved address is checked against the
   private / loopback / link-local / reserved blocklist. A single
   private answer rejects the whole set.
3. The connect targets the validated IP literal directly, so DNS
   rebinding cannot redirect httpx to ``192.168.x.x`` between an
   earlier validation and the actual TCP open.
4. The original hostname is preserved for TLS SNI and certificate
   verification, so the handshake still matches the upstream
   certificate.

Misconfigured webhook URLs and obvious SSRF payloads — userinfo
bypass (``https://discord.com@evil.com/...``), trailing-dot subdomain
tricks (``https://image.tmdb.org.evil.com/...``), IP literals in the
LAN range — fail closed. If you ever see ``UnsafeOutboundURL`` in the
application logs, something tried to reach a non-public address and
the transport refused it.

Internal calls — Emby on the LAN, NAS tooling — keep the default
backend so they can still reach ``192.168.x.x`` / ``10.x``
intentionally.

## 4. Content Security Policy

The application sets a strict CSP on every response:

- ``default-src 'self'``
- ``script-src 'self' https://www.youtube.com`` (YouTube IFrame
  Player API for the in-app cinema room)
- ``frame-src 'self' https://www.youtube-nocookie.com https://player.vimeo.com``
  (trailer lightbox embeds)
- ``img-src`` includes ``https://image.tmdb.org`` (posters) and
  ``https://img.youtube.com`` (video thumbnails)
- ``frame-ancestors 'none'`` — the application cannot be framed
- ``object-src 'none'`` — legacy ``<object>`` / ``<embed>`` blocked

If your browser logs a CSP violation, see
[Troubleshooting #10](Troubleshooting#10-browser-blocks-images--scripts-with-a-content-security-policy-violation).

## 5. CI safety net

A dedicated `Security` workflow runs on every push and weekly:

- ``pip-audit`` for Python dependency CVEs
- ``npm audit`` for the frontend dependency tree
- ``bandit`` and ``ruff S`` for static security checks
- ``semgrep`` for additional pattern-matching rules
- ``CodeQL`` for deeper semantic analysis (Python + JavaScript)

Branch protection on ``main`` requires all of those to be green before
a merge is allowed.

## 6. Reporting an issue

If you have found a vulnerability, do **not** open a public issue.
Use GitHub Private vulnerability reporting (Security tab → "Report a
vulnerability") and follow the disclosure timeline in
[SECURITY.md](https://github.com/KeeperD93/mediakeeper/blob/main/SECURITY.md).
