# Teable

Teable is a self-hosted Airtable alternative under AGPL-3.0 plus additional brand terms, with a spreadsheet interface and a native PostgreSQL backend.

- **Version verified:** `release.2026-10-26T07-49-03Z.1718`
- **Category:** No-Code Databases
- **Replaces:** Airtable, Microsoft Excel, Google Sheets, Hex, Mode, Stackby
- **License:** AGPL-3.0-only + additional brand terms
- **Peak RAM:** 2595 MB
- **Boot time:** 31s (pull: 199s)
- **Containers:** 3
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T11:31:07Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/teable#install
- **Upstream repo:** https://github.com/teableio/teable

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/teable#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |
| `PUBLIC_ORIGIN` | `http://localhost:3000` | Public URL where Teable is reached; set this to your server's public URL. |
| `REDIS_PASSWORD` | generate (`password`) | Password of the Redis cache. |
| `SECRET_KEY` | generate (`hex64`) | Secret key for signing sessions and tokens. |

## First run

1. Set PUBLIC_ORIGIN in .env to your server's public URL (e.g. http://<your-server>:3000) before starting.
2. Open http://<your-server>:3000 right after start and sign up immediately to claim the administrator account.
3. Disable open signup in instance settings if registration should be invite-only, then create your first space.

## Pinned images

- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `ghcr.io/teableio/teable-community:release.2026-10-26T07-49-03Z.1718` (`sha256:99604e6dd15e47184e167bf3e0006945d6d4ebb5f9449d62c443beefb301ce48`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
