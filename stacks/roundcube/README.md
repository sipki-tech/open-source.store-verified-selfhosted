# Roundcube

Roundcube provides self-hosted open-source webmail for IMAP servers, an alternative to Microsoft Outlook, with browser-based message triage.

- **Version verified:** `1.7.5`
- **Category:** Email Clients & Productivity
- **Replaces:** Apple Mail, Canary Mail, eM Client, Mailbird, Newton Mail, Microsoft Outlook, Spark Mail, Superhuman
- **License:** GPL-3.0
- **Peak RAM:** 1353 MB
- **Boot time:** 3s (pull: 32s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T21:31:21Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/roundcube#install
- **Upstream repo:** https://github.com/roundcube/roundcubemail

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/roundcube#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ROUNDCUBEMAIL_DEFAULT_HOST` | `mail.example.com` | Hostname or IP of the IMAP server (e.g. mail.example.com or tls://mail.example.com). |
| `ROUNDCUBEMAIL_DES_KEY` | generate (`password`) | 24-character secret key for session encryption and temporary password storage. |
| `ROUNDCUBEMAIL_SMTP_SERVER` | `mail.example.com` | Hostname or IP of the SMTP server for outgoing emails. |

## First run

1. Open http://<your-server>:8000 in your browser to access the Roundcube Webmail login page.
2. Configure ROUNDCUBEMAIL_DEFAULT_HOST and ROUNDCUBEMAIL_SMTP_SERVER in .env with the hostnames or IP addresses of your IMAP and SMTP mail servers.
3. Log in using the email address and password of an existing user account on your IMAP server.

## Pinned images

- `roundcube/roundcubemail:1.7.5-apache` (`sha256:e440257796672b039072bfb09c678984141559f8ff0ddff804bf21e7261d2b65`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
