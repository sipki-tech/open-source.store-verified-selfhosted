# piGallery2

piGallery2 is a self-hosted gallery with a directory-first, read-only web viewer for your local photo archive, an alternative to Google Photos.

- **Version verified:** `3.5.2`
- **Category:** Photo Backup
- **Replaces:** Amazon Photos Backup, Dropbox Photos, Google Photos App, iCloud Photos, OneDrive Photos, Amazon Prime Photos
- **License:** MIT
- **Peak RAM:** 1456 MB
- **Boot time:** 4s (pull: 281s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-03T12:23:07Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/pigallery2#install
- **Upstream repo:** https://github.com/bpatrik/pigallery2

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `80`.

## First run

1. Open http://<your-server>:80 and sign in with the default administrator credentials: username admin and password admin.
2. Change the default admin password immediately under Settings → Users → admin or via your user profile.
3. Mount your photo collection into the images volume and trigger gallery indexing under Settings → Indexing.

## Pinned images

- `bpatrik/pigallery2:3.5.2` (`sha256:d7a61b6daa410537064d4f661122545bc4d9b16cd91a3862d654c3555cb63992`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
