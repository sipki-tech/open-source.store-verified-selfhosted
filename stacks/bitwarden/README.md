# Bitwarden

Bitwarden is an open-source password manager alternative to 1Password and LastPass, providing zero-knowledge vault encryption with self-hosting control.

- **Version verified:** `2026.10.1`
- **Category:** Password Managers
- **Replaces:** 1Password, Dashlane, Enpass, Keeper, LastPass, NordPass, RoboForm, Sticky Password
- **License:** AGPL-3.0
- **Peak RAM:** 1693 MB
- **Boot time:** 18s (pull: 621s)
- **Containers:** 2
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-02T01:12:23Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/bitwarden#install
- **Upstream repo:** https://github.com/bitwarden/server

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/bitwarden#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `BASE_URL` | `http://localhost:8080` | Public HTTPS URL of the vault, e.g. https://vault.example.com; browsers require HTTPS to unlock the web vault. |
| `BW_INSTALLATION_ID` | `11111111-2222-3333-4444-555555555555` | Installation ID in GUID format obtained from https://bitwarden.com/host. |
| `BW_INSTALLATION_KEY` | generate (`password`) | Installation Key string obtained from https://bitwarden.com/host. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database. |

## First run

1. Configure BASE_URL in .env with your public HTTPS URL (e.g. https://vault.<your-server>) and put an HTTPS reverse proxy (such as Caddy, Traefik, or Nginx) in front of port 8080; browsers require HTTPS to enable the WebCrypto API needed to unlock the vault.
2. Open your public HTTPS URL, click "Create account", and register your account immediately; on a fresh install no accounts exist.
3. Public registration is open by default: once you have registered, disable open signups by adding globalSettings__disableUserRegistration=true to your compose environment.

## Pinned images

- `ghcr.io/bitwarden/lite:2026.10.1` (`sha256:f2d693cc9ebf73f22c969dae3c36b3747b06edbd1fe2fca7291e5b61e309b960`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
