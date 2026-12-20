# Formbricks

Formbricks is an open-source, self-hosted alternative to Typeform and SurveyMonkey that keeps user feedback and in-app surveys on your own infrastructure.

- **Version verified:** `6.1.2`
- **Category:** Forms & Surveys
- **Replaces:** Alchemer, Formstack, Google Forms, Jotform, Paperform, SurveyMonkey, Typeform, Wufoo
- **License:** AGPL-3.0
- **Peak RAM:** 2494 MB
- **Boot time:** 20s (pull: 264s)
- **Containers:** 8
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-02T01:37:21Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/formbricks#install
- **Upstream repo:** https://github.com/formbricks/formbricks

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/formbricks#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `AUTHZED_DATABASE_PASSWORD` | generate (`password`) | Password for the SpiceDB user in PostgreSQL. |
| `AUTHZED_TOKEN` | generate (`hex32`) | Pre-shared key for authenticating with the SpiceDB authorization engine. |
| `BETTER_AUTH_SECRET` | generate (`hex64`) | Random secret used to sign session cookies and auth tokens. |
| `CRON_SECRET` | generate (`hex32`) | Secret token for securing internal cron endpoints. |
| `CUBEJS_API_SECRET` | generate (`hex32`) | Secret key for internal Cube analytics communication. |
| `CUBEJS_API_URL` | `http://localhost:4000` | Base URL for the internal Cube analytics API. |
| `ENCRYPTION_KEY` | generate (`hex64`) | 64-character hex key used to encrypt sensitive configuration data. |
| `HUB_API_KEY` | generate (`hex32`) | Secret token for internal Hub API requests. |
| `HUB_API_URL` | `http://localhost:8080` | Base URL for the internal Formbricks Hub API. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database superuser. |
| `WEBAPP_URL` | `http://localhost:3000` | Public URL of the Formbricks instance, e.g. https://surveys.example.com |

## First run

1. Open http://<your-server>:3000 to launch the Formbricks setup wizard and register the primary administrator account.
2. Configure WEBAPP_URL in .env to match your public domain so links, redirects, and survey embeds resolve correctly.
3. To enable transactional emails (invites and notifications), provide your SMTP credentials under SMTP_* in .env.

## Pinned images

- `ghcr.io/formbricks/formbricks:6.1.2` (`sha256:3ecf07c78935e5074514e004cef7687df755499538e419fb9fed034913ed1921`)
- `authzed/spicedb:v1.52.0` (`sha256:1d205e9e98e39d87f9640893a06787c854a77d1ffcc3f7ece5e3293896565aa9`)
- `ghcr.io/formbricks/formbricks:6.1.2` (`sha256:3ecf07c78935e5074514e004cef7687df755499538e419fb9fed034913ed1921`)
- `ghcr.io/formbricks/formbricks:6.1.2` (`sha256:3ecf07c78935e5074514e004cef7687df755499538e419fb9fed034913ed1921`)
- `pgvector/pgvector:pg18` (`sha256:c29f30688a9ad961691bdf0ec1650717cc132a5814619d80f80463d6e4c42e47`)
- `pgvector/pgvector:pg18` (`sha256:c29f30688a9ad961691bdf0ec1650717cc132a5814619d80f80463d6e4c42e47`)
- `authzed/spicedb:v1.52.0` (`sha256:1d205e9e98e39d87f9640893a06787c854a77d1ffcc3f7ece5e3293896565aa9`)
- `valkey/valkey:8.0.2` (`sha256:57bcc49c6ade1813ef25206c571b65b66bb0094235ff7fb767941622892297d9`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
