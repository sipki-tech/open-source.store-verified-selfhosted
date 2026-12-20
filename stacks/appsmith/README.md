# Appsmith

Self-hosted open-source internal tool builder that turns databases and APIs into reactive admin panels, an alternative to Retool.

- **Version verified:** `2.5.1`
- **Category:** Internal Tool Builders
- **Replaces:** AppSheet, Glide, Mendix, OutSystems, Retool
- **License:** Apache-2.0
- **Peak RAM:** 2330 MB
- **Boot time:** 58s (pull: 147s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 2)
- **Verified on:** `2026-10-23T20:59:43Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/appsmith#install
- **Upstream repo:** https://github.com/appsmithorg/appsmith

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/appsmith#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APPSMITH_ENCRYPTION_PASSWORD` | generate (`password`) | Encryption password for securing datasource credentials. |
| `APPSMITH_ENCRYPTION_SALT` | generate (`password`) | Encryption salt for securing datasource credentials. |

## First run

1. Open http://<your-server>:8080 right after start and set up your administrator account immediately; the first visitor claims instance superuser access.
2. Public signup is enabled by default: disable it under Admin Settings → Authentication → Form Login: turn off signup to prevent unauthorized user registrations.
3. Appsmith is served over plain HTTP on port 8080: put an HTTPS reverse proxy in front so administrator logins and datasource credentials travel encrypted.

## Pinned images

- `appsmith/appsmith-ce:v2.5.1` (`sha256:34c0e17ba97cc4c85e1c54ce1fa02c1031d0e6c4aecbe19f8f6daca5a3df53b2`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
