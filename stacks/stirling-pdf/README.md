# Stirling PDF

Stirling-PDF is a self-hosted PDF toolset, an alternative to Adobe Acrobat and iLovePDF, for local page assembly, OCR text extraction, and private conversion.

- **Version verified:** `3.2.2`
- **Category:** PDF Editors & Tools
- **Replaces:** Adobe Acrobat, Foxit PDF Editor, iLovePDF, Nitro PDF Pro, Wondershare PDFelement, PDFfiller, Smallpdf, Soda PDF
- **License:** LGPL-3.0
- **Peak RAM:** 1977 MB
- **Boot time:** 16s (pull: 186s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T11:31:57Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/stirling-pdf#install
- **Upstream repo:** https://github.com/Stirling-Tools/Stirling-PDF

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/stirling-pdf#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `SYSTEM_FRONTENDURL` | `http://localhost:8080` | Public URL where people access Stirling-PDF; set it to your domain or server URL. |

## First run

1. Set SYSTEM_FRONTENDURL in .env to your public URL (e.g. http://<your-server>:8080 or https://pdf.example.com).
2. Open http://<your-server>:8080 and sign in with default credentials admin / stirling.
3. Change the admin password immediately when prompted on first login, then manage additional accounts under Settings → Users.

## Pinned images

- `docker.stirlingpdf.com/stirlingtools/stirling-pdf:3.2.2` (`sha256:c6872dd056b0046a14c5de1e9970283e7f1e1ff685bb08090c6b37a231127d31`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
