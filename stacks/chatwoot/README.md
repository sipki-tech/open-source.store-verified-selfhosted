# Chatwoot

Chatwoot is an open-source helpdesk and an alternative to Intercom and Zendesk, with self-hosted omnichannel support across email, WhatsApp, and live chat.

- **Version verified:** `4.19.1`
- **Category:** Helpdesk & Support
- **Replaces:** Freshdesk, Front, Gorgias, HappyFox, Help Scout, Intercom, Kustomer, Zendesk
- **License:** MIT
- **Peak RAM:** 2143 MB
- **Boot time:** 22s (pull: 201s)
- **Containers:** 4
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-10-31T22:06:52Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/chatwoot#install
- **Upstream repo:** https://github.com/chatwoot/chatwoot

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/chatwoot#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `FRONTEND_URL` | `http://localhost:3000` | Public URL where Chatwoot is accessible; change to your domain (e.g. https://chat.example.com) for email and widget links. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database user. |
| `SECRET_KEY_BASE` | generate (`hex64`) | Secret key for verifying the integrity of signed cookies. |

## First run

1. Open http://<your-server>:3000 immediately to complete the onboarding wizard and claim the super admin account.
2. Put a TLS reverse proxy on a domain in front of port 3000, set FRONTEND_URL in .env to that public https URL (e.g. https://chat.example.com), then run `docker compose up -d` to apply; HTTPS is needed for the widget on https sites and without a proxy logins travel over plain HTTP.
3. SMTP is not configured by default: for outbound email (agent invitations, password reset, notifications), add SMTP_ADDRESS, SMTP_PORT, SMTP_USERNAME, SMTP_PASSWORD and MAILER_SENDER_EMAIL to .env and run `docker compose up -d`.
4. Go to Settings → Inboxes to connect your first communication channel, or access http://<your-server>:3000/super_admin for instance settings.

## Pinned images

- `chatwoot/chatwoot:v4.19.1` (`sha256:a0d571a3a2f78f4fa4b1d7c21a53309c0184068d6021b3664ab37788faef04c1`)
- `chatwoot/chatwoot:v4.19.1` (`sha256:a0d571a3a2f78f4fa4b1d7c21a53309c0184068d6021b3664ab37788faef04c1`)
- `pgvector/pgvector:0.8.0-pg16` (`sha256:a132765ec351c65111b5b675928a3a0515a466a40f97277329db8b8209ad8bc9`)
- `redis:7.4-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
