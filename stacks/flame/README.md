# Flame

Flame is a self-hosted startpage and app dashboard with visual GUI editing and Docker container discovery, replacing cloud bookmark portals like start.me.

- **Version verified:** `2.4.0`
- **Category:** Dashboards & Startpages
- **Replaces:** Protopage, start.me
- **License:** MIT
- **Peak RAM:** 1331 MB
- **Boot time:** 4s (pull: 26s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T22:57:10Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/flame#install
- **Upstream repo:** https://github.com/pawelmalak/flame

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/flame#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `5005`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `PASSWORD` | generate (`password`) | Master password to access settings and manage apps or bookmarks. |
| `SECRET` | generate (`hex64`) | Secret key used to sign authentication tokens. |

## First run

1. Open http://<your-server>:5005 to access your startpage.
2. Click the settings icon in the top right corner and sign in with the PASSWORD generated in .env.
3. Add your apps, categories, and bookmarks, or customize themes and layout options in the settings menu.

## Pinned images

- `pawelmalak/flame:multiarch2.4.0` (`sha256:1b54ea03eb880baa2b54b1e9886ce0a36e15f67e2cd24f062e4bfa8db371726d`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
