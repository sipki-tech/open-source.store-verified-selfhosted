# Lidarr

Lidarr automates music tracking, downloading, and library sorting across Usenet and BitTorrent with automated quality upgrades and MusicBrainz integration.

- **Version verified:** `3.1.6.5079`
- **Category:** Media Automation
- **Replaces:** —
- **License:** GPL-3.0
- **Peak RAM:** 1320 MB
- **Boot time:** 3s (pull: 15s)
- **Containers:** 1
- **Checks passed:** 22/22 (security findings: 2)
- **Verified on:** `2026-11-03T01:29:29Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/lidarr#install
- **Upstream repo:** https://github.com/Lidarr/Lidarr

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/lidarr#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8686`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LIDARR_API_KEY` | generate (`hex32`) | API key for authenticating with Lidarr and connecting external tools. |

## First run

1. Open http://<your-server>:8686 right after start to create your administrator username and password in the initial Authentication Required setup dialog; the setup screen is unauthenticated and the first visitor claims the admin account.
2. Under Settings → Media Management, add your root folder (/music mounted from the lidarr-music volume) and configure your download clients under Settings → Download Clients.
3. If exposing Lidarr behind a reverse proxy or accessing by domain name, configure your proxy to forward Host headers and optionally configure Allowed Hosts under Settings → General.

## Pinned images

- `ghcr.io/linuxserver/lidarr:3.1.6.5079-ls46` (`sha256:9fddcf5c613361edfce390d4e6b7c364282e71e90a40ce7793077fed788f6e63`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
