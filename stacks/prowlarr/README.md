# Prowlarr

Prowlarr centralizes torrent tracker and Usenet indexer management, syncing search feeds directly into Sonarr, Radarr, and connected media managers.

- **Version verified:** `2.7.0.5723`
- **Category:** Media Automation
- **Replaces:** —
- **License:** GPL-3.0
- **Peak RAM:** 1428 MB
- **Boot time:** 3s (pull: 15s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 2)
- **Verified on:** `2026-11-02T20:55:10Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/prowlarr#install
- **Upstream repo:** https://github.com/Prowlarr/Prowlarr

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/prowlarr#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9696`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `PROWLARR_API_KEY` | generate (`hex32`) | API key for authenticating with Prowlarr and connecting external tools. |

## First run

1. Open http://<your-server>:9696 right after start to create your administrator username and password in the initial Authentication Required setup dialog; the setup screen is unauthenticated and the first visitor claims the admin account.
2. Under Settings → Indexers, add your indexers and trackers, and configure your sync applications (such as Sonarr or Radarr) under Settings → Applications.
3. If exposing Prowlarr behind a reverse proxy or accessing by domain name, configure your proxy to forward Host headers and optionally configure Allowed Hosts under Settings → General.

## Pinned images

- `lscr.io/linuxserver/prowlarr:2.7.0.5723-ls166` (`sha256:04be30163fbaf48d6aeee7b5893c9f6614ffbad6d853971df0d6dcdf01c7f104`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
