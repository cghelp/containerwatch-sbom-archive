# Go (Golang) — Historical SBOM Archive

Official Go toolchain and Alpine builder base images.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/golang/](https://sbompulse.dev/apps/golang/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-23T20:09:36+00:00

## VEX Exclusions

Per-container VEX statements for `Go (Golang)` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/golang/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| alpine | `latest` | `187ee4553ae5` | debian 13.8 | 13901 | 1 | 13C / 79H | 100.0 | [alpine--latest__187ee4553ae5.cdx.json.gz](./current/alpine--latest__187ee4553ae5.cdx.json.gz) |
| alpine | `alpine` | `bb0124fdd772` | alpine 3.25.1 | 250 | 0 | 0C / 3H | 22.3 | [alpine--alpine__bb0124fdd772.cdx.json.gz](./current/alpine--alpine__bb0124fdd772.cdx.json.gz) |
| alpine | `1.27.5-alpine` | `bb0124fdd772` | alpine 3.25.1 | 250 | 0 | 0C / 3H | 22.3 | [alpine--1.27.5-alpine__bb0124fdd772.cdx.json.gz](./current/alpine--1.27.5-alpine__bb0124fdd772.cdx.json.gz) |
| alpine | `1.27.4-alpine` | `ea30e25680a5` | alpine 3.24.4 | 250 | 0 | 1C / 18H | 100.0 | [alpine--1.27.4-alpine__ea30e25680a5.cdx.json.gz](./current/alpine--1.27.4-alpine__ea30e25680a5.cdx.json.gz) |
| alpine | `1.27.3-alpine` | `0fd028db9bdd` | alpine 3.24.4 | 250 | 0 | 1C / 26H | 100.0 | [alpine--1.27.3-alpine__0fd028db9bdd.cdx.json.gz](./current/alpine--1.27.3-alpine__0fd028db9bdd.cdx.json.gz) |
| alpine | `1.27.2-alpine` | `3b15ba438c60` | alpine 3.24.2 | 253 | 0 | 1C / 32H | 100.0 | [alpine--1.27.2-alpine__3b15ba438c60.cdx.json.gz](./current/alpine--1.27.2-alpine__3b15ba438c60.cdx.json.gz) |
| alpine | `1.27.1-alpine` | `cd9a32216aee` | alpine 3.24.2 | 253 | 0 | 3C / 43H | 100.0 | [alpine--1.27.1-alpine__cd9a32216aee.cdx.json.gz](./current/alpine--1.27.1-alpine__cd9a32216aee.cdx.json.gz) |
| alpine | `1.27.0-alpine` | `c0ef102fd47c` | alpine 3.24.1 | 251 | 0 | 5C / 50H | 100.0 | [alpine--1.27.0-alpine__c0ef102fd47c.cdx.json.gz](./current/alpine--1.27.0-alpine__c0ef102fd47c.cdx.json.gz) |
| alpine | `1.26.12-alpine` | `22fd5e8c283a` | alpine 3.25.1 | 250 | 0 | 0C / 3H | 22.3 | [alpine--1.26.12-alpine__22fd5e8c283a.cdx.json.gz](./current/alpine--1.26.12-alpine__22fd5e8c283a.cdx.json.gz) |
| alpine | `1.26.11-alpine` | `f496f8c537ed` | alpine 3.24.4 | 250 | 0 | 1C / 17H | 100.0 | [alpine--1.26.11-alpine__f496f8c537ed.cdx.json.gz](./current/alpine--1.26.11-alpine__f496f8c537ed.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| alpine | `1.26.10-alpine` | `2173d702003b` | alpine 3.24.4 | 250 | 0 | 1C / 25H | 100.0 | [alpine--1.26.10-alpine__2173d702003b.cdx.json.gz](./archive/alpine--1.26.10-alpine__2173d702003b.cdx.json.gz) |
| alpine | `latest` | `6fe2543c0b54` | debian 13.8 | 13877 | 1 | 13C / 89H | 100.0 | [alpine--latest__6fe2543c0b54.cdx.json.gz](./archive/alpine--latest__6fe2543c0b54.cdx.json.gz) |
