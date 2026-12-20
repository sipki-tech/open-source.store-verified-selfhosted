# Trilium Notes

Trilium Notes is an open-source personal knowledge base, an alternative to Evernote, with deep hierarchical note trees, note cloning, and private local storage.

- **Version verified:** `0.106.1`
- **Category:** Personal Notes
- **Replaces:** Apple Notes, Bear App, Craft, Evernote, Obsidian, Microsoft OneNote, Zoho Notebook
- **License:** AGPL-3.0
- **Peak RAM:** 1513 MB
- **Boot time:** 3s (pull: 55s)
- **Containers:** 1
- **Checks passed:** 23/23 (security findings: 0)
- **Verified on:** `2026-11-01T11:36:27Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/trilium-notes#install
- **Upstream repo:** https://github.com/zadam/trilium

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. Open http://<your-server>:8080 right after start. The initial setup is unauthenticated and the first visitor claims the administrator account.
2. Choose "I'm a new user and I want to create a new Trilium database for my notes" and set a strong password immediately to secure the instance.
3. Put Trilium behind an HTTPS reverse proxy with WebSocket support before exposing it to the internet.

## Pinned images

- `triliumnext/trilium:v0.106.1` (`sha256:d87d810fdcb549db65710a40933acaa16bc75c9426a9164c547f7ba95592941b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
