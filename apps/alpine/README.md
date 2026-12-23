# Alpine Linux — Historical SBOM Archive

Minimal security-oriented Linux base image built on musl libc and BusyBox.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/alpine/](https://sbompulse.dev/apps/alpine/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-23T20:09:36+00:00

## VEX Exclusions

Per-container VEX statements for `Alpine Linux` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/alpine/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `4982316723c1` | alpine 3.25.1 | 95 | 0 | 0C / 3H | 22.3 | [official--latest__4982316723c1.cdx.json.gz](./current/official--latest__4982316723c1.cdx.json.gz) |
| official | `3.25.1` | `4982316723c1` | alpine 3.25.1 | 95 | 0 | 0C / 3H | 22.3 | [official--3.25.1__4982316723c1.cdx.json.gz](./current/official--3.25.1__4982316723c1.cdx.json.gz) |
| official | `3.25.0` | `9a02d613f3a6` | alpine 3.25.0 | 95 | 0 | 0C / 3H | 22.3 | [official--3.25.0__9a02d613f3a6.cdx.json.gz](./current/official--3.25.0__9a02d613f3a6.cdx.json.gz) |
| official | `3.24.4` | `0f49f331d921` | alpine 3.24.4 | 95 | 0 | 1C / 14H | 100.0 | [official--3.24.4__0f49f331d921.cdx.json.gz](./current/official--3.24.4__0f49f331d921.cdx.json.gz) |
| official | `3.24.3` | `c26612752c78` | alpine 3.24.3 | 95 | 0 | 1C / 14H | 100.0 | [official--3.24.3__c26612752c78.cdx.json.gz](./current/official--3.24.3__c26612752c78.cdx.json.gz) |
| official | `3.24.2` | `d56c381f961d` | alpine 3.24.2 | 95 | 0 | 1C / 20H | 100.0 | [official--3.24.2__d56c381f961d.cdx.json.gz](./current/official--3.24.2__d56c381f961d.cdx.json.gz) |
| official | `3.24.1` | `79ff19e9084a` | alpine 3.24.1 | 95 | 0 | 3C / 27H | 100.0 | [official--3.24.1__79ff19e9084a.cdx.json.gz](./current/official--3.24.1__79ff19e9084a.cdx.json.gz) |
| official | `3.24.0` | `33154315cf44` | alpine 3.24.0 | 95 | 0 | 4C / 35H | 100.0 | [official--3.24.0__33154315cf44.cdx.json.gz](./current/official--3.24.0__33154315cf44.cdx.json.gz) |
| official | `3.23.8` | `644c1ad8fc45` | alpine 3.23.8 | 95 | 0 | 1C / 14H | 100.0 | [official--3.23.8__644c1ad8fc45.cdx.json.gz](./current/official--3.23.8__644c1ad8fc45.cdx.json.gz) |
| official | `3.23.7` | `3d67941fed5a` | alpine 3.23.7 | 95 | 0 | 1C / 14H | 100.0 | [official--3.23.7__3d67941fed5a.cdx.json.gz](./current/official--3.23.7__3d67941fed5a.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `3.23.6` | `1f3591b8a02e` | alpine 3.23.6 | 95 | 0 | 1C / 20H | 100.0 | [official--3.23.6__1f3591b8a02e.cdx.json.gz](./archive/official--3.23.6__1f3591b8a02e.cdx.json.gz) |
