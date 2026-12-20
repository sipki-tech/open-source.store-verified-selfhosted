# Scalar

Open-source offline-first API platform and Postman alternative that turns OpenAPI specs into interactive documentation and local request runners.

- **Version verified:** `0.6.21`
- **Category:** Docs & Wikis
- **Replaces:** Mintlify, Postman, Testfully
- **License:** MIT
- **Peak RAM:** 1262 MB
- **Boot time:** 0s (pull: 46s)
- **Containers:** 1
- **Checks passed:** 13/13 (security findings: 0)
- **Verified on:** `2026-11-01T09:18:30Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/scalar#install
- **Upstream repo:** https://github.com/scalar/scalar

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. Open http://<your-server>:8080 in your browser. On a fresh install without documents, Scalar displays a Configuration Missing screen.
2. Place your OpenAPI or Swagger document (.json or .yaml) into the ./docs directory next to compose.yml to automatically load and render the API reference.
3. Optionally configure themes and custom UI settings by defining the API_REFERENCE_CONFIG environment variable in compose.yml.

## Pinned images

- `scalarapi/api-reference:0.6.21` (`sha256:5d765bb116a415b7119872e4addc5c1ebfc815a64f33fea3a1ebd8bd10044618`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
