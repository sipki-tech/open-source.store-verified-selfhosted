# FreeScout

FreeScout is a self-hosted Help Scout alternative for teams, offering an email-first shared mailbox with zero seat fees and modular integrations.

- **Version verified:** `1.8.249`
- **Category:** Helpdesk & Support
- **Replaces:** Freshdesk, Front, Gorgias, HappyFox, Help Scout, Intercom, Kustomer, Zendesk
- **License:** AGPL-3.0
- **Peak RAM:** 533 MB
- **Boot time:** 21s (pull: 31s)
- **Containers:** 2
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-03T03:46:58Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/freescout#install
- **Upstream repo:** https://github.com/freescout-helpdesk/freescout

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/freescout#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@example.com` | Email address for the initial administrator user created on first startup. |
| `ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator user. |
| `APP_TRUSTED_HOSTS` | `localhost,127.0.0.1,oss-verify.example` | Comma-separated list of trusted host headers when accessing FreeScout via alternate domains or proxies. |
| `APP_URL` | `http://localhost:8080` | Public URL where FreeScout is reached; set to your public domain (e.g. https://freescout.example.com) in production. |
| `DB_PASSWORD` | generate (`password`) | Password for the MariaDB database user. |
| `DB_ROOT_PASSWORD` | generate (`password`) | Root password for the MariaDB database server. |

## First run

1. Set APP_URL in .env to your public URL (e.g. https://freescout.example.com or http://<your-server>:8080) and review the generated ADMIN_EMAIL and ADMIN_PASSWORD before starting the container.
2. Open http://<your-server>:8080 in your browser and sign in using the administrator email (admin@example.com) and the password from ADMIN_PASSWORD in .env.
3. Go to Manage → Mailboxes to create your first mailbox and configure your IMAP/SMTP connection settings for inbound and outbound email.

## Pinned images

- `nfrastack/freescout:2.2.23` (`sha256:1b22ddbc4f044ad838a885d091980554f9e9c477a006106bb3bca23f9728e5e9`)
- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
