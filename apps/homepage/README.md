# Homepage — Historical SBOM Archive

Modern application dashboard with Docker service status and API integrations.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/homepage/](https://sbompulse.dev/apps/homepage/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-02T12:45:10+00:00

## VEX Exclusions

Per-container VEX statements for `Homepage` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/homepage/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `d3db87b08104` | alpine 3.25.1 | 839 | 0 | 0C / 5H | 37.7 | [official--latest__d3db87b08104.cdx.json.gz](./current/official--latest__d3db87b08104.cdx.json.gz) |
| official | `v2.11.1` | `d3db87b08104` | alpine 3.25.1 | 839 | 0 | 0C / 5H | 37.7 | [official--v2.11.1__d3db87b08104.cdx.json.gz](./current/official--v2.11.1__d3db87b08104.cdx.json.gz) |
| official | `v2.11.0` | `c9971307e471` | alpine 3.25.1 | 1127 | 0 | 0C / 32H | 100.0 | [official--v2.11.0__c9971307e471.cdx.json.gz](./current/official--v2.11.0__c9971307e471.cdx.json.gz) |
| official | `v2.10.0` | `0faaf6740057` | alpine 3.25.0 | 1127 | 0 | 0C / 33H | 100.0 | [official--v2.10.0__0faaf6740057.cdx.json.gz](./current/official--v2.10.0__0faaf6740057.cdx.json.gz) |
| official | `v2.9.1` | `539cb70589f1` | alpine 3.24.4 | 1127 | 0 | 1C / 47H | 100.0 | [official--v2.9.1__539cb70589f1.cdx.json.gz](./current/official--v2.9.1__539cb70589f1.cdx.json.gz) |
| official | `v2.9.0` | `3854076e4eea` | alpine 3.24.4 | 1127 | 0 | 1C / 47H | 100.0 | [official--v2.9.0__3854076e4eea.cdx.json.gz](./current/official--v2.9.0__3854076e4eea.cdx.json.gz) |
| official | `v2.8.0` | `6f4dfcd7b49b` | alpine 3.24.4 | 1126 | 0 | 1C / 55H | 100.0 | [official--v2.8.0__6f4dfcd7b49b.cdx.json.gz](./current/official--v2.8.0__6f4dfcd7b49b.cdx.json.gz) |
| official | `v2.7.0` | `f1c9e802a0b9` | alpine 3.24.3 | 1126 | 0 | 1C / 65H | 100.0 | [official--v2.7.0__f1c9e802a0b9.cdx.json.gz](./current/official--v2.7.0__f1c9e802a0b9.cdx.json.gz) |
| official | `v2.6.0` | `4d522c441303` | alpine 3.24.2 | 1230 | 1 | 5C / 80H | 100.0 | [official--v2.6.0__4d522c441303.cdx.json.gz](./current/official--v2.6.0__4d522c441303.cdx.json.gz) |
| official | `v2.5.0` | `5f938df11a63` | alpine 3.24.2 | 1260 | 2 | 6C / 81H | 100.0 | [official--v2.5.0__5f938df11a63.cdx.json.gz](./current/official--v2.5.0__5f938df11a63.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `v2.4.0` | `1c7732541505` | alpine 3.24.1 | 1258 | 2 | 10C / 92H | 100.0 | [official--v2.4.0__1c7732541505.cdx.json.gz](./archive/official--v2.4.0__1c7732541505.cdx.json.gz) |
| official | `v2.3.0` | `913a68a2fb45` | alpine 3.24.1 | 1258 | 2 | 8C / 83H | 100.0 | [official--v2.3.0__913a68a2fb45.cdx.json.gz](./archive/official--v2.3.0__913a68a2fb45.cdx.json.gz) |
| official | `v2.2.0` | `a53cc29a8388` | alpine 3.24.1 | 1258 | 2 | 8C / 83H | 100.0 | [official--v2.2.0__a53cc29a8388.cdx.json.gz](./archive/official--v2.2.0__a53cc29a8388.cdx.json.gz) |
| official | `latest` | `c9971307e471` | alpine 3.25.1 | 1127 | 0 | 0C / 32H | 100.0 | [official--latest__c9971307e471.cdx.json.gz](./archive/official--latest__c9971307e471.cdx.json.gz) |
| official | `latest` | `0faaf6740057` | alpine 3.25.0 | 1127 | 0 | 0C / 33H | 100.0 | [official--latest__0faaf6740057.cdx.json.gz](./archive/official--latest__0faaf6740057.cdx.json.gz) |
