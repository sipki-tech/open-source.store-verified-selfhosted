# Collabora Online

Collabora Online is an open-source alternative to Microsoft 365 that brings self-hosted, server-rendered document editing to your web browser.

- **Version verified:** `26.04.5.2.1`
- **Category:** Office Suites
- **Replaces:** Apple iWork, Bit.ai, Box Notes, Dropbox Paper, Google Docs, Google Workspace, Hancom Office, Microsoft 365, Microsoft Word Online, Polaris Office, Quip Docs, SoftMaker Office, WPS Office, Zoho Workplace, Zoho Writer
- **License:** MPL-2.0
- **Peak RAM:** 676 MB
- **Boot time:** 4s (pull: 137s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T08:19:57Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/collabora-online#install
- **Upstream repo:** https://github.com/CollaboraOnline/online

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/collabora-online#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9980`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password for the Collabora Online administrator console. |
| `ALIASGROUP1` | `https://cloud.example.com:443` | Allowed WOPI host URL for your document storage (e.g. https://cloud.example.com:443); set this to your actual WOPI host URL. |

## First run

1. Put an HTTPS reverse proxy (such as Nginx, Caddy, or Traefik) terminating SSL in front of 127.0.0.1:9980, or access the admin console locally via SSH tunnel at http://localhost:9980/browser/dist/admin/admin.html.
2. Sign in to the admin console using username admin and the generated ADMIN_PASSWORD.
3. Set ALIASGROUP1 in .env to your WOPI host URL (e.g. https://cloud.example.com:443), and connect your WOPI client (such as Nextcloud or ownCloud) to your HTTPS reverse-proxy URL.

## Pinned images

- `collabora/code:26.04.5.2.1` (`sha256:c7415b963e32eb0986a562583f154d36d3d7a461e1ddfb660a95e87094328acb`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
