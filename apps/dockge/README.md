# Dockge — Historical SBOM Archive

Reactive, easy-to-use self-hosted Docker Compose stack manager UI.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/dockge/](https://sbompulse.dev/apps/dockge/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-25T12:30:41+00:00

## VEX Exclusions

Per-container VEX statements for `Dockge` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/dockge/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `edee39b74f23` | debian 12.10 | 5677 | 3 | 33C / 265H | 100.0 | [official--latest__edee39b74f23.cdx.json.gz](./current/official--latest__edee39b74f23.cdx.json.gz) |
| official | `1` | `edee39b74f23` | debian 12.10 | 5677 | 3 | 33C / 265H | 100.0 | [official--1__edee39b74f23.cdx.json.gz](./current/official--1__edee39b74f23.cdx.json.gz) |
| official | `1.5.0` | `edee39b74f23` | debian 12.10 | 5677 | 3 | 33C / 265H | 100.0 | [official--1.5.0__edee39b74f23.cdx.json.gz](./current/official--1.5.0__edee39b74f23.cdx.json.gz) |
| official | `1.4.2` | `1453cbfb782c` | debian 12.1 | 5268 | 3 | 38C / 265H | 100.0 | [official--1.4.2__1453cbfb782c.cdx.json.gz](./current/official--1.4.2__1453cbfb782c.cdx.json.gz) |
| official | `1.4.1` | `7acee1fca71c` | debian 12.1 | 5268 | 3 | 38C / 265H | 100.0 | [official--1.4.1__7acee1fca71c.cdx.json.gz](./current/official--1.4.1__7acee1fca71c.cdx.json.gz) |
| official | `1.4.0` | `b206000fa050` | debian 12.1 | 5268 | 3 | 38C / 265H | 100.0 | [official--1.4.0__b206000fa050.cdx.json.gz](./current/official--1.4.0__b206000fa050.cdx.json.gz) |
| official | `1.3.5` | `b13a8f07e8da` | debian 12.1 | 5268 | 3 | 38C / 265H | 100.0 | [official--1.3.5__b13a8f07e8da.cdx.json.gz](./current/official--1.3.5__b13a8f07e8da.cdx.json.gz) |
| official | `1.3.4` | `b6ac5abb8d24` | debian 12.1 | 5266 | 3 | 36C / 261H | 100.0 | [official--1.3.4__b6ac5abb8d24.cdx.json.gz](./current/official--1.3.4__b6ac5abb8d24.cdx.json.gz) |
| official | `1.3.3` | `62a544d4ea3a` | debian 12.1 | 5268 | 3 | 38C / 265H | 100.0 | [official--1.3.3__62a544d4ea3a.cdx.json.gz](./current/official--1.3.3__62a544d4ea3a.cdx.json.gz) |
| official | `1.3.2` | `c6f193ad8ff0` | debian 12.1 | 5126 | 3 | 38C / 263H | 100.0 | [official--1.3.2__c6f193ad8ff0.cdx.json.gz](./current/official--1.3.2__c6f193ad8ff0.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `1.3.1` | `5663cee3aae5` | debian 12.1 | 5126 | 3 | 38C / 263H | 100.0 | [official--1.3.1__5663cee3aae5.cdx.json.gz](./archive/official--1.3.1__5663cee3aae5.cdx.json.gz) |
