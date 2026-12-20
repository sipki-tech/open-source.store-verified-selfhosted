# Open WebUI

Open WebUI is a self-hosted ChatGPT alternative for local and cloud LLMs with built-in RAG; according to the project, it is built to run entirely offline.

- **Version verified:** `0.12.5`
- **Category:** Local & Cloud LLM Interfaces
- **Replaces:** Character.ai, ChatGPT, Claude, Perplexity AI, Phind, Poe
- **License:** Open WebUI License
- **Peak RAM:** 2030 MB
- **Boot time:** 292s (pull: 236s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T21:45:03Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/open-webui#install
- **Upstream repo:** https://github.com/open-webui/open-webui

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/open-webui#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used by smoke tests to register the initial administrator account. |
| `WEBUI_SECRET_KEY` | generate (`hex64`) | Random string that signs login tokens. |
| `WEBUI_URL` | `http://localhost:3000` | Public URL where users reach Open WebUI. Set to your domain or public IP in production. |

## First run

1. Set WEBUI_URL in .env to your public URL (e.g. http://<your-server>:3000) before starting.
2. Open http://<your-server>:3000 right after start and register; the first registered user automatically claims the administrator account.
3. Public signup remains open by default; close it or require admin approval under Admin Panel → Settings → General → New User Signup, then connect your model server under Admin Panel → Settings → Connections.

## Pinned images

- `ghcr.io/open-webui/open-webui:0.12.5` (`sha256:03443b8de6b617da9d900edd09b4bf1cb0ddbfdcba6afb42c548336a0b821ded`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
