# Yaade

Self-hosted API development environment, an alternative to Insomnia and Hoppscotch Pro, with on-premise multi-user collaboration.

- **Version verified:** `sha-0b4dea7`
- **Category:** API Clients
- **Replaces:** Hoppscotch Pro, Insomnia
- **License:** MIT
- **Peak RAM:** 1504 MB
- **Boot time:** 3s (pull: 55s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-03T13:20:31Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/yaade#install
- **Upstream repo:** https://github.com/EsperoTech/yaade

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/yaade#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9339`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `YAADE_ADMIN_USERNAME` | `admin` | Username of the initial administrator account. |
| `YAADE_DEFAULT_PASSWORD` | generate (`password`) | Initial password for the administrator account. |

## First run

1. Open http://<your-server>:9339 in your browser and sign in using the administrator username ('admin') and the password generated in YAADE_DEFAULT_PASSWORD in your .env file.
2. After signing in, navigate to Settings (gear icon in the top right) → Account to manage your account or update your password.
3. Create collections and API requests to start collaborating; install the Yaade browser extension for Chrome or Firefox if you need to proxy CORS requests through your browser.

## Pinned images

- `esperotech/yaade@sha256:2f4f9021e4dc28e386e395f9b3fd04bb0a6dc02f16816fd5a00bc809b8cdd91a` (`sha256:2f4f9021e4dc28e386e395f9b3fd04bb0a6dc02f16816fd5a00bc809b8cdd91a`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
