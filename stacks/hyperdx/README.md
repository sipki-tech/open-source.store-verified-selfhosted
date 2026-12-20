# HyperDX

HyperDX is an open-source observability tool, an alternative to proprietary APM platforms, unifying session replays and logs on ClickHouse.

- **Version verified:** `2.43.1`
- **Category:** Application Performance Monitoring
- **Replaces:** Datadog APM, Honeybadger, New Relic
- **License:** MIT
- **Peak RAM:** 1924 MB
- **Boot time:** 4s (pull: 65s)
- **Containers:** 1
- **Checks passed:** 22/22 (security findings: 0)
- **Verified on:** `2026-11-02T07:27:56Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/hyperdx#install
- **Upstream repo:** https://github.com/hyperdxio/hyperdx

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/hyperdx#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `EXPRESS_SESSION_SECRET` | generate (`hex32`) | Random secret key used to sign session cookies. |
| `HYPERDX_APP_URL` | `http://localhost:8080` | Public base URL where clients and browsers access HyperDX. Set this to your server URL (e.g. http://<your-server>:8080 or https://hyperdx.example.com) before signing in. |
| `TOKEN_ENCRYPTION_KEY` | generate (`hex64`) | 64-character hex key that encrypts stored integration and OAuth tokens. |

## First run

1. Set HYPERDX_APP_URL in .env to your server URL (e.g. http://<your-server>:8080 or https://hyperdx.example.com) before signing in so that session cookies and CORS function properly.
2. Open http://<your-server>:8080 immediately after start because the first visitor claims the administrator account and closes public signup.
3. Send OpenTelemetry telemetry data to your server using port 4318 (HTTP OTLP) or port 4317 (gRPC OTLP) with your team's API key.

## Pinned images

- `hyperdx/hyperdx-all-in-one:2.43.1` (`sha256:6804421d79acea32cf42c93171df0e82df081a0c96af3f3743e91d6185d26a54`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
