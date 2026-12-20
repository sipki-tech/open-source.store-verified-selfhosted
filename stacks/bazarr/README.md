# Bazarr

Bazarr automates subtitle downloads and audio synchronization for Sonarr and Radarr libraries, eliminating manual searches and paid API subscriptions.

- **Version verified:** `1.6.2`
- **Category:** Media Automation
- **Replaces:** —
- **License:** GPL-3.0
- **Peak RAM:** 419 MB
- **Boot time:** 20s (pull: 22s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-03T04:43:54Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/bazarr#install
- **Upstream repo:** https://github.com/morpheus65535/bazarr

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/bazarr#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `6767`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `BAZARR_API_KEY` | generate (`hex32`) | API key for authenticating with Bazarr and connecting external tools. |

## First run

1. Port 6767 is bound to 127.0.0.1 because Bazarr starts without web UI authentication by default: reach http://localhost:6767 via an SSH tunnel (`ssh -NL 6767:127.0.0.1:6767 user@<your-server>`) or put a reverse proxy with authentication and TLS in front of it before enabling Form or Basic authentication under Settings → General → Security.
2. Under Settings → General → Security, set Authentication to Form or Basic and configure a username and password to protect the web UI.
3. Under Settings → Sonarr and Settings → Radarr, connect your Sonarr and Radarr instances using their URLs and API keys to sync your media library.

## Pinned images

- `lscr.io/linuxserver/bazarr:v1.6.2-ls370` (`sha256:9a625883f054e722795affe5e3ca71057e6ed817ecdf99f4a99624346fcc509c`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
