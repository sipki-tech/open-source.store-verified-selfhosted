# Notifuse

According to the project, Notifuse has a visual MJML builder and several delivery providers. It is source-available under BUSL-1.1 since version 40.0.

- **Version verified:** `42.1`
- **Category:** Email Marketing & Campaigns
- **Replaces:** ActiveCampaign, AutoSend, Beehiiv, Bento, Brevo, Campaign Monitor, ConvertKit, GetResponse, Klaviyo, Loops, Mailchimp, MailerLite, Moosend, Resend, SendGrid, Sendinblue, Substack, Userlist
- **License:** BUSL-1.1
- **Peak RAM:** 1324 MB
- **Boot time:** 6s (pull: 36s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-03T12:32:26Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/notifuse#install
- **Upstream repo:** https://github.com/notifuse/notifuse

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/notifuse#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `API_ENDPOINT` | `http://localhost:8080` | Public URL of the Notifuse instance used for links and redirects. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |
| `SECRET_KEY` | generate (`base64-32`) | 32-byte base64 encryption key for stored credentials, session tokens, and API keys. |

## First run

1. Open http://<your-server>:8080 to complete the setup wizard and configure your root administrator email immediately before anyone else accesses the instance.
2. Set API_ENDPOINT in your environment to your public URL (e.g., https://emails.example.com) so tracking links, unsubscribes, and redirects resolve correctly.
3. Configure your SMTP server settings during setup or in the admin console to send verification emails and newsletters.

## Pinned images

- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `notifuse/notifuse:v42.1` (`sha256:71f90b3ad6b162e865fac813b56987e55728f0cd51a08c0604b54c641cd851e8`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
