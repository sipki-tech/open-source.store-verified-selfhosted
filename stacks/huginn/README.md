# Huginn

Huginn is an alternative to commercial services like IFTTT, with self-hosted, event-driven automation agents for web scraping and alerts.

- **Version verified:** `2026.10.26`
- **Category:** Workflow Automation
- **Replaces:** IFTTT, Make, Workato, Zapier
- **License:** MIT
- **Peak RAM:** 2359 MB
- **Boot time:** 17s (pull: 124s)
- **Containers:** 3
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T01:38:29Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/huginn#install
- **Upstream repo:** https://github.com/huginn/huginn

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/huginn#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password for the seeded admin user. |
| `APP_SECRET_TOKEN` | generate (`hex64`) | 64-character hex key that signs session cookies. |
| `DATABASE_PASSWORD` | generate (`password`) | Password Huginn uses for its MySQL database. |
| `DATABASE_ROOT_PASSWORD` | generate (`password`) | Root password of the bundled MySQL database. |
| `DOMAIN` | `localhost:3000` | Public domain and port where users access Huginn; set your public domain (e.g. huginn.example.com or <your-server>:3000). |
| `INVITATION_CODE` | generate (`password`) | Secret invitation code required to register new user accounts. |

## First run

1. Open http://<your-server>:3000 in your browser and sign in as admin with ADMIN_PASSWORD from .env.
2. Change your admin password and email address immediately under Account.
3. Set DOMAIN in .env to your public domain (e.g. huginn.example.com or <your-server>:3000), then run docker compose up -d to recreate the containers so webhook and email links use the public domain; keep INVITATION_CODE secret so unauthorized users cannot register new accounts.

## Pinned images

- `ghcr.io/huginn/huginn-single-process:v2026.10.26` (`sha256:403971a543165cbee3e1d35ffc529c2567b1608fef7614ea9c09c25baa1b138a`)
- `mysql:8.4.13` (`sha256:a0225d1ea6631c8bc2385dc4c2faba17bbf1834ecf369e1659a9a382bd8d5dd7`)
- `ghcr.io/huginn/huginn-single-process:v2026.10.26` (`sha256:403971a543165cbee3e1d35ffc529c2567b1608fef7614ea9c09c25baa1b138a`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
