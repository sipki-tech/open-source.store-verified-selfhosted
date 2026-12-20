# OpenSign

OpenSign is a self-hosted alternative to DocuSign that lets teams collect digital signatures and manage PDF workflows.

- **Version verified:** `3.1.0`
- **Category:** eSignature
- **Replaces:** Adobe Acrobat Sign, DocuSign, Eversign, Dropbox Sign, OneSpan Sign, PandaDoc, Secured Signing, SignEasy
- **License:** AGPL-3.0
- **Peak RAM:** 1712 MB
- **Boot time:** 13s (pull: 625s)
- **Containers:** 4
- **Checks passed:** 22/22 (security findings: 0)
- **Verified on:** `2026-11-02T22:02:59Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/opensign#install
- **Upstream repo:** https://github.com/OpenSignLabs/OpenSign

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/opensign#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_URL` | `http://localhost:3000` | Public base URL where OpenSign will be accessed. |
| `MASTER_KEY` | generate (`hex32`) | Secret master key for Parse Server backend. |
| `MONGO_PASSWORD` | generate (`password`) | Password for internal MongoDB root user. |

## First run

1. Open http://<your-server>:3000 in your browser. On a fresh installation, the setup wizard will prompt you to create the initial administrator account; complete this immediately to secure the instance.
2. Set the APP_URL environment variable to your public domain name and configure SMTP mail settings under Settings → Preferences to enable email notifications for signers.
3. Manage document templates and invite organization members from the admin dashboard.

## Pinned images

- `opensign/opensign:main@sha256:093910c698c135e272a794ec1df81324c584b0c1011bb95da0c04ff22adb45ac` (`sha256:093910c698c135e272a794ec1df81324c584b0c1011bb95da0c04ff22adb45ac`)
- `mongo:7.0` (`sha256:8bb4442761a63a8dda452744082cdac9644b429807eb977b42324a63cef59ca4`)
- `caddy:2.9-alpine` (`sha256:b4e3952384eb9524a887633ce65c752dd7c71314d2c2acf98cd5c715aaa534f0`)
- `opensign/opensignserver:main@sha256:49819bc883aa5b0053106f2d60d49334231c723cc37c01a304a9322e46bfc06f` (`sha256:49819bc883aa5b0053106f2d60d49334231c723cc37c01a304a9322e46bfc06f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
