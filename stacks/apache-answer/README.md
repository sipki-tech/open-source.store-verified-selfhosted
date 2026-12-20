# Apache Answer

Apache Answer is an alternative to proprietary forums like vBulletin: a self-hosted, tag-based Q&A platform with accepted answers and plugin connectors.

- **Version verified:** `2.0.3`
- **Category:** Forums & Discussions
- **Replaces:** Circle, Kajabi Communities, Mighty Networks, Skool, Tribe, vBulletin
- **License:** Apache-2.0
- **Peak RAM:** 1472 MB
- **Boot time:** 3s (pull: 16s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-10-31T21:45:17Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/apache-answer#install
- **Upstream repo:** https://github.com/apache/incubator-answer

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/apache-answer#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@example.com` | Email address of the initial administrator account. |
| `ADMIN_PASSWORD` | generate (`password`) | Password of the initial administrator account. |
| `SITE_URL` | `http://localhost:9080` | Public URL configured at first install; set this to your domain or public IP before first start, or update it later in admin settings. |

## First run

1. Open http://<your-server>:9080 and sign in with the admin email and password configured in .env.
2. After first sign-in, set the public URL under Administration → Settings → General (Site URL).
3. Under Administration → Settings → Login turn off "Allow new registrations" (or leave it on only if you want open signup); for a private site enable "Login required" under Administration → Settings → Security.

## Pinned images

- `apache/answer:2.0.3` (`sha256:0863470d8293294b899f8b39a373df6d6250c3f3e412ea0e483924b41e23428f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
