# NocoDB

NocoDB turns existing SQL databases into collaborative spreadsheets with kanban views and web forms as a self-hosted alternative to AppSheet.

- **Version verified:** `2026.10.1`
- **Category:** No-Code Databases
- **Replaces:** Airtable, AppSheet, Coda Tables, Glide, Knack, Notion Databases, Quickbase, Retool, RowShare, Smartsheet
- **License:** SUL-1.0
- **Peak RAM:** 2982 MB
- **Boot time:** 27s (pull: 63s)
- **Containers:** 4
- **Checks passed:** 18/18 (security findings: 2)
- **Verified on:** `2026-11-01T21:20:20Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/nocodb#install
- **Upstream repo:** https://github.com/nocodb/nocodb

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/nocodb#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial super admin password used by smoke tests to register the first account. |
| `NC_AUTH_JWT_SECRET` | generate (`hex64`) | Secret key used to sign JWT auth tokens and encrypt sensitive configurations. |
| `NC_SITE_URL` | `http://localhost:8080` | Public URL where NocoDB is reached; set this to your server's public URL. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Set NC_SITE_URL in .env to your server's public URL (e.g. http://<your-server>:8080) before starting.
2. Open http://<your-server>:8080 right after start and register immediately: on a fresh install there are no default credentials, and the first registered account claims super admin privileges.
3. Go to Account Settings → User Management to enable invite-only registration and prevent public signups before opening the server to the internet.

## Pinned images

- `postgres:17.10` (`sha256:7958605b474b3d264a969cb3a123d6aa00ad1e1fe9da8a69984dabb704d93317`)
- `redis:7.4.11` (`sha256:44960b3100c48159a66d28c18b0588c193492e25f7551d60e51dd464fc3eca5b`)
- `nocodb/nocodb:2026.10.1` (`sha256:8c2dd06896d95e750d55010e529972c22c1ee73b22dce321b1d2de2e7d5cd6ae`)
- `nocodb/nocodb:2026.10.1` (`sha256:8c2dd06896d95e750d55010e529972c22c1ee73b22dce321b1d2de2e7d5cd6ae`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
