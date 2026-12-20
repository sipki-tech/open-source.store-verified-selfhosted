# Checkmate

Checkmate is a self-hosted uptime and server monitor, an alternative to BetterStack, with native chat alerts, hardware telemetry, and customizable status pages.

- **Version verified:** `3.13.1`
- **Category:** Application Performance Monitoring
- **Replaces:** BetterStack, Checkly, Incident.io, Instatus, Oh Dear, Pulsetic, Rootly, Statuspage, Uptime Robot, Zabbix
- **License:** AGPL-3.0
- **Peak RAM:** 1589 MB
- **Boot time:** 9s (pull: 174s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T04:11:59Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/checkmate#install
- **Upstream repo:** https://github.com/bluewave-labs/checkmate

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/checkmate#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `52345`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CLIENT_HOST` | `http://localhost:52345` | Public URL where users access Checkmate (change for remote hosts). |
| `ENCRYPTION_KEY` | generate (`base64-32`) | Base64-encoded 32-byte key used to encrypt stored credentials. |
| `JWT_SECRET` | generate (`hex32`) | Random string used to sign and verify JSON Web Tokens. |

## First run

1. Open http://<your-server>:52345 in your browser and fill in the registration form to create the initial superadmin account.
2. Update CLIENT_HOST in .env to your public URL (http://<your-server>:52345) to ensure links, CORS, and redirects work properly.
3. Add your first uptime monitor under Uptime → Create Monitor to start tracking endpoint health.

## Pinned images

- `ghcr.io/bluewave-labs/checkmate:3.13.1` (`sha256:d15fc042312c7b40177f81645817828add54359131b6b0782a25e4fb854c9634`)
- `mongo:8.0.5` (`sha256:7bd28e5eea1c5766a084d5818254046f3ebe3b8f20a65e3a274640189e296667`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
