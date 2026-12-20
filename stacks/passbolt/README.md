# Passbolt

Passbolt is an open-source, self-hosted alternative to Keeper that provides team credential management with OpenPGP end-to-end encryption.

- **Version verified:** `5.17.0`
- **Category:** Password Managers
- **Replaces:** CyberArk Conjur, Keeper, Keeper Secrets Manager
- **License:** AGPL-3.0
- **Peak RAM:** 1451 MB
- **Boot time:** 9s (pull: 36s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 2)
- **Verified on:** `2026-11-03T00:18:13Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/passbolt#install
- **Upstream repo:** https://github.com/passbolt/passbolt_api

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/passbolt#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_FULL_BASE_URL` | `http://localhost:80` | Public URL of the Passbolt instance (e.g. https://passbolt.example.com); browser extensions require HTTPS in production. |
| `DB_PASSWORD` | generate (`password`) | Password for the Passbolt MariaDB database user. |

## First run

1. Configure APP_FULL_BASE_URL in .env with your public HTTPS URL (e.g. https://passbolt.<your-server>) and put an HTTPS reverse proxy (such as Caddy, Nginx, or Traefik) in front of port 80; Passbolt and its browser extensions require HTTPS for end-to-end encryption.
2. Create your initial administrator account by running `docker compose exec passbolt su -s /bin/bash -c "source /etc/environment && bin/cake passbolt register_user -u admin@<your-domain> -f Admin -l User -r admin" www-data`.
3. Open the generated one-time setup URL in a browser with the Passbolt extension installed to configure your master passphrase, generate your OpenPGP keys, and complete setup.

## Pinned images

- `passbolt/passbolt:5.17.0-1-ce` (`sha256:e076a26c92a542f075dd138a78b8c5dea3361156383aa0a18c7dd8cdb3aff44f`)
- `mariadb:10.11.19` (`sha256:d769e37960821dfdcf096954f6e7ac89f747e116c1bba98e48edd265dfc7deae`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
