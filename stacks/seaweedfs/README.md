# SeaweedFS

SeaweedFS is an open-source alternative to AWS S3; according to the project, it stores billions of files with O(1) blob reads and offers WebDAV.

- **Version verified:** `4.51`
- **Category:** Object Storage
- **Replaces:** AWS S3, Azure Blob Storage, Backblaze B2, Cloudflare R2, DigitalOcean Spaces, Google Cloud Storage, Linode Object Storage, Wasabi Hot Cloud Storage
- **License:** Apache-2.0
- **Peak RAM:** 1532 MB
- **Boot time:** 17s (pull: 14s)
- **Containers:** 4
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T09:32:25Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/seaweedfs#install
- **Upstream repo:** https://github.com/seaweedfs/seaweedfs

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/seaweedfs#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8333`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `AWS_ACCESS_KEY_ID` | generate (`hex32`) | Access key ID for S3 API authentication. |
| `AWS_SECRET_ACCESS_KEY` | generate (`password`) | Secret access key for S3 API authentication. |

## First run

1. SeaweedFS starts with the S3 API gateway listening on http://<your-server>:8333 (health check at /status).
2. Configure your S3 clients, applications, or AWS CLI with endpoint http://<your-server>:8333, region 'us-east-1', and the generated AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY from .env.
3. The internal filer and volume servers are kept private on the Docker network; for production, terminate TLS with a reverse proxy in front of port 8333.

## Pinned images

- `chrislusf/seaweedfs:4.51` (`sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8`)
- `chrislusf/seaweedfs:4.51` (`sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8`)
- `chrislusf/seaweedfs:4.51` (`sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8`)
- `chrislusf/seaweedfs:4.51` (`sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
