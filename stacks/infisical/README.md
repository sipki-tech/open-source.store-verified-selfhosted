# Infisical

Infisical's MIT-licensed core is a self-hosted alternative to Doppler for encrypted secret sync. The ee/ directory is under the Infisical Enterprise License.

- **Version verified:** `0.167.4`
- **Category:** Secrets Management
- **Replaces:** Akeyless, AWS Secrets Manager, Azure Key Vault, CyberArk Conjur, Doppler, Google Secret Manager, Keeper Secrets Manager, HashiCorp Vault Enterprise
- **License:** MIT
- **Peak RAM:** 2202 MB
- **Boot time:** 18s (pull: 130s)
- **Containers:** 3
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T01:55:18Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/infisical#install
- **Upstream repo:** https://github.com/Infisical/infisical

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/infisical#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used only by verification smoke test to bootstrap the initial admin account. |
| `AUTH_SECRET` | generate (`base64-32`) | Secret key used to sign JWT authentication tokens. |
| `ENCRYPTION_KEY` | generate (`hex32`) | Secret key used for platform encryption and decryption operations. |
| `POSTGRES_DB` | `infisical` | Database name of the bundled PostgreSQL database. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `POSTGRES_USER` | `infisical` | Username of the bundled PostgreSQL database. |
| `SITE_URL` | `http://localhost:8080` | Public URL where Infisical is accessible; set this to your domain or server URL. |

## First run

1. Set SITE_URL in .env to your public URL (e.g. http://<your-server>:8080 or https://infisical.example.com) before starting.
2. Open http://<your-server>:8080 immediately after start to create the administrator account; the initial setup is unauthenticated and the first visitor becomes the instance admin.
3. Download the Emergency Kit PDF when prompted and keep it safe, then create your first organization and project. Back up the generated .env, especially ENCRYPTION_KEY; losing it makes all stored secrets unreadable.
4. After creating the admin, open Server Admin Console → General, set Allow user signups to Disabled and save.

## Pinned images

- `postgres:14-alpine` (`sha256:862ffc2556a2db763f0439c8323490000cd01975d2798a845e4a8dd3a905862f`)
- `infisical/infisical:v0.167.4` (`sha256:80a3bb51bee4092b7332d000506d5740ba57b1c4d48550e50746fe9c5209715d`)
- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
