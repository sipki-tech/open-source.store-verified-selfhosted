# Apache SkyWalking

Apache SkyWalking is an alternative to Dynatrace APM for distributed tracing and service topology, self-hosted with eBPF profiling and no per-host SaaS bills.

- **Version verified:** `11.0.0`
- **Category:** Application Performance Monitoring
- **Replaces:** AppDynamics, AppOptics, Dynatrace APM, Dynatrace Tracing
- **License:** Apache-2.0
- **Peak RAM:** 2174 MB
- **Boot time:** 59s (pull: 29s)
- **Containers:** 3
- **Checks passed:** 14/14 (security findings: 0)
- **Verified on:** `2026-11-01T09:44:51Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/skywalking#install
- **Upstream repo:** https://github.com/apache/skywalking

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. All ports are bound to 127.0.0.1 because Horizon UI ships a default admin/admin credential hash with write APIs and OAP has no built-in authentication; access Horizon UI at http://127.0.0.1:8080 via an SSH tunnel (ssh -L 8080:127.0.0.1:8080 user@<your-server>) or an authenticating reverse proxy, and sign in with admin / admin.
2. Change the admin password hash in compose.yml under HORIZON_AUTH_LOCAL_USERS or configure LDAP/SSO before production use.
3. On a fresh install the UI is empty until telemetry is ingested; configure SkyWalking agents or OpenTelemetry collectors to export traces and metrics to 127.0.0.1:11800 (gRPC) or http://127.0.0.1:12800 (HTTP/GraphQL), reaching them via an SSH tunnel or secured proxy if remote.

## Pinned images

- `apache/skywalking-banyandb:0.11.1` (`sha256:2fbc5ce29137f24b8772ba9172d48672ef5d161f773c2e97be5fefa37f30452c`)
- `apache/skywalking-oap-server:11.0.0` (`sha256:835a0d8de39af9dda760a5df9a992d982376cf6e8934eb8dd69baf72a1612091`)
- `ghcr.io/apache/skywalking-horizon-ui:1.0.1` (`sha256:bc0fae785f4f1c41ab8ceca47126fa4fddf9f7361a05dd6f258e38cbc7ee0736`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
