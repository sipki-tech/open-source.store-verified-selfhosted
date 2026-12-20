# YOURLS

YOURLS is a self-hosted URL shortener, an alternative to services like TinyURL, with custom domain links and click analytics.

- **Version verified:** `1.10.6`
- **Category:** URL Shorteners
- **Replaces:** Bitly, BL.INK, Ow.ly, Rebrandly, Short.io, T2M URL Shortener, TinyURL
- **License:** MIT
- **Peak RAM:** 1289 MB
- **Boot time:** 6s (pull: 34s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-02T02:52:48Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/yourls#install
- **Upstream repo:** https://github.com/YOURLS/YOURLS

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/yourls#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `YOURLS_COOKIEKEY` | generate (`hex64`) | Secret key used to encrypt auth cookies. |
| `YOURLS_DB_PASS` | generate (`password`) | Root password for the MariaDB database. |
| `YOURLS_PASS` | generate (`password`) | Password for the administrator account. |
| `YOURLS_SITE` | `http://localhost:8080` | Public URL of the YOURLS installation without trailing slash (e.g. http://<your-server>:8080). |
| `YOURLS_USER` | `admin` | Username for the administrator account. |

## First run

1. Open http://<your-server>:8080/admin/ in your browser and click 'Install YOURLS' to create the database tables; administrator credentials are pre-configured in your .env file.
2. Sign in to the YOURLS administration interface with the administrator credentials (username defined by YOURLS_USER, password generated in YOURLS_PASS).
3. Set YOURLS_SITE in .env to your public URL (e.g. https://<your-server>:8080) so that shortened links use your public domain.

## Pinned images

- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `yourls:1.10.6-apache` (`sha256:9da74a9e9fa2becdc59f8b2dca57c4f1485b1b999d81975a58171444f2a02489`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
