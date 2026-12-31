# Gitea — Historical SBOM Archive

Painless self-hosted all-in-one Git service, package registry, and CI runner host.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/gitea/](https://sbompulse.dev/apps/gitea/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-31T13:39:46+00:00

## VEX Exclusions

Per-container VEX statements for `Gitea` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/gitea/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `4e028af34bf4` | alpine 3.25.1 | 931 | 0 | 0C / 4H | 38.0 | [official--latest__4e028af34bf4.cdx.json.gz](./current/official--latest__4e028af34bf4.cdx.json.gz) |
| official | `1.22` | `dfc61e347c8b` | alpine 3.20.3 | 982 | 4 | 48C / 197H | 100.0 | [official--1.22__dfc61e347c8b.cdx.json.gz](./current/official--1.22__dfc61e347c8b.cdx.json.gz) |
| official | `29.0.0` | `4e028af34bf4` | alpine 3.25.1 | 931 | 0 | 0C / 4H | 38.0 | [official--29.0.0__4e028af34bf4.cdx.json.gz](./current/official--29.0.0__4e028af34bf4.cdx.json.gz) |
| official | `28.5.0` | `8eb9c08f8a29` | alpine 3.24.4 | 939 | 0 | 0C / 22H | 100.0 | [official--28.5.0__8eb9c08f8a29.cdx.json.gz](./current/official--28.5.0__8eb9c08f8a29.cdx.json.gz) |
| official | `28.4.0` | `1565a01ff935` | alpine 3.24.4 | 940 | 0 | 0C / 50H | 100.0 | [official--28.4.0__1565a01ff935.cdx.json.gz](./current/official--28.4.0__1565a01ff935.cdx.json.gz) |
| official | `28.3.0` | `411af83e9be7` | alpine 3.24.3 | 940 | 1 | 1C / 57H | 100.0 | [official--28.3.0__411af83e9be7.cdx.json.gz](./current/official--28.3.0__411af83e9be7.cdx.json.gz) |
| official | `28.2.0` | `d154aee25ff1` | alpine 3.24.2 | 943 | 2 | 9C / 79H | 100.0 | [official--28.2.0__d154aee25ff1.cdx.json.gz](./current/official--28.2.0__d154aee25ff1.cdx.json.gz) |
| official | `28.1.0` | `52b4862a6baa` | alpine 3.24.2 | 943 | 2 | 11C / 90H | 100.0 | [official--28.1.0__52b4862a6baa.cdx.json.gz](./current/official--28.1.0__52b4862a6baa.cdx.json.gz) |
| official | `28.0.0` | `ac83af429cdb` | alpine 3.24.2 | 943 | 2 | 11C / 91H | 100.0 | [official--28.0.0__ac83af429cdb.cdx.json.gz](./current/official--28.0.0__ac83af429cdb.cdx.json.gz) |
| official | `1.27.3` | `d584940b7143` | alpine 3.24.1 | 973 | 2 | 16C / 122H | 100.0 | [official--1.27.3__d584940b7143.cdx.json.gz](./current/official--1.27.3__d584940b7143.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `1.27.2` | `b67389c60424` | alpine 3.24.1 | 973 | 2 | 16C / 122H | 100.0 | [official--1.27.2__b67389c60424.cdx.json.gz](./archive/official--1.27.2__b67389c60424.cdx.json.gz) |
| official | `1.27.1` | `b64126cf5c3f` | alpine 3.24.1 | 973 | 2 | 13C / 107H | 100.0 | [official--1.27.1__b64126cf5c3f.cdx.json.gz](./archive/official--1.27.1__b64126cf5c3f.cdx.json.gz) |
| official | `1.27.0` | `7b58541345f5` | alpine 3.24.1 | 973 | 3 | 14C / 107H | 100.0 | [official--1.27.0__7b58541345f5.cdx.json.gz](./archive/official--1.27.0__7b58541345f5.cdx.json.gz) |
| official | `latest` | `8eb9c08f8a29` | alpine 3.24.4 | 939 | 0 | 0C / 22H | 100.0 | [official--latest__8eb9c08f8a29.cdx.json.gz](./archive/official--latest__8eb9c08f8a29.cdx.json.gz) |
| official | `latest` | `1565a01ff935` | alpine 3.24.4 | 940 | 0 | 0C / 50H | 100.0 | [official--latest__1565a01ff935.cdx.json.gz](./archive/official--latest__1565a01ff935.cdx.json.gz) |
