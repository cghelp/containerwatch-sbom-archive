# CoreDNS — Historical SBOM Archive

Flexible, extensible DNS server powering Kubernetes and homelab DNS.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/coredns/](https://sbompulse.dev/apps/coredns/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-23T20:09:36+00:00

## VEX Exclusions

Per-container VEX statements for `CoreDNS` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/coredns/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `3429e3bbffb1` | debian 12.15 | 1152 | 0 | 0C / 6H | 44.0 | [official--latest__3429e3bbffb1.cdx.json.gz](./current/official--latest__3429e3bbffb1.cdx.json.gz) |
| official | `1.15.0` | `3429e3bbffb1` | debian 12.15 | 1152 | 0 | 0C / 6H | 44.0 | [official--1.15.0__3429e3bbffb1.cdx.json.gz](./current/official--1.15.0__3429e3bbffb1.cdx.json.gz) |
| official | `1.14.7` | `2329f5f0e7e7` | debian 12.15 | 1145 | 0 | 3C / 23H | 100.0 | [official--1.14.7__2329f5f0e7e7.cdx.json.gz](./current/official--1.14.7__2329f5f0e7e7.cdx.json.gz) |
| official | `1.14.6` | `1ba6f4726560` | debian 12.14 | 1139 | 0 | 3C / 32H | 100.0 | [official--1.14.6__1ba6f4726560.cdx.json.gz](./current/official--1.14.6__1ba6f4726560.cdx.json.gz) |
| official | `1.14.4` | `b9300dc9fa4b` | debian 12.14 | 1139 | 0 | 3C / 35H | 100.0 | [official--1.14.4__b9300dc9fa4b.cdx.json.gz](./current/official--1.14.4__b9300dc9fa4b.cdx.json.gz) |
| official | `1.14.3` | `884b72dd6d2f` | debian 12.13 | 1138 | 0 | 10C / 43H | 100.0 | [official--1.14.3__884b72dd6d2f.cdx.json.gz](./current/official--1.14.3__884b72dd6d2f.cdx.json.gz) |
| official | `1.14.2` | `fd5079792b93` | debian 12.13 | 1131 | 0 | 11C / 49H | 100.0 | [official--1.14.2__fd5079792b93.cdx.json.gz](./current/official--1.14.2__fd5079792b93.cdx.json.gz) |
| official | `1.14.1` | `abca53f52b9e` | debian 12.13 | 1130 | 0 | 12C / 50H | 100.0 | [official--1.14.1__abca53f52b9e.cdx.json.gz](./current/official--1.14.1__abca53f52b9e.cdx.json.gz) |
| official | `1.14.0` | `1e330af1de9c` | debian 12.12 | 1131 | 0 | 12C / 51H | 100.0 | [official--1.14.0__1e330af1de9c.cdx.json.gz](./current/official--1.14.0__1e330af1de9c.cdx.json.gz) |
| official | `1.13.2` | `4460b84141eb` | debian 12.12 | 1131 | 0 | 12C / 52H | 100.0 | [official--1.13.2__4460b84141eb.cdx.json.gz](./current/official--1.13.2__4460b84141eb.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `1.13.1` | `246e7333fde1` | debian 12.12 | 1127 | 0 | 12C / 53H | 100.0 | [official--1.13.1__246e7333fde1.cdx.json.gz](./archive/official--1.13.1__246e7333fde1.cdx.json.gz) |
