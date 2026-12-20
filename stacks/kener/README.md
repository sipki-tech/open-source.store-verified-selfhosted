# Kener

Kener is a self-hosted status page, an alternative to Statuspage, with multi-protocol uptime checks and incident timelines.

- **Version verified:** `4.1.11`
- **Category:** Uptime & Status Pages
- **Replaces:** BetterStack, Checkly, Datadog, FireHydrant, Incident.io, Instatus, Oh Dear, Opsgenie, PagerDuty, Pulsetic, Rootly, Statuspage, Uptime Robot
- **License:** MIT
- **Peak RAM:** 1678 MB
- **Boot time:** 17s (pull: 131s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-03T02:04:44Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/kener#install
- **Upstream repo:** https://github.com/rajnandan1/kener

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/kener#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password set for the initial admin user during smoke testing. |
| `KENER_SECRET_KEY` | generate (`hex64`) | Random secret key used to sign sessions, tokens, and hashes. |
| `ORIGIN` | `http://localhost:3000` | Public URL where visitors reach Kener (set this to your external domain or IP). |

## First run

1. Open http://<your-server>:3000/account/signin and complete the registration form to create the initial administrator account.
2. Set ORIGIN in .env to your public URL (e.g. https://status.example.com) and restart the container if accessing through a domain name or reverse proxy.
3. Configure monitors and status page branding under Manage → Monitors and Site Configurations.

## Pinned images

- `rajnandan1/kener:4.1.11` (`sha256:a63eda9673b3c74a0f43dfdc7c6e3a4a4b8be5b3fd20016347f7d4328cbe35ff`)
- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
