# Domoticz

Domoticz is an open-source home automation system with a web interface; according to the project, it supports 150+ hardware types, including Z-Wave and Zigbee.

- **Version verified:** `2026.4`
- **Category:** Smart Home & IoT
- **Replaces:** Amazon Alexa, Apple Home, Aqara Home, Google Home, Philips Hue, Samsung SmartThings, Tuya Smart, Xiaomi Home
- **License:** GPL-3.0
- **Peak RAM:** 1349 MB
- **Boot time:** 3s (pull: 204s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T06:49:39Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/domoticz#install
- **Upstream repo:** https://github.com/domoticz/domoticz

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/domoticz#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DOMOTICZ_ADMIN_PASSWORD` | generate (`password`) | Initial administrator password for Domoticz. |
| `TZ` | `UTC` | Time zone for Domoticz timers and scheduling. |

## First run

1. Open http://<your-server>:8080 in your browser and sign in using username admin and the generated DOMOTICZ_ADMIN_PASSWORD from .env.
2. Change the administrator password or configure users under Setup → Users (and Setup → My Profile).
3. Put an HTTPS reverse proxy in front of port 8080 before exposing Domoticz to the internet: plain HTTP transmits credentials and API calls unencrypted, and modern features like WebAuthn/passkeys require HTTPS.

## Pinned images

- `domoticz/domoticz:2026.4` (`sha256:ece392300d055395cac0b4edea4451b31f765ff5339e5597ca77371be8d7e93a`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
