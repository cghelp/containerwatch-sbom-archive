# Jenkins — Historical SBOM Archive

Extensible open-source CI/CD automation server (LTS builds).

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/jenkins/](https://sbompulse.dev/apps/jenkins/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-17T11:53:38+00:00

## VEX Exclusions

Per-container VEX statements for `Jenkins` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/jenkins/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| lts | `2.580.3-lts` | `50a6f7adaa81` | debian 13.7 | 8496 | 1 | 13C / 91H | 100.0 | [lts--2.580.3-lts__50a6f7adaa81.cdx.json.gz](./current/lts--2.580.3-lts__50a6f7adaa81.cdx.json.gz) |
| lts | `2.580.2-lts` | `19db581de85e` | debian 13.7 | 8496 | 1 | 13C / 112H | 100.0 | [lts--2.580.2-lts__19db581de85e.cdx.json.gz](./current/lts--2.580.2-lts__19db581de85e.cdx.json.gz) |
| lts | `2.580.1-lts` | `5e70c4e8c970` | debian 13.7 | 8499 | 2 | 17C / 127H | 100.0 | [lts--2.580.1-lts__5e70c4e8c970.cdx.json.gz](./current/lts--2.580.1-lts__5e70c4e8c970.cdx.json.gz) |
| lts | `lts-alpine` | `00521712eac5` | alpine 3.24.4 | 1442 | 0 | 1C / 16H | 100.0 | [lts--lts-alpine__00521712eac5.cdx.json.gz](./current/lts--lts-alpine__00521712eac5.cdx.json.gz) |
| lts | `lts` | `50a6f7adaa81` | debian 13.7 | 8496 | 1 | 13C / 91H | 100.0 | [lts--lts__50a6f7adaa81.cdx.json.gz](./current/lts--lts__50a6f7adaa81.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

_No historical releases archived yet. Once more than 10 releases or superseded mutable tags accumulate, older SBOMs are automatically preserved here forever._
