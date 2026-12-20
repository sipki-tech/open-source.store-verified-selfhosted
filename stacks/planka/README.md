# Planka

Planka is a self-hosted, Trello-style kanban board with real-time sync and a REST API that runs on your own Postgres server.

- **Version verified:** `2.2.1`
- **Category:** Kanban Boards
- **Replaces:** ClickUp, KanbanFlow, Kanban Tool, Planview LeanKit, MeisterTask, Pipefy, SwiftKanban, Trello
- **License:** LicenseRef-Planka-Community-License-1.1
- **Peak RAM:** 1461 MB
- **Boot time:** 6s (pull: 33s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T02:09:59Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/planka#install
- **Upstream repo:** https://github.com/plankanban/planka

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/planka#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `BASE_URL` | `http://localhost:3000` | Public base URL where Planka is accessed; set to your server's public domain or IP in production. |
| `DEFAULT_ADMIN_EMAIL` | `admin@example.com` | Email address for the initial administrator account. |
| `DEFAULT_ADMIN_NAME` | `Admin` | Display name of the initial administrator account. |
| `DEFAULT_ADMIN_PASSWORD` | generate (`password`) | Initial password for the administrator account. |
| `DEFAULT_ADMIN_USERNAME` | `admin` | Username of the initial administrator account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |
| `SECRET_KEY` | generate (`hex64`) | Secret encryption key used to sign JWT access tokens and session data. |

## First run

1. Set BASE_URL in .env to your server's public URL (e.g. http://<your-server>:3000) before accessing Planka in production.
2. Open http://<your-server>:3000 in your browser and sign in using the administrator email (admin@example.com) and the password generated in DEFAULT_ADMIN_PASSWORD in .env.
3. Accept the terms and conditions on first login, then change your password under user profile settings.

## Pinned images

- `ghcr.io/plankanban/planka:2.2.1` (`sha256:125f45330853210c678fed1132bedc0912b4a11a27779b79802fbca108e069e2`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
