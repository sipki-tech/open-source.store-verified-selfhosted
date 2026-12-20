# Apache Superset

Apache Superset is an open-source BI platform and an alternative to Tableau, with in-place SQL querying and direct database drivers.

- **Version verified:** `6.1.0`
- **Category:** Business Intelligence & BI
- **Replaces:** Domo, Looker, MicroStrategy, Mode, Power BI, Qlik Sense, Sisense, Tableau
- **License:** Apache-2.0
- **Peak RAM:** 1246 MB
- **Boot time:** 27s (pull: 148s)
- **Containers:** 3
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T23:17:38Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/superset#install
- **Upstream repo:** https://github.com/apache/superset

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/superset#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8088`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial password for the admin account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |
| `SUPERSET_SECRET_KEY` | generate (`hex64`) | Secret key used to encrypt user sessions and sensitive metadata. |

## First run

1. Open http://<your-server>:8088 in your browser and sign in with username admin and the ADMIN_PASSWORD generated in .env.
2. Change the admin password right away by clicking the user profile menu at the top right and selecting Reset Password or Edit Profile.
3. Connect your databases under Settings → Database Connections to start creating datasets and dashboards.

## Pinned images

- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `apache/superset:6.1.0-dev` (`sha256:be6a6d4938aeb7888bd29cd4b84fa37c6d071c36ae19fef8b929024bf6d5ab8f`)
- `apache/superset:6.1.0-dev` (`sha256:be6a6d4938aeb7888bd29cd4b84fa37c6d071c36ae19fef8b929024bf6d5ab8f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
