# Metabase

Open-source business intelligence platform, an alternative to Tableau and Power BI, with no-code querying, SQL dashboards, and self-hosted AGPL-3.0 reporting.

- **Version verified:** `0.64.4`
- **Category:** Business Intelligence & BI
- **Replaces:** Domo, Looker, MicroStrategy, Mode, Power BI, Qlik Sense, Sisense, Tableau
- **License:** AGPL-3.0
- **Peak RAM:** 3085 MB
- **Boot time:** 24s (pull: 98s)
- **Containers:** 2
- **Checks passed:** 21/21 (security findings: 2)
- **Verified on:** `2026-11-01T04:11:25Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/metabase#install
- **Upstream repo:** https://github.com/metabase/metabase

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/metabase#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `MB_ENCRYPTION_SECRET_KEY` | generate (`base64-32`) | 256-bit encryption key to encrypt stored database credentials in the application database. |
| `MB_SITE_URL` | `http://localhost:3000` | Public URL where users access Metabase, e.g. https://metabase.example.com. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL application database. |

## First run

1. Open http://<your-server>:3000 right after start and complete the setup wizard to claim the admin account before anyone else can.
2. Logins travel over plain HTTP, so do not expose port 3000 directly: put an HTTPS reverse proxy in front and set MB_SITE_URL in .env to https://<host>, then run docker compose up -d to recreate Metabase.
3. Connect your databases under Admin settings → Databases, and keep the pg_data volume and MB_ENCRYPTION_SECRET_KEY backed up.

## Pinned images

- `metabase/metabase:v0.64.4.5` (`sha256:0dd46b02da7f1cdbe8c0b92b74b23a3c99180f640afeb5f3ee6234f88ba46a65`)
- `postgres:16` (`sha256:1beaa3084eee2676f20a9cd9928f0bf2c5bf674f8e49f81017912183d377c61c`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
