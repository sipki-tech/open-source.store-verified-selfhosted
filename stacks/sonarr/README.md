# Sonarr

Sonarr is an alternative to proprietary DVR setups: an open-source TV automation daemon that monitors indexers, manages downloads, and upgrades file quality.

- **Version verified:** `4.0.20.3014`
- **Category:** Media Automation
- **Replaces:** Channels DVR, PlayOn, Plex DVR, TiVo Service
- **License:** GPL-3.0
- **Peak RAM:** 1328 MB
- **Boot time:** 3s (pull: 11s)
- **Containers:** 1
- **Checks passed:** 22/22 (security findings: 2)
- **Verified on:** `2026-11-01T09:54:27Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/sonarr#install
- **Upstream repo:** https://github.com/Sonarr/Sonarr

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/sonarr#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8989`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `SONARR_API_KEY` | generate (`hex32`) | API key for authenticating with Sonarr and connecting external tools. |

## First run

1. Open http://<your-server>:8989 right after start to create your administrator username and password in the initial Authentication Required setup dialog; the setup screen is unauthenticated and the first visitor claims the admin account.
2. Under Settings → Media Management, add your root folder (/tv mounted from the sonarr-tv volume) and configure your download clients under Settings → Download Clients.
3. If exposing Sonarr behind a reverse proxy or accessing by domain name, configure your proxy to forward Host headers and optionally configure Allowed Hosts under Settings → General.

## Pinned images

- `lscr.io/linuxserver/sonarr:4.0.20.3014-ls329` (`sha256:44b06045a98bc1f237b9ffefc4b28dab64cb29305e4a2a94875ae93b5224e4cc`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
