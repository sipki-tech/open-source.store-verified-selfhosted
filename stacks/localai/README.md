# LocalAI

LocalAI is a self-hosted AI engine that is an alternative to cloud APIs like GitHub Copilot, with local inference across modular backends on CPU and GPU.

- **Version verified:** `4.12.1`
- **Category:** AI Coding Assistants
- **Replaces:** Blackbox AI, Codeium, Cody by Sourcegraph, GitHub Copilot, Poe, Tabnine
- **License:** MIT
- **Peak RAM:** 1420 MB
- **Boot time:** 0s (pull: 40s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-01T03:21:13Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/localai#install
- **Upstream repo:** https://github.com/mudler/LocalAI

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/localai#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LOCALAI_API_KEY` | generate (`hex32`) | API key required to authenticate API requests and access the WebUI. |

## First run

1. Open http://<your-server>:8080 in your browser to access the LocalAI WebUI dashboard, and enter the generated LOCALAI_API_KEY from .env to log in.
2. Configure OpenAI-compatible API clients with base URL http://<your-server>:8080/v1 and the generated LOCALAI_API_KEY from .env as the API key.
3. Install models from the Models gallery in the WebUI or place model files into the models volume directory.

## Pinned images

- `localai/localai:v4.12.1` (`sha256:c8556c4f7b6dd9b76e915d515ab5cfe5a765d8ea8fd3f0cf563f9c690b48a7f4`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
