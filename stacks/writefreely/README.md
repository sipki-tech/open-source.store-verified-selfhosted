# WriteFreely

WriteFreely is an open-source alternative to Medium, offering federated Markdown blogging and ActivityPub distribution from a lightweight Go binary.

- **Version verified:** `0.17.1`
- **Category:** Blogging Platforms
- **Replaces:** Blogger, Medium, Substack, Typepad
- **License:** AGPL-3.0
- **Peak RAM:** 1383 MB
- **Boot time:** 9s (pull: 15s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T02:38:53Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/writefreely#install
- **Upstream repo:** https://github.com/writefreely/writefreely

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/writefreely#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial password for the bootstrapped admin user. |
| `APP_URL` | `http://localhost:8080` | Public URL of the WriteFreely instance. |
| `DB_PASSWORD` | generate (`password`) | Password for the writefreely database user. |
| `DB_ROOT_PASSWORD` | generate (`password`) | Root password for the MariaDB database. |

## First run

1. Open http://<your-server>:8080/login and sign in with username wfadmin and ADMIN_PASSWORD from .env.
2. Customize your username and password under /me/settings.
3. Update APP_URL in .env to match your public domain, then run docker compose up -d so federation and links resolve properly.

## Pinned images

- `mariadb:10.11` (`sha256:d769e37960821dfdcf096954f6e7ac89f747e116c1bba98e48edd265dfc7deae`)
- `ghcr.io/writefreely/writefreely:v0.17.1` (`sha256:df88d3b8da76eef21a1bb2f0274c36901b1c4877f5fabd641d2156a31f5feab8`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
