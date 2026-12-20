# Linkding

Linkding is a self-hosted bookmark manager with tag organization and automated page archiving, an alternative to Pinboard.

- **Version verified:** `1.47.0`
- **Category:** Bookmarks & Read-it-Later
- **Replaces:** Instapaper, Pinboard, Pocket, Raindrop.io
- **License:** MIT
- **Peak RAM:** 1531 MB
- **Boot time:** 4s (pull: 22s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T03:55:40Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/linkding#install
- **Upstream repo:** https://github.com/sissbruecker/linkding

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/linkding#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9090`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LD_CSRF_TRUSTED_ORIGINS` | `http://localhost:9090` | Base URL of the linkding instance for CSRF verification, e.g. https://linkding.example.com. |
| `LD_SUPERUSER_NAME` | `admin` | Initial superuser username for administrative access. |
| `LD_SUPERUSER_PASSWORD` | generate (`password`) | Initial superuser password for administrative access. |

## First run

1. Open http://<your-server>:9090 in your browser and sign in with the initial superuser credentials from LD_SUPERUSER_NAME (admin) and LD_SUPERUSER_PASSWORD in .env.
2. Update your password or configure user profile preferences under Settings → General.
3. Configure LD_CSRF_TRUSTED_ORIGINS in .env with your public domain (e.g. https://linkding.example.com) when serving behind a reverse proxy.

## Pinned images

- `sissbruecker/linkding:1.47.0` (`sha256:e35cb50e0581178f245125ffaa909c565416c94c9f22ace305a7d234a4345522`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
