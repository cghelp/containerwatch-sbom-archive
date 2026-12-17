# GitLab CE — Historical SBOM Archive

Open-source DevSecOps platform with Git repositories, CI/CD, and container registry.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/gitlab-ce/](https://sbompulse.dev/apps/gitlab-ce/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-17T11:53:38+00:00

## VEX Exclusions

Per-container VEX statements for `GitLab CE` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/gitlab-ce/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `daf143372954` | ubuntu 24.04 | 106454 | 0 | 9C / 82H | 100.0 | [official--latest__daf143372954.cdx.json.gz](./current/official--latest__daf143372954.cdx.json.gz) |
| official | `19.6.4-ce.0` | `daf143372954` | ubuntu 24.04 | 106454 | 0 | 9C / 82H | 100.0 | [official--19.6.4-ce.0__daf143372954.cdx.json.gz](./current/official--19.6.4-ce.0__daf143372954.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

_No historical releases archived yet. Once more than 10 releases or superseded mutable tags accumulate, older SBOMs are automatically preserved here forever._
