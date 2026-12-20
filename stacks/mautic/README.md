# Mautic

Self-hosted marketing automation platform, an alternative to ActiveCampaign, with visual campaign workflows and behavioral lead scoring.

- **Version verified:** `7.2.2`
- **Category:** Email Marketing & Campaigns
- **Replaces:** ActiveCampaign, AWeber, Brevo, Constant Contact, ConvertKit, GetResponse, Klaviyo, Mailchimp
- **License:** GPL-3.0
- **Peak RAM:** 3644 MB
- **Boot time:** 12s (pull: 252s)
- **Containers:** 4
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-02T05:46:21Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/mautic#install
- **Upstream repo:** https://github.com/mautic/mautic

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/mautic#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Administrator password used by verification smoke tests to install Mautic. |
| `DB_PASSWORD` | generate (`password`) | Password for the Mautic MariaDB database user. |
| `MARIADB_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MariaDB database server. |
| `MAUTIC_URL` | `http://localhost:8080` | Base URL used by verification smoke tests to install Mautic; production installs configure the site URL during the web installation wizard or under Settings → Configuration → System Settings. |

## First run

1. Open http://<your-server>:8080 in your browser immediately after startup to complete the installation wizard and create your administrator account; the web installer is open and unauthenticated until completed.
2. Sign in to the administration dashboard at http://<your-server>:8080/s/login with the administrator credentials created during setup.
3. Access the web installer at your public URL or set Site URL in Settings → Configuration → System Settings so tracking links, landing pages, and email redirects use your public domain.

## Pinned images

- `mautic/mautic:7.2.2-apache` (`sha256:83461b9ec7c109413281490180e1f96c379aa935bd92f80c68294f98487a9015`)
- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `mautic/mautic:7.2.2-apache` (`sha256:83461b9ec7c109413281490180e1f96c379aa935bd92f80c68294f98487a9015`)
- `mautic/mautic:7.2.2-apache` (`sha256:83461b9ec7c109413281490180e1f96c379aa935bd92f80c68294f98487a9015`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
