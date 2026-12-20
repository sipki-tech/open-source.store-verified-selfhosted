# Duplicati

Duplicati is an alternative to proprietary cloud backup services like Backblaze, with an open-source client that encrypts and deduplicates files before upload.

- **Version verified:** `2.4.1.0`
- **Category:** Backup Solutions
- **Replaces:** Acronis Cyber Protect Home Office, Backblaze, Carbonite, CrashPlan, IDrive, Apple Time Machine
- **License:** LGPL-2.1
- **Peak RAM:** 1360 MB
- **Boot time:** 3s (pull: 79s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-10-31T23:12:33Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/duplicati#install
- **Upstream repo:** https://github.com/duplicati/duplicati

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/duplicati#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8200`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DUPLICATI_ALLOWED_HOSTNAMES` | `localhost` | Semicolon-separated hostnames you use to open the UI; set your public domain. |
| `DUPLICATI_PASSWORD` | generate (`password`) | Administrator password for the web interface. |
| `SETTINGS_ENCRYPTION_KEY` | generate (`hex64`) | 64-character hex key that encrypts the internal settings database. |

## First run

1. Open http://<your-server>:8200 and sign in with DUPLICATI_PASSWORD from .env. Accessing by raw IP works without extra configuration; if opening by a domain name, add your domain to DUPLICATI_ALLOWED_HOSTNAMES in .env. Note that DUPLICATI__WEBSERVICE_PASSWORD from .env resets the UI password on every container restart: keep using the .env password, or remove DUPLICATI__WEBSERVICE_PASSWORD from compose.yml after first sign-in to keep a password changed in the UI.
2. Save your SETTINGS_ENCRYPTION_KEY from .env; it is required to decrypt the configuration database if the container is recreated.
3. The ./source folder is an empty bind mount by default: edit compose.yml to mount the directories you want to back up (e.g. /srv/data:/source:ro) or place data in ./source, then run docker compose up -d again. Afterwards, click 'Add backup' in the web interface to configure backup jobs from /source.

## Pinned images

- `duplicati/duplicati:2.4.1.0` (`sha256:5df64d95abd79ddaa41897a6c234c956d6de03df767a1b8eb8c5baecf3162bbf`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
