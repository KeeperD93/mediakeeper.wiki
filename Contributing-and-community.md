# Contributing & community

MediaKeeper is open source and community-friendly. Whether you want to file a bug, suggest a feature, ship a PR or simply ask a question, here is where to do what.

> 📸 *Screenshot: GitHub discussions homepage.*

---

## Where to talk

| Channel | Best for |
|---|---|
| **[GitHub Discussions](https://github.com/KeeperD93/mediakeeper/discussions)** | Questions, ideas, "how do I…", roadmap input |
| **[GitHub Issues](https://github.com/KeeperD93/mediakeeper/issues)** | Bug reports, concrete feature requests, regressions |
| **Discord** | Realtime chat, casual help. *Invite link in the README header.* |

Quick guidance:

- **Confused?** → Discussions. No judgement; it helps everyone when answers are public.
- **It crashed / leaked / regressed.** → Issue. Use the bug-report template; include the version (`docker exec mediakeeper cat /app/backend/api/changelog.py | grep APP_VERSION`), the last 500 log lines, and the steps to reproduce.
- **I want X.** → Issue with the feature-request template. Explain the problem you're solving more than the solution you'd like.

---

## Reporting a security issue

**Do not open a public issue.** Read [SECURITY.md](https://github.com/KeeperD93/mediakeeper/blob/main/SECURITY.md) — it documents the private disclosure path. Critical issues get a coordinated fix and a credit in the changelog.

---

## Contributing code

The repo's [CONTRIBUTING.md](https://github.com/KeeperD93/mediakeeper/blob/main/CONTRIBUTING.md) is the source of truth. A short summary:

### Dev environment

- **Node 20+** (Node 22 LTS recommended) for the frontend
- **Python 3.12** for the backend
- **Docker** for end-to-end testing

```sh
git clone https://github.com/KeeperD93/mediakeeper.git
cd mediakeeper
docker compose up -d --build           # full-stack via the dev compose
# OR
cd frontend && npm install && npm run dev   # SPA only
cd backend && pip install -r requirements.txt && uvicorn main:app --reload  # backend only
```

### Conventions

- **Commit messages** — Conventional Commits, types `feat / fix / refactor / perf / docs / style / test / build / ci / chore / revert`. `security:` is rejected — use `fix(security):`. Enforced by commitlint in CI.
- **Branches** — `feat/<scope>`, `fix/<scope>`, `chore/<scope>`, `docs/<scope>`.
- **PRs** — title in English, body in English. Test plan with checkboxes. Squash merge only.
- **Tests** — every new endpoint gets a pytest. Every new composable / critical component gets a vitest. CI gates: pytest + vitest + ESLint + ruff + bandit + semgrep + pip-audit + npm audit + Playwright e2e.
- **Code style** — Prettier for frontend, ruff format for Python. CI is strict, run the formatters before pushing.

### Project-specific rules

The repo enforces a custom `Rules.md` covering i18n, design tokens, file size limits, separation of concerns, error handling, accessibility, etc. The full document lives in the repo. The CI catches the most-broken stuff; reviewers catch the rest.

---

## Translation

The app is fully internationalised — French and English are first-class today. New languages are welcomed:

- Frontend i18n lives in `frontend/src/locales/<lang>.json` (key/value JSON).
- Backend `Accept-Language` is parsed for TMDB metadata and for the changelog surface.

To add a new language:

1. Fork the repo.
2. Copy `frontend/src/locales/en.json` → `frontend/src/locales/<your-locale>.json`.
3. Translate. Keep the keys identical — `npm run i18n:check` will fail if you drop one.
4. Open a PR.

The maintainer doesn't speak every language — translations are reviewed for completeness and consistency, not for stylistic accuracy. Native speakers are trusted to know best.

---

## Donations

MediaKeeper is and will remain **free and GPL v3+**. If you want to support the project financially, the README has the latest links (GitHub Sponsors, Buy Me a Coffee, etc.). Donations are optional and never gated to any feature.

---

## Code of conduct

The project follows the standard [Contributor Covenant Code of Conduct](https://github.com/KeeperD93/mediakeeper/blob/main/CODE_OF_CONDUCT.md). Be kind, be patient, leave egos at the door. We're all here because we want MediaKeeper to be good.

---

## What to read next

- [GitHub repo](https://github.com/KeeperD93/mediakeeper)
- [CONTRIBUTING.md](https://github.com/KeeperD93/mediakeeper/blob/main/CONTRIBUTING.md)
- [Latest releases](https://github.com/KeeperD93/mediakeeper/releases)
- [Roadmap discussions](https://github.com/KeeperD93/mediakeeper/discussions/categories/roadmap)
