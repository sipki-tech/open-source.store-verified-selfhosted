# Automatisch

Automatisch is a self-hosted Zapier alternative for linear workflow automation, offering no-code trigger-action steps.

- **Version verified:** `0.15.0`
- **Category:** Workflow Automation
- **Replaces:** IFTTT, Make, Zapier
- **License:** AGPL-3.0
- **Peak RAM:** 1610 MB
- **Boot time:** 12s (pull: 133s)
- **Containers:** 4
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-10-23T20:52:27Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/automatisch#install
- **Upstream repo:** https://github.com/automatisch/automatisch

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/automatisch#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_SECRET_KEY` | generate (`hex64`) | Secret key used to authenticate user sessions. |
| `ENCRYPTION_KEY` | generate (`hex64`) | 64-character hex key that encrypts third-party service credentials. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `WEBHOOK_SECRET_KEY` | generate (`hex64`) | Secret key used to verify incoming webhook requests. |
| `WEB_APP_URL` | `http://localhost:3000` | Public URL where users access Automatisch; set to your public domain (e.g. https://<your-server>) for webhooks and CORS. |

## First run

1. Open http://<your-server>:3000 in your browser and sign in with the default admin account: user@automatisch.io / sample.
2. Change the admin email and password immediately under Settings → Profile.
3. Set WEB_APP_URL in .env to your public URL (e.g. https://<your-server>) and run behind an HTTPS reverse proxy so webhook callbacks, external service connections, and user sessions travel encrypted.

## Pinned images

- `automatischio/automatisch:0.15.0` (`sha256:3bace7a12d5fb3f5b1305a6a52232270e0e0abd8465a8b78baacb07f6ea89594`)
- `postgres:14.5` (`sha256:135c62a8134dcef829a1e4f5568bfae44bcfa2c75659ff948f43c71964366aa4`)
- `redis:7.0.4` (`sha256:091a7b5de688f283b30a4942280b64cf822bbdab0abfb2d2ce6db989f2d3c3f4`)
- `automatischio/automatisch:0.15.0` (`sha256:3bace7a12d5fb3f5b1305a6a52232270e0e0abd8465a8b78baacb07f6ea89594`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
