# Lemmy

Lemmy is a self-hosted, federated alternative to Reddit Communities that connects independent discussion instances using ActivityPub and a Rust backend.

- **Version verified:** `0.19.21`
- **Category:** Forums & Communities
- **Replaces:** Discourse Cloud, Reddit Communities
- **License:** AGPL-3.0
- **Peak RAM:** 1330 MB
- **Boot time:** 18s (pull: 66s)
- **Containers:** 5
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T21:08:27Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/lemmy#install
- **Upstream repo:** https://github.com/LemmyNet/lemmy

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/lemmy#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `1236`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LEMMY_ADMIN_PASSWORD` | generate (`password`) | Initial password for the default admin account. |
| `LEMMY_EXTERNAL_URL` | `http://localhost:1236` | Public URL where Lemmy is accessed (e.g. http://<your-server>:1236 or https://lemmy.example.com); used for client connections, redirects, and federation. |
| `PICTRS_API_KEY` | generate (`password`) | API key for pict-rs media storage service. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |

## First run

1. Set LEMMY_EXTERNAL_URL in .env to your public URL (e.g. http://<your-server>:1236 or https://lemmy.example.com) before starting.
2. Open that URL and sign in as admin using the generated LEMMY_ADMIN_PASSWORD.
3. Change your admin password and add an admin email under Settings, then configure registration mode and federation preferences under Admin Settings.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `nginx:1-alpine` (`sha256:785835ea65db4bba6f021acc0f3be91b0fef76a53fe41f8588c6698d2aed0606`)
- `dessalines/lemmy:0.19.21` (`sha256:839d72704b10d574a21dacab046d9369e241366e4092b950d801e821f779de29`)
- `dessalines/lemmy-ui:0.19.21` (`sha256:d78d073a888c780f83e10850867841eca03261c8c459b65465fa337b4071768d`)
- `asonix/pictrs:0.5.24` (`sha256:7c1cada5566fe729c2bd3c2e2c246d3ac031d95268edeed6670a70861d905e83`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
