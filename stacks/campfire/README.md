# Campfire

Campfire is self-hosted group chat by 37signals, an alternative to Slack, with an MIT-licensed, single-container setup on SQLite.

- **Version verified:** `1.5.6`
- **Category:** Team Chat & Collaboration
- **Replaces:** Campsite, Chanty, Microsoft Teams, Pumble, Slack, Twist, Zoho Cliq
- **License:** MIT
- **Peak RAM:** 1691 MB
- **Boot time:** 4s (pull: 39s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-03T03:15:59Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/campfire#install
- **Upstream repo:** https://github.com/basecamp/once-campfire

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/campfire#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `SECRET_KEY_BASE` | generate (`hex64`) | Rails secret key base for verifying session cookies and cryptographic tokens. |

## First run

1. Open http://<your-server> in your browser to complete the initial setup wizard and create the administrator account.
2. Complete the first-run form immediately to secure the instance, as the first visitor claims the admin account.
3. Configure your public domain and enable SSL in production by setting TLS_DOMAIN or placing a TLS-terminating reverse proxy in front of Campfire.

## Pinned images

- `ghcr.io/basecamp/once-campfire:1.5.6` (`sha256:cd6cd7e1d4cb22a70db4c13b9f99fd4284a80a404f52e56fdf64deb4d6ecdcc7`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
