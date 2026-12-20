# Kanboard

Kanboard is a self-hosted alternative to Trello with native WIP limits and automated workflow actions.

- **Version verified:** `1.2.57`
- **Category:** Kanban Boards
- **Replaces:** ClickUp, KanbanFlow, Kanban Tool, Planview LeanKit, MeisterTask, Pipefy, SwiftKanban, Trello
- **License:** MIT
- **Peak RAM:** 1265 MB
- **Boot time:** 0s (pull: 8s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T06:50:22Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/kanboard#install
- **Upstream repo:** https://github.com/kanboard/kanboard

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `80`.

## First run

1. Open http://<your-server>:80 and sign in with the default credentials: username admin and password admin.
2. Change the default admin password immediately under the user menu in the top right → My profile → Change password.
3. Configure your public URL under Settings → Application settings → Application URL.

## Pinned images

- `kanboard/kanboard:v1.2.57` (`sha256:637989624e5362af2b97bfb4be1936fb6b111ea7cbdffea0ae8bd3068dc84125`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
