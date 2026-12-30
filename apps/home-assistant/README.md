# Home Assistant — Historical SBOM Archive

Open-source home automation platform focused on local control and privacy.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/home-assistant/](https://sbompulse.dev/apps/home-assistant/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-30T13:00:06+00:00

## VEX Exclusions

Per-container VEX statements for `Home Assistant` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/home-assistant/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `5501371073e2` | alpine 3.24.3 | 9439 | 1 | 19C / 159H | 100.0 | [official--latest__5501371073e2.cdx.json.gz](./current/official--latest__5501371073e2.cdx.json.gz) |
| official | `stable` | `5501371073e2` | alpine 3.24.3 | 9439 | 1 | 19C / 159H | 100.0 | [official--stable__5501371073e2.cdx.json.gz](./current/official--stable__5501371073e2.cdx.json.gz) |
| official | `2024.10.2` | `4a9f22291ca5` | alpine 3.20.1 | 12990 | 3 | 71C / 498H | 100.0 | [official--2024.10.2__4a9f22291ca5.cdx.json.gz](./current/official--2024.10.2__4a9f22291ca5.cdx.json.gz) |
| official | `2024.10.1` | `4576a54b0771` | alpine 3.20.1 | 12992 | 3 | 71C / 498H | 100.0 | [official--2024.10.1__4576a54b0771.cdx.json.gz](./current/official--2024.10.1__4576a54b0771.cdx.json.gz) |
| official | `2024.10.0` | `2906842d3eb2` | alpine 3.20.1 | 12992 | 3 | 71C / 498H | 100.0 | [official--2024.10.0__2906842d3eb2.cdx.json.gz](./current/official--2024.10.0__2906842d3eb2.cdx.json.gz) |
| official | `2024.9.3` | `6dc8d746c9cb` | alpine 3.20.1 | 12962 | 3 | 71C / 498H | 100.0 | [official--2024.9.3__6dc8d746c9cb.cdx.json.gz](./current/official--2024.9.3__6dc8d746c9cb.cdx.json.gz) |
| official | `2024.9.2` | `babe87c9f5a8` | alpine 3.20.1 | 12962 | 3 | 71C / 498H | 100.0 | [official--2024.9.2__babe87c9f5a8.cdx.json.gz](./current/official--2024.9.2__babe87c9f5a8.cdx.json.gz) |
| official | `2024.9.1` | `e8a90abcaeeb` | alpine 3.20.1 | 12962 | 3 | 71C / 498H | 100.0 | [official--2024.9.1__e8a90abcaeeb.cdx.json.gz](./current/official--2024.9.1__e8a90abcaeeb.cdx.json.gz) |
| official | `2024.9.0` | `d1ad64b95b1d` | alpine 3.20.1 | 12964 | 3 | 71C / 498H | 100.0 | [official--2024.9.0__d1ad64b95b1d.cdx.json.gz](./current/official--2024.9.0__d1ad64b95b1d.cdx.json.gz) |
| official | `2024.8.3` | `d3580d193f00` | alpine 3.20.1 | 12858 | 3 | 71C / 493H | 100.0 | [official--2024.8.3__d3580d193f00.cdx.json.gz](./current/official--2024.8.3__d3580d193f00.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `2024.8.2` | `f4f1dbd0187b` | alpine 3.20.1 | 12858 | 3 | 71C / 493H | 100.0 | [official--2024.8.2__f4f1dbd0187b.cdx.json.gz](./archive/official--2024.8.2__f4f1dbd0187b.cdx.json.gz) |
| official | `stable` | `43ce996bc9aa` | alpine 3.24.3 | 9437 | 1 | 19C / 127H | 100.0 | [official--stable__43ce996bc9aa.cdx.json.gz](./archive/official--stable__43ce996bc9aa.cdx.json.gz) |
| official | `latest` | `43ce996bc9aa` | alpine 3.24.3 | 9437 | 1 | 19C / 127H | 100.0 | [official--latest__43ce996bc9aa.cdx.json.gz](./archive/official--latest__43ce996bc9aa.cdx.json.gz) |
| official | `stable` | `c4db5b6ae253` | alpine 3.24.3 | 9440 | 1 | 19C / 127H | 100.0 | [official--stable__c4db5b6ae253.cdx.json.gz](./archive/official--stable__c4db5b6ae253.cdx.json.gz) |
| official | `latest` | `c4db5b6ae253` | alpine 3.24.3 | 9440 | 1 | 19C / 127H | 100.0 | [official--latest__c4db5b6ae253.cdx.json.gz](./archive/official--latest__c4db5b6ae253.cdx.json.gz) |
| official | `stable` | `0a3a7badf29b` | alpine 3.24.3 | 9431 | 1 | 18C / 127H | 100.0 | [official--stable__0a3a7badf29b.cdx.json.gz](./archive/official--stable__0a3a7badf29b.cdx.json.gz) |
| official | `latest` | `0a3a7badf29b` | alpine 3.24.3 | 9431 | 1 | 18C / 127H | 100.0 | [official--latest__0a3a7badf29b.cdx.json.gz](./archive/official--latest__0a3a7badf29b.cdx.json.gz) |
| official | `stable` | `6bdeff76dcd5` | alpine 3.24.3 | 9434 | 1 | 18C / 121H | 100.0 | [official--stable__6bdeff76dcd5.cdx.json.gz](./archive/official--stable__6bdeff76dcd5.cdx.json.gz) |
| official | `latest` | `6bdeff76dcd5` | alpine 3.24.3 | 9434 | 1 | 18C / 121H | 100.0 | [official--latest__6bdeff76dcd5.cdx.json.gz](./archive/official--latest__6bdeff76dcd5.cdx.json.gz) |
| official | `stable` | `fbbd521bd989` | alpine 3.24.3 | 9431 | 1 | 15C / 103H | 100.0 | [official--stable__fbbd521bd989.cdx.json.gz](./archive/official--stable__fbbd521bd989.cdx.json.gz) |
| official | `latest` | `fbbd521bd989` | alpine 3.24.3 | 9431 | 1 | 15C / 103H | 100.0 | [official--latest__fbbd521bd989.cdx.json.gz](./archive/official--latest__fbbd521bd989.cdx.json.gz) |
