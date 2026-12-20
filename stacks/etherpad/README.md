# Etherpad

Etherpad is an open-source text editor, an alternative to Google Docs, for real-time collaborative drafting with distinct author colors and revision playback.

- **Version verified:** `3.3.12`
- **Category:** Collaborative Documents
- **Replaces:** Apple iWork, Bit.ai, Box Notes, Dropbox Paper, Google Docs, Google Workspace, Hancom Office, Microsoft 365, Microsoft Word Online, Polaris Office, Quip Docs, SoftMaker Office, WPS Office, Zoho Workplace, Zoho Writer
- **License:** Apache-2.0
- **Peak RAM:** 1611 MB
- **Boot time:** 9s (pull: 56s)
- **Containers:** 2
- **Checks passed:** 23/23 (security findings: 0)
- **Verified on:** `2026-11-01T19:40:48Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/etherpad#install
- **Upstream repo:** https://github.com/ether/etherpad-lite

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/etherpad#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9001`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password for the admin account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database. |
| `PUBLIC_URL` | `http://localhost:9001` | Public URL where users access Etherpad; change to your domain in production. |

## First run

1. Open http://<your-server>:9001 and sign in with username admin and ADMIN_PASSWORD from .env to create and edit pads.
2. Access the admin dashboard at http://<your-server>:9001/admin/ with username admin and the ADMIN_PASSWORD from .env.
3. Set PUBLIC_URL in .env to your public domain (e.g. https://pad.example.com) so shared link previews and canonical pad URLs resolve properly.

## Pinned images

- `etherpad/etherpad:3.3.12` (`sha256:e240564a6897845ee665b02c35853564c0866aafc4641f04c94ce82813373194`)
- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
