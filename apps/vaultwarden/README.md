# Vaultwarden — Historical SBOM Archive

Lightweight unofficial Bitwarden compatible server written in Rust.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/vaultwarden/](https://sbompulse.dev/apps/vaultwarden/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-01T13:54:10+00:00

## VEX Exclusions

Per-container VEX statements for `Vaultwarden` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/vaultwarden/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `95bb647cb333` | debian 13.8 | 2820 | 0 | 2C / 36H | 100.0 | [official--latest__95bb647cb333.cdx.json.gz](./current/official--latest__95bb647cb333.cdx.json.gz) |
| official | `alpine` | `86fecf56c126` | alpine 3.24.4 | 846 | 0 | 1C / 22H | 100.0 | [official--alpine__86fecf56c126.cdx.json.gz](./current/official--alpine__86fecf56c126.cdx.json.gz) |
| official | `1.38.0` | `95bb647cb333` | debian 13.8 | 2820 | 0 | 2C / 36H | 100.0 | [official--1.38.0__95bb647cb333.cdx.json.gz](./current/official--1.38.0__95bb647cb333.cdx.json.gz) |
| official | `1.38.0-alpine` | `86fecf56c126` | alpine 3.24.4 | 846 | 0 | 1C / 22H | 100.0 | [official--1.38.0-alpine__86fecf56c126.cdx.json.gz](./current/official--1.38.0-alpine__86fecf56c126.cdx.json.gz) |
| official | `1.37.5` | `f8863ab25193` | debian 13.7 | 2820 | 0 | 2C / 88H | 100.0 | [official--1.37.5__f8863ab25193.cdx.json.gz](./current/official--1.37.5__f8863ab25193.cdx.json.gz) |
| official | `1.37.5-alpine` | `bda2ee084bed` | alpine 3.24.3 | 846 | 0 | 1C / 31H | 100.0 | [official--1.37.5-alpine__bda2ee084bed.cdx.json.gz](./current/official--1.37.5-alpine__bda2ee084bed.cdx.json.gz) |
| official | `1.37.4` | `2bb2e0344616` | debian 13.7 | 2822 | 1 | 3C / 90H | 100.0 | [official--1.37.4__2bb2e0344616.cdx.json.gz](./current/official--1.37.4__2bb2e0344616.cdx.json.gz) |
| official | `1.37.4-alpine` | `7d90670a4e25` | alpine 3.24.2 | 849 | 1 | 9C / 48H | 100.0 | [official--1.37.4-alpine__7d90670a4e25.cdx.json.gz](./current/official--1.37.4-alpine__7d90670a4e25.cdx.json.gz) |
| official | `1.37.3` | `4ecafc9049c7` | debian 13.6 | 2813 | 1 | 8C / 98H | 100.0 | [official--1.37.3__4ecafc9049c7.cdx.json.gz](./current/official--1.37.3__4ecafc9049c7.cdx.json.gz) |
| official | `1.37.3-alpine` | `c7af321414c5` | alpine 3.24.1 | 847 | 1 | 9C / 52H | 100.0 | [official--1.37.3-alpine__c7af321414c5.cdx.json.gz](./current/official--1.37.3-alpine__c7af321414c5.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `1.37.2` | `5d326778c22f` | debian 13.6 | 2813 | 1 | 8C / 109H | 100.0 | [official--1.37.2__5d326778c22f.cdx.json.gz](./archive/official--1.37.2__5d326778c22f.cdx.json.gz) |
| official | `1.37.2-alpine` | `2e635df29ecd` | alpine 3.24.1 | 847 | 1 | 13C / 66H | 100.0 | [official--1.37.2-alpine__2e635df29ecd.cdx.json.gz](./archive/official--1.37.2-alpine__2e635df29ecd.cdx.json.gz) |
| official | `1.37.1-alpine` | `8e40ec37553b` | alpine 3.24.1 | 847 | 1 | 7C / 27H | 100.0 | [official--1.37.1-alpine__8e40ec37553b.cdx.json.gz](./archive/official--1.37.1-alpine__8e40ec37553b.cdx.json.gz) |
| official | `latest` | `f8863ab25193` | debian 13.7 | 2820 | 0 | 2C / 88H | 100.0 | [official--latest__f8863ab25193.cdx.json.gz](./archive/official--latest__f8863ab25193.cdx.json.gz) |
| official | `alpine` | `bda2ee084bed` | alpine 3.24.3 | 846 | 0 | 1C / 31H | 100.0 | [official--alpine__bda2ee084bed.cdx.json.gz](./archive/official--alpine__bda2ee084bed.cdx.json.gz) |
