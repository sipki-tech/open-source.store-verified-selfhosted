# Activepieces

Self-hosted Zapier alternative with a visual drag-and-drop builder and prebuilt app pieces; the core is MIT-licensed.

- **Version verified:** `0.92.3-hotfix.1`
- **Category:** Workflow Automation
- **Replaces:** Boomi, Celigo, IFTTT, Make, MuleSoft Composer, Tray.io, Workato, Zapier
- **License:** MIT
- **Peak RAM:** 3226 MB
- **Boot time:** 12s (pull: 294s)
- **Containers:** 8
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-10-23T20:19:01Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/activepieces#install
- **Upstream repo:** https://github.com/activepieces/activepieces

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/activepieces#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `AP_API_KEY` | generate (`hex64`) | Random API key for the instance. |
| `AP_ENCRYPTION_KEY` | generate (`hex32`) | 32-character hex key that encrypts stored connections. |
| `AP_ENGINE_EXECUTABLE_PATH` | `dist/packages/engine/main.js` | Path of the flow engine inside the image; leave as is. |
| `AP_ENVIRONMENT` | `prod` | Runtime environment; keep prod. |
| `AP_EXECUTION_MODE` | `UNSANDBOXED` | How flow code is isolated; UNSANDBOXED is the upstream default for Docker. |
| `AP_FLOW_TIMEOUT_SECONDS` | `600` | Maximum run time of a single flow. |
| `AP_FRONTEND_URL` | `http://localhost:8080` | Public URL people use to open Activepieces; set it to your domain. |
| `AP_JWT_SECRET` | generate (`hex64`) | Random secret that signs login tokens. |
| `AP_POSTGRES_DATABASE` | `activepieces` | Name of the bundled PostgreSQL database. |
| `AP_POSTGRES_HOST` | `postgres` | Host of the PostgreSQL service. |
| `AP_POSTGRES_PASSWORD` | generate (`hex32`) | Password of the bundled PostgreSQL database. |
| `AP_POSTGRES_PORT` | `5432` | Port of the PostgreSQL service. |
| `AP_POSTGRES_USERNAME` | `postgres` | PostgreSQL user. |
| `AP_REDIS_HOST` | `redis` | Host of the Redis service. |
| `AP_REDIS_PORT` | `6379` | Port of the Redis service. |
| `AP_TELEMETRY_ENABLED` | `true` | Send anonymous usage telemetry to Activepieces; set false to opt out. |
| `AP_TEMPLATES_SOURCE_URL` | `https://cloud.activepieces.com/api/v1/flow-templates` | Where the template gallery is loaded from. |
| `AP_TOOL_SEARCH_ENABLED` | `false` | Semantic tool search for MCP; needs an OpenAI key when enabled. |
| `AP_TRIGGER_DEFAULT_POLL_INTERVAL` | `5` | Minutes between polls for polling triggers. |
| `AP_WEBHOOK_TIMEOUT_SECONDS` | `30` | How long a webhook-triggered flow may run before the request returns. |

## First run

1. Open http://<your-server>:8080 right after start to create the initial account; the first visitor claims the platform administrator account and automatically closes public registration.
2. Set AP_FRONTEND_URL in .env to your public URL (e.g. https://<your-server>), and put Activepieces behind an HTTPS reverse proxy so webhook endpoints, OAuth callbacks, and flow credentials travel encrypted.
3. Invite additional team members and manage automation flows from the platform admin dashboard.

## Pinned images

- `pgvector/pgvector:0.8.0-pg14` (`sha256:c55d7e7deac05dde62139e0ded4fcf4f58363656cbc382dbea82fbed995aa767`)
- `redis:7.0.7` (`sha256:bb474c35022ca2c5618f4c49ca759bd2c0eea1daf5d934c560bd30092b97b498`)
- `ghcr.io/activepieces/activepieces:0.92.3-hotfix.1` (`sha256:3e40b318dd2779b580c280b9464c926ca4bd771c9faf02f86e07ab9a79a3a687`)
- `ghcr.io/activepieces/activepieces:0.92.3-hotfix.1` (`sha256:3e40b318dd2779b580c280b9464c926ca4bd771c9faf02f86e07ab9a79a3a687`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
