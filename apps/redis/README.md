# Redis — Historical SBOM Archive

In-memory key-value data store, cache, and message broker.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/redis/](https://sbompulse.dev/apps/redis/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-30T13:00:06+00:00

## VEX Exclusions

Per-container VEX statements for `Redis` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/redis/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `2b35f3c18edf` | debian 13.8 | 2516 | 0 | 0C / 19H | 100.0 | [official--latest__2b35f3c18edf.cdx.json.gz](./current/official--latest__2b35f3c18edf.cdx.json.gz) |
| official | `7-alpine` | `e4ee3e03ce8f` | alpine 3.22.8 | 709 | 0 | 1C / 16H | 100.0 | [official--7-alpine__e4ee3e03ce8f.cdx.json.gz](./current/official--7-alpine__e4ee3e03ce8f.cdx.json.gz) |
| official | `8.12.2` | `2b35f3c18edf` | debian 13.8 | 2516 | 0 | 0C / 19H | 100.0 | [official--8.12.2__2b35f3c18edf.cdx.json.gz](./current/official--8.12.2__2b35f3c18edf.cdx.json.gz) |
| official | `8.12.2-alpine` | `784c64a831a6` | alpine 3.23.8 | 713 | 0 | 0C / 8H | 51.8 | [official--8.12.2-alpine__784c64a831a6.cdx.json.gz](./current/official--8.12.2-alpine__784c64a831a6.cdx.json.gz) |
| official | `8.12.1` | `fb203e9d513a` | debian 13.8 | 2516 | 0 | 0C / 21H | 100.0 | [official--8.12.1__fb203e9d513a.cdx.json.gz](./current/official--8.12.1__fb203e9d513a.cdx.json.gz) |
| official | `8.12.1-alpine` | `cb0e32462c86` | alpine 3.23.8 | 713 | 0 | 0C / 8H | 51.8 | [official--8.12.1-alpine__cb0e32462c86.cdx.json.gz](./current/official--8.12.1-alpine__cb0e32462c86.cdx.json.gz) |
| official | `8.12.0` | `29f0fcb48d8f` | debian 13.8 | 2516 | 0 | 0C / 28H | 100.0 | [official--8.12.0__29f0fcb48d8f.cdx.json.gz](./current/official--8.12.0__29f0fcb48d8f.cdx.json.gz) |
| official | `8.12.0-alpine` | `bf33e63600ae` | alpine 3.23.8 | 713 | 0 | 0C / 17H | 100.0 | [official--8.12.0-alpine__bf33e63600ae.cdx.json.gz](./current/official--8.12.0-alpine__bf33e63600ae.cdx.json.gz) |
| official | `8.10.5` | `6e5e4298228a` | debian 13.8 | 2516 | 0 | 0C / 19H | 100.0 | [official--8.10.5__6e5e4298228a.cdx.json.gz](./current/official--8.10.5__6e5e4298228a.cdx.json.gz) |
| official | `8.10.5-alpine` | `2c4ca846a3db` | alpine 3.23.8 | 713 | 0 | 0C / 8H | 51.8 | [official--8.10.5-alpine__2c4ca846a3db.cdx.json.gz](./current/official--8.10.5-alpine__2c4ca846a3db.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `8.12.2` | `4c66dca3c1a2` | debian 13.8 | 2516 | 0 | 2C / 24H | 100.0 | [official--8.12.2__4c66dca3c1a2.cdx.json.gz](./archive/official--8.12.2__4c66dca3c1a2.cdx.json.gz) |
| official | `8.10.5` | `3a29772e64ac` | debian 13.8 | 2516 | 0 | 2C / 24H | 100.0 | [official--8.10.5__3a29772e64ac.cdx.json.gz](./archive/official--8.10.5__3a29772e64ac.cdx.json.gz) |
| official | `8.10.4` | `c677c447e813` | debian 13.8 | 2516 | 0 | 0C / 21H | 100.0 | [official--8.10.4__c677c447e813.cdx.json.gz](./archive/official--8.10.4__c677c447e813.cdx.json.gz) |
| official | `8.10.4-alpine` | `5bce4e95972d` | alpine 3.23.8 | 713 | 0 | 0C / 8H | 51.8 | [official--8.10.4-alpine__5bce4e95972d.cdx.json.gz](./archive/official--8.10.4-alpine__5bce4e95972d.cdx.json.gz) |
| official | `8.10.3` | `f5e96f8f922d` | debian 13.8 | 2516 | 0 | 0C / 28H | 100.0 | [official--8.10.3__f5e96f8f922d.cdx.json.gz](./archive/official--8.10.3__f5e96f8f922d.cdx.json.gz) |
| official | `8.10.3-alpine` | `41ed50f5c0d9` | alpine 3.23.8 | 713 | 0 | 1C / 10H | 90.2 | [official--8.10.3-alpine__41ed50f5c0d9.cdx.json.gz](./archive/official--8.10.3-alpine__41ed50f5c0d9.cdx.json.gz) |
| official | `8.8.5-alpine` | `95aaa2d67ec8` | alpine 3.23.8 | 711 | 0 | 0C / 3H | 32.8 | [official--8.8.5-alpine__95aaa2d67ec8.cdx.json.gz](./archive/official--8.8.5-alpine__95aaa2d67ec8.cdx.json.gz) |
| official | `8.8.4` | `5eae7f4f36fa` | debian 13.8 | 2516 | 0 | 0C / 28H | 100.0 | [official--8.8.4__5eae7f4f36fa.cdx.json.gz](./archive/official--8.8.4__5eae7f4f36fa.cdx.json.gz) |
| official | `8.8.4-alpine` | `b85e284e14f6` | alpine 3.23.8 | 711 | 0 | 1C / 10H | 90.2 | [official--8.8.4-alpine__b85e284e14f6.cdx.json.gz](./archive/official--8.8.4-alpine__b85e284e14f6.cdx.json.gz) |
| official | `8.6.8` | `79d07e7fc279` | debian 13.8 | 2516 | 0 | 0C / 28H | 100.0 | [official--8.6.8__79d07e7fc279.cdx.json.gz](./archive/official--8.6.8__79d07e7fc279.cdx.json.gz) |
| official | `8.6.8-alpine` | `560c2beb31bc` | alpine 3.23.8 | 711 | 0 | 1C / 10H | 90.2 | [official--8.6.8-alpine__560c2beb31bc.cdx.json.gz](./archive/official--8.6.8-alpine__560c2beb31bc.cdx.json.gz) |
| official | `8.4.8-alpine` | `35b3979c49e4` | alpine 3.22.8 | 713 | 0 | 1C / 10H | 90.2 | [official--8.4.8-alpine__35b3979c49e4.cdx.json.gz](./archive/official--8.4.8-alpine__35b3979c49e4.cdx.json.gz) |
| official | `latest` | `fb203e9d513a` | debian 13.8 | 2516 | 0 | 0C / 21H | 100.0 | [official--latest__fb203e9d513a.cdx.json.gz](./archive/official--latest__fb203e9d513a.cdx.json.gz) |
| official | `latest` | `29f0fcb48d8f` | debian 13.8 | 2516 | 0 | 0C / 28H | 100.0 | [official--latest__29f0fcb48d8f.cdx.json.gz](./archive/official--latest__29f0fcb48d8f.cdx.json.gz) |
| official | `latest` | `4c66dca3c1a2` | debian 13.8 | 2516 | 0 | 2C / 24H | 100.0 | [official--latest__4c66dca3c1a2.cdx.json.gz](./archive/official--latest__4c66dca3c1a2.cdx.json.gz) |
