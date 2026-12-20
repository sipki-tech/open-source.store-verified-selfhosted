# Bugsink

Bugsink is a self-hosted error tracker, an alternative to cloud crash trackers, that ingests Sentry SDK events in a single container.

- **Version verified:** `2.6.2`
- **Category:** Application Performance Monitoring
- **Replaces:** BugHerd, Bugsnag, Datadog, LogRocket, New Relic
- **License:** LicenseRef-PolyForm-Shield-1.0.0
- **Peak RAM:** 1496 MB
- **Boot time:** 9s (pull: 83s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-03T12:54:52Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/bugsink#install
- **Upstream repo:** https://github.com/bugsink/bugsink

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/bugsink#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@example.com` | Email address of the initial administrator account. |
| `ADMIN_PASSWORD` | generate (`password`) | Password of the initial administrator account. |
| `BASE_URL` | `http://localhost:8000` | Public URL of the Bugsink instance; configure to your domain in production. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the Bugsink PostgreSQL database. |
| `SECRET_KEY` | generate (`hex64`) | Cryptographic secret key for signing sessions and tokens. |

## First run

1. Open http://<your-server>:8000 and sign in with the configured ADMIN_EMAIL and ADMIN_PASSWORD.
2. Update BASE_URL to your public domain or IP so that generated Sentry DSNs and links use the correct host.
3. Create a project in the web UI to obtain its Sentry DSN and configure it in your applications.

## Pinned images

- `bugsink/bugsink:2.6.2` (`sha256:a013fe0da745b753d65f9816020d36f91620e6d1c62ac22d82463b3a6ec2d71e`)
- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
