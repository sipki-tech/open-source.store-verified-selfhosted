# Home Assistant

Home Assistant is an open-source home automation system; according to the project, it puts local control and privacy first and runs on a local server.

- **Version verified:** `2026.10.4`
- **Category:** Smart Home & IoT
- **Replaces:** Amazon Alexa, Apple Home, Aqara Home, Google Home, Philips Hue, Samsung SmartThings, Tuya Smart, Xiaomi Home
- **License:** Apache-2.0
- **Peak RAM:** 1606 MB
- **Boot time:** 4s (pull: 159s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T01:19:31Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/home-assistant#install
- **Upstream repo:** https://github.com/home-assistant/core

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/home-assistant#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8123`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used only by automated smoke checks to complete the onboarding wizard; not read by Home Assistant or compose.yml. |
| `TZ` | `UTC` | Time zone for Home Assistant. |

## First run

1. Open http://<your-server>:8123 in your browser immediately after start: the initial onboarding wizard is unauthenticated and open, and ADMIN_PASSWORD is not read by the container.
2. Create your administrator account by setting your name, username, and password, then set your home location and unit preferences.
3. Add integrations under Settings → Devices & services (without host networking, local discovery, HomeKit, and Google Cast are disabled). Put an HTTPS reverse proxy in front of 8123; login over plain http on a public VPS is cleartext and browsers block the Assist microphone without HTTPS. Proxied requests fail with 400 otherwise: edit /config/configuration.yaml in the homeassistant-config volume (e.g. docker compose exec homeassistant vi /config/configuration.yaml) and list the proxy IP/subnet in trusted_proxies under http: with use_x_forwarded_for: true.

## Pinned images

- `ghcr.io/home-assistant/home-assistant:2026.10.4` (`sha256:23f4dfbb69ce76315dbc4de7915504f1c2dcecd7ca2648113a493a385972e133`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
