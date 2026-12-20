# Firefly III

Firefly III is a self-hosted personal finance manager with double-entry bookkeeping, rule-based automation, and strict local data privacy.

- **Version verified:** `6.7.9`
- **Category:** Accounting & Invoicing
- **Replaces:** —
- **License:** AGPL-3.0
- **Peak RAM:** 1375 MB
- **Boot time:** 12s (pull: 74s)
- **Containers:** 3
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T19:30:28Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/firefly-iii#install
- **Upstream repo:** https://github.com/firefly-iii/firefly-iii

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/firefly-iii#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used only by verification smoke checks to register the initial administrator; not read by Firefly III or compose.yml. |
| `APP_KEY` | generate (`hex32`) | 32-character random encryption key for sessions and data. |
| `APP_URL` | `http://localhost:8080` | Public URL where Firefly III is accessible. |
| `DB_PASSWORD` | generate (`password`) | Password of the bundled MariaDB database. |
| `STATIC_CRON_TOKEN` | generate (`hex32`) | 32-character static secret token to trigger Firefly III cron jobs. |

## First run

1. Set APP_URL in .env to your public URL (e.g. http://<your-server>:8080 or https://firefly.example.com) before starting.
2. Open http://<your-server>:8080 in your browser right after start and register immediately; the initial setup is unauthenticated and the first visitor claims the administrator account (ADMIN_PASSWORD in .env is not used by Firefly III). Once registered, single-user mode closes public signups automatically.
3. Complete the first-time onboarding prompt to select your primary currency and create your initial asset bank account.

## Pinned images

- `fireflyiii/core:version-6.7.9` (`sha256:d51ab6a3a7b91a5c892441578e0da7f2935f84f36bd1151fc3833acc6e060871`)
- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `alpine:3.21.3` (`sha256:a8560b36e8b8210634f77d9f7f9efd7ffa463e380b75e2e74aff4511df3ef88c`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
