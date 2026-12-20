# Shlink

Shlink is a self-hosted alternative to Bitly that provides custom short links and click tracking on your own domain.

- **Version verified:** `5.1.8`
- **Category:** URL Shorteners
- **Replaces:** Bitly, BL.INK, Ow.ly, Rebrandly, Short.io, Sniply, T2M URL Shortener, TinyURL
- **License:** MIT
- **Peak RAM:** 1416 MB
- **Boot time:** 9s (pull: 25s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-03T01:42:02Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/shlink#install
- **Upstream repo:** https://github.com/shlinkio/shlink

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/shlink#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DEFAULT_DOMAIN` | `localhost:8080` | Default domain and port used for generating short URLs without protocol (e.g. s.example.com); set to your public domain in production. |
| `INITIAL_API_KEY` | generate (`hex32`) | Initial administrator API key for managing Shlink via the REST API and web clients. |
| `IS_HTTPS_ENABLED` | `false` | Whether generated short URLs use the https protocol; set to true in production when serving behind SSL/TLS. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database. |

## First run

1. Set DEFAULT_DOMAIN in .env to your public short domain (e.g. s.example.com), and set IS_HTTPS_ENABLED to true if your reverse proxy handles SSL/TLS termination.
2. Use the INITIAL_API_KEY generated in .env to authenticate REST API requests or connect an administration interface such as the official Shlink Web Client (https://app.shlink.io).
3. Access your shortened URLs at http://<your-server>:8080/<shortCode> or through your configured public domain.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `shlinkio/shlink:5.1.8` (`sha256:68a722f7677008a50ccf3a9e570966bc37d7627fe6a870b86be28c5dcf9085ee`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
