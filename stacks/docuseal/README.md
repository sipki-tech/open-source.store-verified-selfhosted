# DocuSeal

Docuseal is a self-hosted alternative to DocuSign that lets you create fillable PDF forms and collect digital signatures.

- **Version verified:** `3.3.4`
- **Category:** eSignature
- **Replaces:** Adobe Acrobat Sign, DocuSign, Eversign, Dropbox Sign, OneSpan Sign, PandaDoc, Secured Signing, SignEasy
- **License:** AGPL-3.0
- **Peak RAM:** 1508 MB
- **Boot time:** 9s (pull: 488s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T18:45:25Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/docuseal#install
- **Upstream repo:** https://github.com/docusealco/docuseal

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/docuseal#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_URL` | `http://localhost:3000` | Public URL where DocuSeal is reached (e.g. https://sign.example.com); set this to your server's public URL. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `SECRET_KEY_BASE` | generate (`hex64`) | 64-character secret key that encrypts sessions and database credentials. |

## First run

1. Open http://<your-server>:3000 in your browser; the first visitor claims the administrator account by completing the initial onboarding form.
2. Set APP_URL in your environment to your public URL (with HTTPS behind a reverse proxy) so invitation emails and document signing links resolve properly.
3. Configure SMTP under Settings → Email before sending documents to signers.

## Pinned images

- `docuseal/docuseal:3.3.4` (`sha256:2786607f1f6eb54f982a926bd78c81ee23b6545e59d1ff548bd672094760621c`)
- `postgres:18` (`sha256:3a4264520e121176619f54ff867d12774bc81e95e7b84db58d63bccdb6144b81`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
