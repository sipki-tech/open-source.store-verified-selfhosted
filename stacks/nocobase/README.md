# NocoBase

NocoBase is a source-available, self-hosted alternative to Airtable and Retool that connects directly to SQL databases with a visual no-code builder.

- **Version verified:** `2.2.37`
- **Category:** Internal Tool Builders
- **Replaces:** Airplane, Airtable, AppSheet, OutSystems, Power Apps, Retool, Stackby
- **License:** LicenseRef-NocoBase-License-Agreement
- **Peak RAM:** 1784 MB
- **Boot time:** 16s (pull: 122s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T04:55:04Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/nocobase#install
- **Upstream repo:** https://github.com/nocobase/nocobase

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/nocobase#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `13000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@nocobase.com` | Email address for the initial root administrator account. |
| `ADMIN_PASSWORD` | generate (`password`) | Password for the initial root administrator account. |
| `APP_KEY` | generate (`hex64`) | Secret key used to generate tokens and secure application data. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Open http://<your-server>:13000 in your browser and sign in with the ADMIN_EMAIL and generated ADMIN_PASSWORD from .env.
2. Change the administrator password right away under Personal Settings.
3. Open Settings → Authentication → Password and turn off 'Allow to sign up' before exposing the server, as public registration is enabled by default.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `nocobase/nocobase:2.2.37-full` (`sha256:4d219e0965c3f36b35d94da301188455a8aa18a70eb92f6a99eeea16f9b04298`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
