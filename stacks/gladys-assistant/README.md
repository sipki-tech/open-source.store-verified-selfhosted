# Gladys Assistant

Gladys Assistant is a privacy-first smart home alternative to Apple Home and Google Home, running local scenes, Zigbee devices, and cameras via Docker.

- **Version verified:** `5.3.1`
- **Category:** Smart Home & IoT
- **Replaces:** Apple Home, Google Home, Samsung SmartThings
- **License:** Apache-2.0
- **Peak RAM:** 1820 MB
- **Boot time:** 6s (pull: 103s)
- **Containers:** 1
- **Checks passed:** 23/23 (security findings: 0)
- **Verified on:** `2026-11-03T08:13:07Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/gladys-assistant#install
- **Upstream repo:** https://github.com/GladysAssistant/Gladys

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/gladys-assistant#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `GLADYS_ADMIN_PASSWORD` | generate (`password`) | Password set during automated smoke steps to create the initial admin account. |
| `JWT_SECRET` | generate (`hex64`) | Random 64-character secret key used to sign and verify JSON Web Tokens (JWT) for user sessions. |

## First run

1. Open http://<your-server> in your browser to start the initial setup wizard.
2. Fill in the onboarding form to create your administrator account (name, email, password, and language). The first visitor claims this account.
3. Follow the prompts to configure your house, rooms, and smart home integrations.

## Pinned images

- `gladysassistant/gladys:v5.3.1` (`sha256:648a0e53ffb1af1be3354008916d89611b26e14aeb6bac5c6f3c07ea43962c94`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
