# Twenty

Twenty is an open-source CRM alternative to Salesforce and Pipedrive that lets teams define custom objects and workflows.

- **Version verified:** `2.54.0`
- **Category:** CRM Core & Sales
- **Replaces:** Close, Copper, Freshsales, HubSpot, Keap, Pipedrive, Salesforce, Zoho CRM
- **License:** AGPL-3.0
- **Peak RAM:** 3334 MB
- **Boot time:** 37s (pull: 300s)
- **Containers:** 4
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-01T15:09:51Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/twenty#install
- **Upstream repo:** https://github.com/twentyhq/twenty

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/twenty#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ENCRYPTION_KEY` | generate (`base64-32`) | Random 32-byte base64 key that encrypts tokens and secrets stored in the database. |
| `PG_DATABASE_PASSWORD` | generate (`hex32`) | Password of the bundled PostgreSQL database. |
| `SERVER_URL` | `http://localhost:3000` | Public URL where Twenty is reached (e.g. http://<your-server>:3000 or https://twenty.example.com); set this to your server's public URL. |
| `STORAGE_TYPE` | `local` | Where uploaded files are kept; local stores them in the server-local-data volume. |

## First run

1. Set SERVER_URL in .env to your public URL (e.g. http://<your-server>:3000 or https://twenty.example.com) before starting.
2. Open http://<your-server>:3000 immediately after starting to complete onboarding and claim the admin account; the first visitor to sign up creates the workspace.
3. Go to Settings → Workspace to invite team members and configure SMTP in the compose environment if email notifications are needed.

## Pinned images

- `postgres:16` (`sha256:5db6dac2ef5dcff512f4f00a009c3c332b9f2f28f24277175bf3e4a3d02ef83a`)
- `redis:8.2` (`sha256:99ffb973380cc2f47bca06bd094f7f8c7138a0879a63cb8939896a22b7a65bba`)
- `twentycrm/twenty:v2.54.0` (`sha256:e64479a4daa9211864eb45ffdf15ce7a44a3664850dab06213105027538fce1e`)
- `twentycrm/twenty:v2.54.0` (`sha256:e64479a4daa9211864eb45ffdf15ce7a44a3664850dab06213105027538fce1e`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
