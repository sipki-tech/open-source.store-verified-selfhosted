# Resume Matcher

Self-hosted, Apache-2.0 ATS tool that rewrites resumes to a job description locally with Ollama or your own LLM key, unlike Jobscan's paid cloud scanner.

- **Version verified:** `1.4.0`
- **Category:** Applicant Tracking (ATS)
- **Replaces:** —
- **License:** Apache-2.0
- **Peak RAM:** 544 MB
- **Boot time:** 4s (pull: 73s)
- **Containers:** 1
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-01T08:50:09Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/resume-matcher#install
- **Upstream repo:** https://github.com/srbhr/Resume-Matcher

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/resume-matcher#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `FRONTEND_BASE_URL` | `http://localhost:3000` | Public URL where Resume Matcher is accessed; set to your domain or reverse proxy URL. |

## First run

1. Resume Matcher has no built-in authentication and stores resumes and LLM API keys. Port 3000 is bound to 127.0.0.1: access it from outside <your-server> through an SSH tunnel (ssh -L 3000:127.0.0.1:3000 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. If exposing through a reverse proxy, set FRONTEND_BASE_URL in .env to your public URL (e.g. https://resume.<your-server>) so that CORS and host-guard validation allow your requests.
3. On a fresh install, open http://localhost:3000 (via your SSH tunnel) to view the empty workspace, open Settings to add your LLM API key (OpenAI, Anthropic, Gemini, Groq, etc.), and upload your master resume to start matching against job postings.

## Pinned images

- `ghcr.io/srbhr/resume-matcher:1.4.0` (`sha256:ae84bc6f14fefb83d7ee1fcd0d527a5e09ae4ec5082f2d5f277647623c7f5d57`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
