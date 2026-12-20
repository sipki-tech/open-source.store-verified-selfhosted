# Vaultwarden

Vaultwarden is a lightweight self-hosted alternative to 1Password and LastPass, providing full Bitwarden client compatibility with minimal resource usage.

- **Version verified:** `1.37.4`
- **Category:** Password Managers
- **Replaces:** 1Password, Dashlane, LastPass, RoboForm, Sticky Password
- **License:** AGPL-3.0
- **Peak RAM:** 259 MB
- **Boot time:** 0s (pull: 22s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T15:45:39Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/vaultwarden#install
- **Upstream repo:** https://github.com/dani-garcia/vaultwarden

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/vaultwarden#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DOMAIN` | `http://localhost:8000` | Public HTTPS URL of the vault, e.g. https://vault.example.com; browsers only unlock the web vault over HTTPS. |

## First run

1. Configure DOMAIN in .env with your public HTTPS URL (e.g. https://vault.<your-server>) and put an HTTPS reverse proxy (such as Caddy, Traefik, or Nginx) in front of 127.0.0.1:8000; browsers require HTTPS to enable the WebCrypto API needed to unlock the vault.
2. Open your public HTTPS URL, click "Create account", and register your account immediately; on a fresh install no accounts exist and the first account has no special server privileges.
3. Public registration is open by default: once you have registered, disable open signups by adding SIGNUPS_ALLOWED=false to your compose environment to prevent unauthorized registrations, or set ADMIN_TOKEN to manage users via /admin.

## Pinned images

- `vaultwarden/server:1.37.4` (`sha256:efb3cde962015fcc036b2ea625242248611943b27212ebf4392841fb30fad055`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
