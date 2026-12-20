# Radarr

Radarr automates movie collection management, tracking indexers and upgrading video quality on self-hosted storage with complete user control.

- **Version verified:** `6.4.4.10685`
- **Category:** Media Automation
- **Replaces:** —
- **License:** GPL-3.0
- **Peak RAM:** 1409 MB
- **Boot time:** 3s (pull: 99s)
- **Containers:** 1
- **Checks passed:** 22/22 (security findings: 2)
- **Verified on:** `2026-11-01T08:52:51Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/radarr#install
- **Upstream repo:** https://github.com/Radarr/Radarr

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/radarr#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `7878`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `RADARR_API_KEY` | generate (`hex32`) | API key for authenticating with Radarr and connecting external tools. |

## First run

1. Open http://<your-server>:7878 right after start to create your administrator username and password in the initial Authentication Required setup dialog; the setup screen is unauthenticated and the first visitor claims the admin account.
2. Under Settings → Media Management, add your root folder (/movies mounted from the radarr-movies volume) and configure your download clients under Settings → Download Clients.
3. If exposing Radarr behind a reverse proxy or accessing by domain name, configure your proxy to forward Host headers and optionally configure Allowed Hosts under Settings → General.

## Pinned images

- `lscr.io/linuxserver/radarr:6.4.4.10685-ls324` (`sha256:084b3b2ab1d0ef930660727259546a241f2bdf67c9ed085d54bf1486a6887c9b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
