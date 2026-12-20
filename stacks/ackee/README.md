# Ackee

Ackee is a self-hosted, cookieless alternative to Google Analytics that tracks pageviews and custom events through a clean UI and native GraphQL API.

- **Version verified:** `3.7.1`
- **Category:** Web Analytics
- **Replaces:** Clicky, Fathom Analytics, Google Analytics, GoSquared, Simple Analytics, Statcounter
- **License:** MIT
- **Peak RAM:** 1701 MB
- **Boot time:** 9s (pull: 40s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T03:33:45Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/ackee#install
- **Upstream repo:** https://github.com/electerious/ackee

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/ackee#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ACKEE_PASSWORD` | generate (`password`) | Password for the administrator account. |
| `ACKEE_USERNAME` | `admin` | Username for the administrator account. |

## First run

1. Open http://<your-server>:3000 and log in with your configured ACKEE_USERNAME and ACKEE_PASSWORD credentials.
2. Go to Settings → Domains and add your first domain to get its unique domain ID.
3. Embed the tracking snippet into your websites with data-ackee-server set to http://<your-server>:3000 and data-ackee-domain-id set to your domain ID.

## Pinned images

- `electerious/ackee:3.7.1` (`sha256:ad7ef00b9552971177ef9deea02846aea512a6f28bbb32782fc66e62f13fac62`)
- `mongo:8.0.20` (`sha256:098862b1339f031900ca66cf8fef799e616d6324fa41b9a263f2ec899552c1ef`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
