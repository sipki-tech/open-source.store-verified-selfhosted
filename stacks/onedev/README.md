# OneDev

OneDev is a self-hosted Git platform and CI/CD engine, an alternative to Azure DevOps, with visual pipelines, issue boards, and low-overhead MIT architecture.

- **Version verified:** `17.0.2`
- **Category:** Git Platforms
- **Replaces:** AWS CodeCommit, Azure DevOps
- **License:** MIT
- **Peak RAM:** 3709 MB
- **Boot time:** 10s (pull: 358s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T05:18:32Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/onedev#install
- **Upstream repo:** https://github.com/theonedev/onedev

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/onedev#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `6610`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial administrator password for OneDev. |
| `SERVER_URL` | `http://localhost:6610` | Public URL where OneDev is reached (e.g. https://onedev.example.com); set this to your server's public URL. |

## First run

1. Set SERVER_URL in .env to your public URL (e.g. http://<your-server>:6610 or https://onedev.example.com) before starting.
2. Open http://<your-server>:6610 and sign in as admin with the generated ADMIN_PASSWORD from .env; update your profile or credentials under My Profile.
3. Right after start, sign in as admin and go to Administration → Security Setting, untick "Enable Account Self Sign-Up" (anonymous access is already off); create users manually or re-enable signup only with an allowed email domain

## Pinned images

- `1dev/server:17.0.2` (`sha256:a198460c10b6ef76780a169bc94df9751ebf0a4fdc4cf2d0d093ff76543168d4`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
