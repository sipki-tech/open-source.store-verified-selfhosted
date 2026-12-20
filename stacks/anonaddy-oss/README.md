# AnonAddy OSS

AnonAddy OSS is a self-hosted email forwarding stack that provides unlimited on-the-fly aliases and PGP encryption without SaaS subscription fees.

- **Version verified:** `1.7.3`
- **Category:** Private Email & Alias Services
- **Replaces:** AnonAddy Premium, SimpleLogin Premium
- **License:** AGPL-3.0
- **Peak RAM:** 1214 MB
- **Boot time:** 12s (pull: 30s)
- **Containers:** 3
- **Checks passed:** 22/22 (security findings: 0)
- **Verified on:** `2026-11-03T03:25:27Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/anonaddy-oss#install
- **Upstream repo:** https://github.com/anonaddy/anonaddy

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/anonaddy-oss#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator user created during smoke testing. |
| `ANONADDY_DOMAIN` | `example.com` | Primary domain name for email forwarding; set to your custom domain in production. |
| `ANONADDY_SECRET` | generate (`hex64`) | Secret key used for custom domain verification and return path signatures. |
| `APP_KEY` | generate (`base64-32`) | 32-byte base64 encryption key for application sessions and encrypted attributes. |
| `APP_URL` | `http://localhost:8000` | Public URL where addy.io is reached; set to your public domain or IP in production. |
| `DB_PASSWORD` | generate (`password`) | Password for the MariaDB database user. |

## First run

1. Open http://<your-server>:8000 and sign in as username 'addy' after creating the administrator account using 'docker compose exec addy anonaddy tinker --execute="createUser(\'addy\', \'<your-email>\', \'<your-password>\', true);"'.
2. In your .env, set APP_URL to your public URL (http://<your-server>:8000) and ANONADDY_DOMAIN to your email forwarding domain.

## Pinned images

- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `redis:7.4-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `anonaddy/anonaddy:1.7.3` (`sha256:5b467fdc3a0b14ff57ac5c69dbd912146bd964bd6c9044eee1eff4808548b366`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
