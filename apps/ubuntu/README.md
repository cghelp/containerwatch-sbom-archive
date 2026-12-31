# Ubuntu — Historical SBOM Archive

Official Ubuntu LTS Linux container base images.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/ubuntu/](https://sbompulse.dev/apps/ubuntu/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-31T13:39:46+00:00

## VEX Exclusions

Per-container VEX statements for `Ubuntu` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/ubuntu/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `59ece4bf6b7e` | ubuntu 26.04 | 5425 | 0 | 2C / 26H | 100.0 | [official--latest__59ece4bf6b7e.cdx.json.gz](./current/official--latest__59ece4bf6b7e.cdx.json.gz) |
| official | `27.04` | `ffebdb996e10` | ubuntu 27.04 | 5346 | 0 | 0C / 4H | 25.7 | [official--27.04__ffebdb996e10.cdx.json.gz](./current/official--27.04__ffebdb996e10.cdx.json.gz) |
| official | `26.10` | `ed2128eae94f` | ubuntu 26.10 | 5457 | 0 | 2C / 23H | 100.0 | [official--26.10__ed2128eae94f.cdx.json.gz](./current/official--26.10__ed2128eae94f.cdx.json.gz) |
| official | `26.04` | `59ece4bf6b7e` | ubuntu 26.04 | 5425 | 0 | 2C / 26H | 100.0 | [official--26.04__59ece4bf6b7e.cdx.json.gz](./current/official--26.04__59ece4bf6b7e.cdx.json.gz) |
| official | `25.10` | `e0b84ef30bbe` | ubuntu 25.10 | 2829 | 0 | 3C / 11H | 100.0 | [official--25.10__e0b84ef30bbe.cdx.json.gz](./current/official--25.10__e0b84ef30bbe.cdx.json.gz) |
| official | `25.04` | `34e8533bf27a` | ubuntu 25.04 | 2293 | 0 | 1C / 6H | 73.9 | [official--25.04__34e8533bf27a.cdx.json.gz](./current/official--25.04__34e8533bf27a.cdx.json.gz) |
| official | `24.10` | `f995e05e8adc` | ubuntu 24.10 | 2333 | 0 | 0C / 3H | 26.7 | [official--24.10__f995e05e8adc.cdx.json.gz](./current/official--24.10__f995e05e8adc.cdx.json.gz) |
| official | `24.04` | `2cdbdced2e49` | ubuntu 24.04 | 2358 | 0 | 2C / 8H | 100.0 | [official--24.04__2cdbdced2e49.cdx.json.gz](./current/official--24.04__2cdbdced2e49.cdx.json.gz) |
| official | `23.10` | `c57e8a329cd8` | ubuntu 23.10 | 2334 | 0 | 0C / 0H | 4.3 | [official--23.10__c57e8a329cd8.cdx.json.gz](./current/official--23.10__c57e8a329cd8.cdx.json.gz) |
| official | `22.04` | `9040fa528ca1` | ubuntu 22.04 | 2395 | 0 | 2C / 11H | 100.0 | [official--22.04__9040fa528ca1.cdx.json.gz](./current/official--22.04__9040fa528ca1.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

_No historical releases archived yet. Once more than 10 releases or superseded mutable tags accumulate, older SBOMs are automatically preserved here forever._
