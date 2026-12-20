# Zitadel

Open-source identity platform and an alternative to Auth0, with native B2B multi-tenancy, Passkeys, event-sourced audit trails, and typed gRPC and REST APIs.

- **Version verified:** `4.20.0`
- **Category:** Authentication & Identity
- **Replaces:** Auth0, Clerk, Firebase Auth, FusionAuth, Kinde, Okta, Stytch, WorkOS
- **License:** AGPL-3.0
- **Peak RAM:** 1666 MB
- **Boot time:** 601s (pull: 76s)
- **Containers:** 4
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T17:45:47Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/zitadel#install
- **Upstream repo:** https://github.com/zitadel/zitadel

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/zitadel#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LOGIN_SESSION_COOKIE_SECRET` | generate (`base64-32`) | Secret key used to sign the Login UI session cookie. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |
| `ZITADEL_DOMAIN` | `127.0.0.1` | Domain or IP address where Zitadel is accessed; set to your public domain for production. |
| `ZITADEL_EXTERNALPORT` | `8080` | External port where Zitadel is accessed (e.g. 443 behind an HTTPS reverse proxy). |
| `ZITADEL_EXTERNALSECURE` | `false` | Whether Zitadel is accessed over HTTPS (set to true behind an HTTPS reverse proxy). |
| `ZITADEL_FIRSTINSTANCE_ORG_HUMAN_PASSWORD` | generate (`password`) | Initial password for the default Zitadel administrator user. |
| `ZITADEL_MASTERKEY` | generate (`hex32`) | 32-character master key used for database encryption. |
| `ZITADEL_PUBLIC_SCHEME` | `http` | Public URL scheme used to access Zitadel (http or https). |

## First run

1. Before first start, set ZITADEL_DOMAIN (and ZITADEL_EXTERNALPORT=443, ZITADEL_EXTERNALSECURE=true, ZITADEL_PUBLIC_SCHEME=https when behind an HTTPS proxy) in .env to match your public hostname, as Zitadel rejects requests whose Host header does not match ZITADEL_DOMAIN.
2. Open http://<ZITADEL_DOMAIN>:8080/ui/console in your browser, sign in as zitadel-admin@zitadel.<ZITADEL_DOMAIN> with the generated ZITADEL_FIRSTINSTANCE_ORG_HUMAN_PASSWORD from .env, and change the password.
3. User self-registration is disabled by default and can be managed in Console under Default Settings → Login Behavior and Security.

## Pinned images

- `ghcr.io/zitadel/zitadel:v4.20.0` (`sha256:9ea0e9ecfdc43115da871242e40a0320f2ece864c7cd8b5d41a863a7f4902499`)
- `ghcr.io/zitadel/zitadel-login:v4.20.0` (`sha256:f1abfdf3c5d16eda03cad3b584226207ecc640ca5c679d7c45abbbce7d1d63f0`)
- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `traefik:v3.7.7` (`sha256:1cb3845d7a05e1473c9086351426597e911db49db382b6e4769f9b0744962ac8`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
