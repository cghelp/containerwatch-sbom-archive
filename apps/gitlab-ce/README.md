# GitLab CE — Historical SBOM Archive

Open-source DevSecOps platform with Git repositories, CI/CD, and container registry.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/gitlab-ce/](https://sbompulse.dev/apps/gitlab-ce/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-31T13:39:46+00:00

## VEX Exclusions

Per-container VEX statements for `GitLab CE` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/gitlab-ce/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `b4271e412afa` | ubuntu 24.04 | 107382 | 0 | 10C / 89H | 100.0 | [official--latest__b4271e412afa.cdx.json.gz](./current/official--latest__b4271e412afa.cdx.json.gz) |
| official | `19.7.0-ce.0` | `b4271e412afa` | ubuntu 24.04 | 107382 | 0 | 10C / 89H | 100.0 | [official--19.7.0-ce.0__b4271e412afa.cdx.json.gz](./current/official--19.7.0-ce.0__b4271e412afa.cdx.json.gz) |
| official | `19.6.4-ce.0` | `daf143372954` | ubuntu 24.04 | 106454 | 0 | 10C / 93H | 100.0 | [official--19.6.4-ce.0__daf143372954.cdx.json.gz](./current/official--19.6.4-ce.0__daf143372954.cdx.json.gz) |
| official | `19.6.3-ce.0` | `2a5d18e243ee` | ubuntu 24.04 | 106452 | 0 | 10C / 95H | 100.0 | [official--19.6.3-ce.0__2a5d18e243ee.cdx.json.gz](./current/official--19.6.3-ce.0__2a5d18e243ee.cdx.json.gz) |
| official | `19.6.2-ce.0` | `5629a7287ea1` | ubuntu 24.04 | 106437 | 0 | 10C / 106H | 100.0 | [official--19.6.2-ce.0__5629a7287ea1.cdx.json.gz](./current/official--19.6.2-ce.0__5629a7287ea1.cdx.json.gz) |
| official | `19.6.1-ce.0` | `961f98f0ba6d` | ubuntu 24.04 | 106437 | 0 | 10C / 106H | 100.0 | [official--19.6.1-ce.0__961f98f0ba6d.cdx.json.gz](./current/official--19.6.1-ce.0__961f98f0ba6d.cdx.json.gz) |
| official | `19.6.0-ce.0` | `24fcc180d65d` | ubuntu 24.04 | 106433 | 0 | 10C / 106H | 100.0 | [official--19.6.0-ce.0__24fcc180d65d.cdx.json.gz](./current/official--19.6.0-ce.0__24fcc180d65d.cdx.json.gz) |
| official | `19.5.11-ce.0` | `e40b2811e78d` | ubuntu 24.04 | 109780 | 0 | 12C / 104H | 100.0 | [official--19.5.11-ce.0__e40b2811e78d.cdx.json.gz](./current/official--19.5.11-ce.0__e40b2811e78d.cdx.json.gz) |
| official | `19.5.10-ce.0` | `2fb1f9a5d969` | ubuntu 24.04 | 109708 | 0 | 12C / 106H | 100.0 | [official--19.5.10-ce.0__2fb1f9a5d969.cdx.json.gz](./current/official--19.5.10-ce.0__2fb1f9a5d969.cdx.json.gz) |
| official | `19.5.9-ce.0` | `401d34250d13` | ubuntu 24.04 | 109695 | 0 | 12C / 117H | 100.0 | [official--19.5.9-ce.0__401d34250d13.cdx.json.gz](./current/official--19.5.9-ce.0__401d34250d13.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `19.5.8-ce.0` | `037fc3c70a4d` | ubuntu 24.04 | 109693 | 0 | 12C / 117H | 100.0 | [official--19.5.8-ce.0__037fc3c70a4d.cdx.json.gz](./archive/official--19.5.8-ce.0__037fc3c70a4d.cdx.json.gz) |
| official | `19.5.6-ce.0` | `9a90d28ca58d` | ubuntu 24.04 | 109692 | 0 | 12C / 117H | 100.0 | [official--19.5.6-ce.0__9a90d28ca58d.cdx.json.gz](./archive/official--19.5.6-ce.0__9a90d28ca58d.cdx.json.gz) |
| official | `latest` | `daf143372954` | ubuntu 24.04 | 106454 | 0 | 10C / 93H | 100.0 | [official--latest__daf143372954.cdx.json.gz](./archive/official--latest__daf143372954.cdx.json.gz) |
