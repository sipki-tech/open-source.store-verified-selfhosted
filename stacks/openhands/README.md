# OpenHands

OpenHands is a self-hosted open-source alternative to Devin that runs autonomous coding agents and automations across local and cloud Docker runtimes.

- **Version verified:** `1.34.0`
- **Category:** AI Coding Assistants
- **Replaces:** Claude Code, CodeGPT, Codex, Devin, Qoder, Warp Terminal, Zencoder, Zo Computer
- **License:** MIT
- **Peak RAM:** 2002 MB
- **Boot time:** 7s (pull: 201s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-01T06:10:37Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/openhands#install
- **Upstream repo:** https://github.com/openhands/openhands

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/openhands#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LOCAL_BACKEND_API_KEY` | generate (`hex64`) | Session API key for authenticating to Agent Canvas and backend services. |
| `OH_SECRET_KEY` | generate (`hex64`) | Encryption key for securing persisted settings and secrets. |
| `OH_WEB_URL` | `http://localhost:8000` | Public URL where OpenHands is reached (e.g. http://<your-server>:8000 or https://openhands.example.com); set this to your server's public URL. |

## First run

1. Edit OH_WEB_URL in .env to your public URL, then run `docker compose up -d` to apply it.
2. Put an HTTPS reverse proxy (Caddy/nginx TLS) in front of port 8000 or use an SSH tunnel, set OH_WEB_URL to the https:// URL, and firewall port 8000 — over plain HTTP on a public IP, the generated key (which gives shell access inside the container) is sent in cleartext, and file previews return 401 over non-HTTPS non-loopback hosts (upstream issue #15567).
3. Open http://<your-server>:8000/canvas/ (or your https:// reverse proxy URL /canvas/) and paste LOCAL_BACKEND_API_KEY from .env when prompted to authenticate.

## Pinned images

- `ghcr.io/openhands/agent-canvas:1.34.0` (`sha256:638c5e3ce76df74344bb18bd85f44af395337ade8e71f04532099fb380febadf`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
