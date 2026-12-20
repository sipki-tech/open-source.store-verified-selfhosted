# Vikunja

Vikunja is a self-hosted task manager, an alternative to Asana, with Kanban and Gantt views from a single binary.

- **Version verified:** `2.7.1`
- **Category:** Project Management Suites
- **Replaces:** Asana, Basecamp, Monday.com, Teamwork, Wrike, Zoho Projects
- **License:** AGPL-3.0
- **Peak RAM:** 1209 MB
- **Boot time:** 9s (pull: 22s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T01:00:29Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/vikunja#install
- **Upstream repo:** https://github.com/go-vikunja/vikunja

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/vikunja#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3456`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial password for the smoke test user account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |
| `VIKUNJA_SERVICE_PUBLICURL` | `http://localhost:3456` | Public base URL where Vikunja is accessed; set to your server's public domain or IP in production. |
| `VIKUNJA_SERVICE_SECRET` | generate (`hex64`) | Secret encryption key used to sign JWT tokens and for cryptographic operations. |

## First run

1. Open http://<your-server>:3456 and register your account.
2. Set VIKUNJA_SERVICE_PUBLICURL in your environment to match your public domain or IP.
3. To prevent unauthorized signups on public servers, disable public registration by setting VIKUNJA_SERVICE_ENABLEREGISTRATION: 'false'.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `ghcr.io/go-vikunja/vikunja:2.7.1` (`sha256:f7dc8428d10aef17f3075886d3c1c022f566ec456f88985f02c137f4fc534576`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
