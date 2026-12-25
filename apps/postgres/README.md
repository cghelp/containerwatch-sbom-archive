# PostgreSQL — Historical SBOM Archive

Advanced open-source relational database server with Alpine image variants.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/postgres/](https://sbompulse.dev/apps/postgres/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-25T12:30:41+00:00

## VEX Exclusions

Per-container VEX statements for `PostgreSQL` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/postgres/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `d455254c50c6` | debian 13.8 | 8085 | 0 | 3C / 57H | 100.0 | [official--latest__d455254c50c6.cdx.json.gz](./current/official--latest__d455254c50c6.cdx.json.gz) |
| official | `19.0` | `d455254c50c6` | debian 13.8 | 8085 | 0 | 3C / 57H | 100.0 | [official--19.0__d455254c50c6.cdx.json.gz](./current/official--19.0__d455254c50c6.cdx.json.gz) |
| official | `19.0-alpine` | `89b4108c50af` | alpine 3.25.1 | 889 | 0 | 4C / 38H | 100.0 | [official--19.0-alpine__89b4108c50af.cdx.json.gz](./current/official--19.0-alpine__89b4108c50af.cdx.json.gz) |
| official | `18.7` | `07315615d76e` | debian 13.8 | 8034 | 0 | 3C / 57H | 100.0 | [official--18.7__07315615d76e.cdx.json.gz](./current/official--18.7__07315615d76e.cdx.json.gz) |
| official | `18.7-alpine` | `e36f9d7e8a6e` | alpine 3.25.1 | 889 | 0 | 4C / 38H | 100.0 | [official--18.7-alpine__e36f9d7e8a6e.cdx.json.gz](./current/official--18.7-alpine__e36f9d7e8a6e.cdx.json.gz) |
| official | `18.6` | `e923a22ac074` | debian 13.7 | 7481 | 0 | 3C / 71H | 100.0 | [official--18.6__e923a22ac074.cdx.json.gz](./current/official--18.6__e923a22ac074.cdx.json.gz) |
| official | `18.6-alpine` | `300ebd02c6d4` | alpine 3.24.4 | 888 | 1 | 5C / 110H | 100.0 | [official--18.6-alpine__300ebd02c6d4.cdx.json.gz](./current/official--18.6-alpine__300ebd02c6d4.cdx.json.gz) |
| official | `18.4` | `4cc13dede823` | debian 13.6 | 7472 | 0 | 8C / 82H | 100.0 | [official--18.4__4cc13dede823.cdx.json.gz](./current/official--18.4__4cc13dede823.cdx.json.gz) |
| official | `18.4-alpine` | `b6a16ed0eb96` | alpine 3.24.1 | 888 | 2 | 17C / 173H | 100.0 | [official--18.4-alpine__b6a16ed0eb96.cdx.json.gz](./current/official--18.4-alpine__b6a16ed0eb96.cdx.json.gz) |
| official | `17.12` | `e711be2c7ff6` | debian 13.8 | 7955 | 0 | 3C / 63H | 100.0 | [official--17.12__e711be2c7ff6.cdx.json.gz](./current/official--17.12__e711be2c7ff6.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `19.0-alpine` | `376cef3def62` | alpine 3.25.0 | 889 | 0 | 4C / 41H | 100.0 | [official--19.0-alpine__376cef3def62.cdx.json.gz](./archive/official--19.0-alpine__376cef3def62.cdx.json.gz) |
| official | `19.0` | `3fb624f672a1` | debian 13.8 | 8085 | 0 | 3C / 63H | 100.0 | [official--19.0__3fb624f672a1.cdx.json.gz](./archive/official--19.0__3fb624f672a1.cdx.json.gz) |
| official | `19.0-alpine` | `8e81a4840971` | alpine 3.24.4 | 888 | 0 | 4C / 46H | 100.0 | [official--19.0-alpine__8e81a4840971.cdx.json.gz](./archive/official--19.0-alpine__8e81a4840971.cdx.json.gz) |
| official | `18.7-alpine` | `21972f924ebc` | alpine 3.25.0 | 889 | 0 | 4C / 41H | 100.0 | [official--18.7-alpine__21972f924ebc.cdx.json.gz](./archive/official--18.7-alpine__21972f924ebc.cdx.json.gz) |
| official | `18.7` | `32f5fdbf4d27` | debian 13.8 | 8034 | 0 | 3C / 63H | 100.0 | [official--18.7__32f5fdbf4d27.cdx.json.gz](./archive/official--18.7__32f5fdbf4d27.cdx.json.gz) |
| official | `18.7-alpine` | `68e33adb18d9` | alpine 3.24.4 | 888 | 0 | 4C / 46H | 100.0 | [official--18.7-alpine__68e33adb18d9.cdx.json.gz](./archive/official--18.7-alpine__68e33adb18d9.cdx.json.gz) |
| official | `17.12-alpine` | `e80acae3f110` | alpine 3.24.4 | 870 | 0 | 4C / 59H | 100.0 | [official--17.12-alpine__e80acae3f110.cdx.json.gz](./archive/official--17.12-alpine__e80acae3f110.cdx.json.gz) |
| official | `17.11-alpine` | `4717f90960a2` | alpine 3.24.4 | 870 | 1 | 5C / 95H | 100.0 | [official--17.11-alpine__4717f90960a2.cdx.json.gz](./archive/official--17.11-alpine__4717f90960a2.cdx.json.gz) |
| official | `latest` | `3fb624f672a1` | debian 13.8 | 8085 | 0 | 3C / 63H | 100.0 | [official--latest__3fb624f672a1.cdx.json.gz](./archive/official--latest__3fb624f672a1.cdx.json.gz) |
| official | `17-alpine` | `e80acae3f110` | alpine 3.24.4 | 870 | 0 | 4C / 59H | 100.0 | [official--17-alpine__e80acae3f110.cdx.json.gz](./archive/official--17-alpine__e80acae3f110.cdx.json.gz) |
| official | `16-alpine` | `9d9e487c1bd6` | alpine 3.24.4 | 870 | 0 | 4C / 46H | 100.0 | [official--16-alpine__9d9e487c1bd6.cdx.json.gz](./archive/official--16-alpine__9d9e487c1bd6.cdx.json.gz) |
