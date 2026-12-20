# Windmill

Windmill is an open-source, self-hosted alternative to Retool that turns scripts into workflows, webhooks, and internal UIs with a fast Rust runtime.

- **Version verified:** `1.855.1`
- **Category:** PaaS & Hosting
- **Replaces:** Airplane, IFTTT, Make, Pipedream, Retool, Zapier
- **License:** AGPL-3.0-only
- **Peak RAM:** 1596 MB
- **Boot time:** 16s (pull: 1080s)
- **Containers:** 3
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T16:05:51Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/windmill#install
- **Upstream repo:** https://github.com/windmill-labs/windmill

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/windmill#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `BASE_URL` | `http://localhost:8000` | Public URL where users, webhooks, and callbacks reach Windmill. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |

## First run

1. Open http://<your-server>:8000 and sign in with the default superadmin credentials: username admin@windmill.dev and password changeme.
2. Change the admin password immediately in Account Settings, and set BASE_URL in .env to your public URL (e.g. https://<your-server>) before deploying to production.
3. Create your first workspace, and disable open registration in Instance Settings if deployed on an untrusted public network.

## Pinned images

- `ghcr.io/windmill-labs/windmill:1.855.1` (`sha256:474fceb2b81445ab9dac9383cb3884133c1ddd0a68e85dcab24a784f7d110bb5`)
- `postgres:18` (`sha256:3a4264520e121176619f54ff867d12774bc81e95e7b84db58d63bccdb6144b81`)
- `ghcr.io/windmill-labs/windmill:1.855.1` (`sha256:474fceb2b81445ab9dac9383cb3884133c1ddd0a68e85dcab24a784f7d110bb5`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
