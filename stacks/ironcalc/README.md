# IronCalc

IronCalc is an open-source spreadsheet that is an alternative to Excel, with an in-browser calculation grid that runs locally.

- **Version verified:** `0.9.1`
- **Category:** Office Suites
- **Replaces:** Microsoft Excel, Google Sheets
- **License:** MIT OR Apache-2.0
- **Peak RAM:** 294 MB
- **Boot time:** 0s (pull: 9s)
- **Containers:** 2
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-03T05:30:27Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/ironcalc#install
- **Upstream repo:** https://github.com/ironcalc/ironcalc

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `2080`.

## First run

1. IronCalc has no built-in authentication and listens locally on 127.0.0.1:2080. Access it from outside <your-server> through an SSH tunnel (ssh -L 2080:127.0.0.1:2080 user@<your-server>) or place it behind an authenticating reverse proxy with TLS.
2. Open http://localhost:2080 in your browser; spreadsheets are computed client-side using WebAssembly.
3. Shared models are saved to /app/ironcalc.sqlite, are publicly enumerable via /api/list, and are ephemeral across container recreation unless a persistent volume is configured.

## Pinned images

- `ghcr.io/ironcalc/ironcalc-server:0.9.1` (`sha256:3e30978764d130ba4939218cb9e23b880eb8aac03095a390aea69b629cabdb86`)
- `ghcr.io/ironcalc/ironcalc-caddy:0.9.1` (`sha256:90e6ebda9dd0a46d1910d0c459fb62e961067f5f9575b687268c0f85e51a34c4`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
