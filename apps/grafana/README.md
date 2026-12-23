# Grafana — Historical SBOM Archive

Open-source analytics, observability dashboards, and alerting platform.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/grafana/](https://sbompulse.dev/apps/grafana/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-23T20:09:36+00:00

## VEX Exclusions

Per-container VEX statements for `Grafana` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/grafana/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `4c61e02df419` | alpine 3.24.4 | 2820 | 0 | 1C / 20H | 100.0 | [official--latest__4c61e02df419.cdx.json.gz](./current/official--latest__4c61e02df419.cdx.json.gz) |
| official | `main` | `a37cfa1becf7` | alpine 3.23.4 | 1745 | 1 | 32C / 137H | 100.0 | [official--main__a37cfa1becf7.cdx.json.gz](./current/official--main__a37cfa1becf7.cdx.json.gz) |
| official | `13.4.1` | `4c61e02df419` | alpine 3.24.4 | 2820 | 0 | 1C / 20H | 100.0 | [official--13.4.1__4c61e02df419.cdx.json.gz](./current/official--13.4.1__4c61e02df419.cdx.json.gz) |
| official | `13.4.0` | `39ea0b320e02` | alpine 3.24.4 | 2820 | 0 | 1C / 20H | 100.0 | [official--13.4.0__39ea0b320e02.cdx.json.gz](./current/official--13.4.0__39ea0b320e02.cdx.json.gz) |
| official | `13.3.4` | `f359efbcc4bc` | alpine 3.24.4 | 2748 | 0 | 1C / 20H | 100.0 | [official--13.3.4__f359efbcc4bc.cdx.json.gz](./current/official--13.3.4__f359efbcc4bc.cdx.json.gz) |
| official | `13.3.3` | `2bffd29b5a58` | alpine 3.24.4 | 2744 | 0 | 1C / 21H | 100.0 | [official--13.3.3__2bffd29b5a58.cdx.json.gz](./current/official--13.3.3__2bffd29b5a58.cdx.json.gz) |
| official | `13.3.2` | `1b8b4d34bde1` | alpine 3.24.4 | 2740 | 0 | 3C / 33H | 100.0 | [official--13.3.2__1b8b4d34bde1.cdx.json.gz](./current/official--13.3.2__1b8b4d34bde1.cdx.json.gz) |
| official | `13.3.1` | `1c88285f1dd3` | alpine 3.24.3 | 2735 | 1 | 4C / 39H | 100.0 | [official--13.3.1__1c88285f1dd3.cdx.json.gz](./current/official--13.3.1__1c88285f1dd3.cdx.json.gz) |
| official | `13.3.0` | `6e5d30633867` | alpine 3.24.3 | 2731 | 1 | 4C / 41H | 100.0 | [official--13.3.0__6e5d30633867.cdx.json.gz](./current/official--13.3.0__6e5d30633867.cdx.json.gz) |
| official | `13.2.9` | `cb1a08413deb` | alpine 3.24.4 | 2704 | 0 | 1C / 20H | 100.0 | [official--13.2.9__cb1a08413deb.cdx.json.gz](./current/official--13.2.9__cb1a08413deb.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `13.2.8` | `b62e6583a021` | alpine 3.24.4 | 2700 | 0 | 1C / 21H | 100.0 | [official--13.2.8__b62e6583a021.cdx.json.gz](./archive/official--13.2.8__b62e6583a021.cdx.json.gz) |
| official | `13.2.7` | `6a18782a9a4b` | alpine 3.24.4 | 2696 | 0 | 3C / 33H | 100.0 | [official--13.2.7__6a18782a9a4b.cdx.json.gz](./archive/official--13.2.7__6a18782a9a4b.cdx.json.gz) |
| official | `13.2.6` | `1dd8c8bcad8e` | alpine 3.24.3 | 2694 | 1 | 4C / 39H | 100.0 | [official--13.2.6__1dd8c8bcad8e.cdx.json.gz](./archive/official--13.2.6__1dd8c8bcad8e.cdx.json.gz) |
| official | `13.2.5` | `ffeeebf613b0` | alpine 3.24.3 | 2682 | 1 | 4C / 42H | 100.0 | [official--13.2.5__ffeeebf613b0.cdx.json.gz](./archive/official--13.2.5__ffeeebf613b0.cdx.json.gz) |
| official | `13.2.4` | `7b22f3edf947` | alpine 3.24.2 | 2690 | 1 | 10C / 76H | 100.0 | [official--13.2.4__7b22f3edf947.cdx.json.gz](./archive/official--13.2.4__7b22f3edf947.cdx.json.gz) |
| official | `13.2.3` | `d84563330dc9` | alpine 3.24.2 | 2688 | 1 | 10C / 76H | 100.0 | [official--13.2.3__d84563330dc9.cdx.json.gz](./archive/official--13.2.3__d84563330dc9.cdx.json.gz) |
| official | `13.2.2` | `9924c7fe0eff` | alpine 3.24.1 | 2692 | 1 | 11C / 104H | 100.0 | [official--13.2.2__9924c7fe0eff.cdx.json.gz](./archive/official--13.2.2__9924c7fe0eff.cdx.json.gz) |
| official | `latest` | `39ea0b320e02` | alpine 3.24.4 | 2820 | 0 | 1C / 20H | 100.0 | [official--latest__39ea0b320e02.cdx.json.gz](./archive/official--latest__39ea0b320e02.cdx.json.gz) |
| official | `latest` | `1b8b4d34bde1` | alpine 3.24.4 | 2740 | 0 | 3C / 33H | 100.0 | [official--latest__1b8b4d34bde1.cdx.json.gz](./archive/official--latest__1b8b4d34bde1.cdx.json.gz) |
