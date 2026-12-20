# SilverBullet

SilverBullet is an open-source, self-hosted Markdown workspace, an alternative to note apps like Roam Research, powered by dynamic queries and Space Lua.

- **Version verified:** `2.12.1`
- **Category:** Personal Knowledge Management (PKM)
- **Replaces:** Amplenote, Dynalist, Mem, Obsidian, Reflect, RemNote, Roam Research, Tana, WorkFlowy
- **License:** MIT
- **Peak RAM:** 1230 MB
- **Boot time:** 0s (pull: 92s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T23:20:29Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/silverbullet#install
- **Upstream repo:** https://github.com/silverbulletmd/silverbullet

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/silverbullet#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Administrator password for SilverBullet. |
| `ADMIN_USER` | `admin` | Administrator username for SilverBullet. |

## First run

1. Open http://<your-server>:3000 in your browser and sign in using the username from ADMIN_USER and password generated in ADMIN_PASSWORD in your .env file.
2. Start writing notes directly or use the command palette (Cmd+K / Ctrl+K) to navigate pages and run commands.
3. Configure custom plugs, themes, and settings by creating or editing the SETTINGS or CONFIG pages in your space.

## Pinned images

- `ghcr.io/silverbulletmd/silverbullet:2.12.1` (`sha256:370a3bf2daa37b7dbba62183085c57d5d43862189ea127e0765646d230561d9d`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
