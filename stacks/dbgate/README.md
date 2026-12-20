# DbGate

DbGate is an open-source SQL and NoSQL manager, an alternative to DataGrip, deployable as a desktop app or self-hosted web container.

- **Version verified:** `7.3.4`
- **Category:** Database Clients
- **Replaces:** DataGrip, DBVisualizer, Sequel Ace Pro, TablePlus
- **License:** GPL-3.0
- **Peak RAM:** 1398 MB
- **Boot time:** 3s (pull: 22s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T21:15:09Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/dbgate#install
- **Upstream repo:** https://github.com/dbgate/dbgate

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/dbgate#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LOGIN` | `admin` | Username for web application authentication. |
| `PASSWORD` | generate (`password`) | Password for the web application admin account. |

## First run

1. Open http://<your-server>:3000 in your browser.
2. Sign in with username admin (configured in LOGIN) and the generated PASSWORD from .env.
3. Add database connections using the Add Connection button in the web UI, or configure pre-set connections in compose.yml via CONNECTIONS environment variables.

## Pinned images

- `dbgate/dbgate:7.3.4` (`sha256:ac3df6116e3bb15ea0cb7d1fc373c2f5378f42ee5327ff2c6e830e0fc8e86039`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
