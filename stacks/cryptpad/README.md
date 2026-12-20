# CryptPad

CryptPad is an open-source alternative to Google Workspace that provides end-to-end encrypted documents, spreadsheets, and forms directly in your browser.

- **Version verified:** `2026.10.0`
- **Category:** Office Suites
- **Replaces:** Apple iWork, Bit.ai, Box Notes, Dropbox Paper, Google Docs, Google Workspace, Hancom Office, Microsoft 365, Microsoft Word Online, Polaris Office, Quip Docs, WPS Office, Zoho Workplace, Zoho Writer
- **License:** AGPL-3.0
- **Peak RAM:** 1722 MB
- **Boot time:** 4s (pull: 35s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-02T20:37:45Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/cryptpad#install
- **Upstream repo:** https://github.com/cryptpad/cryptpad

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/cryptpad#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CPAD_MAIN_DOMAIN` | `http://localhost:3000` | Main public URL where visitors access CryptPad; set to your public domain in production. |
| `CPAD_SANDBOX_DOMAIN` | `http://localhost:3000` | Sandbox URL for serving isolated iframe content; set to your separate public sandbox domain in production. |

## First run

1. Set CPAD_MAIN_DOMAIN and CPAD_SANDBOX_DOMAIN in .env (behind an HTTPS reverse proxy with two domains in production, or http://<your-server>:3000 for initial testing) and recreate the container (`docker compose up -d`).
2. Retrieve the one-time admin setup URL printed in the container logs (`docker compose logs cryptpad`), then open http://<your-server>:3000/install/#<token> to register the first administrator account; check 'Close registration' on the final wizard step (or later under Administration → User Directory → Close registration) to disable public signup.
3. In production, deploy behind an HTTPS reverse proxy (such as Traefik or Nginx) forwarding both domains to port 3000 with WebSocket upgrades enabled for /cryptpad_websocket.

## Pinned images

- `cryptpad/cryptpad:version-2026.10.0` (`sha256:61a12565a532a046996e47b3180a8ac9855d86c262dc98a1bb8d1107557bfe3a`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
