# Wekan

Wekan is an open-source, self-hosted alternative to Trello with kanban boards and LDAP login on your own servers.

- **Version verified:** `12.77`
- **Category:** Kanban Boards
- **Replaces:** ClickUp, KanbanFlow, Kanban Tool, Planview LeanKit, MeisterTask, Pipefy, SwiftKanban, Trello
- **License:** MIT
- **Peak RAM:** 1902 MB
- **Boot time:** 30s (pull: 97s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T16:02:21Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/wekan#install
- **Upstream repo:** https://github.com/wekan/wekan

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/wekan#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ROOT_URL` | `http://localhost:8080` | Public URL where WeKan is reached (e.g. http://<your-server>:8080 or https://wekan.example.com); set this to your server's public URL. |

## First run

1. Set ROOT_URL in .env to your public domain or server URL (e.g. http://<your-server>:8080 or https://wekan.example.com) before starting.
2. Open http://<your-server>:8080 in your browser and click "Register" to create your account immediately; on a fresh install, the first registered user automatically claims the administrator role.
3. Open the Administration panel from your user avatar menu to configure instance settings, and disable open registration under Admin Panel → Settings → Registration if you do not want public signups.

## Pinned images

- `ghcr.io/wekan/wekan:v12.77` (`sha256:aca780ed114323acf8c519d115d7e45ce88ae4f506d1e7f8376dff8ded1da3ee`)
- `debian:bookworm-slim` (`sha256:99c0b25c46d0214d5a2091092e7908907dcaecd6a962cde0ac700acee222b6f3`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
