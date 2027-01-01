# Nextcloud — Historical SBOM Archive

Self-hosted productivity platform, file sync, calendar, and collaboration suite.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/nextcloud/](https://sbompulse.dev/apps/nextcloud/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-01T13:54:10+00:00

## VEX Exclusions

Per-container VEX statements for `Nextcloud` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/nextcloud/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `83198f896396` | debian 13.8 | 11362 | 0 | 7C / 64H | 100.0 | [official--latest__83198f896396.cdx.json.gz](./current/official--latest__83198f896396.cdx.json.gz) |
| official | `stable-apache` | `83198f896396` | debian 13.8 | 11362 | 0 | 7C / 64H | 100.0 | [official--stable-apache__83198f896396.cdx.json.gz](./current/official--stable-apache__83198f896396.cdx.json.gz) |
| alpine | `stable-fpm-alpine` | `6a9e483b11f4` | alpine 3.25.1 | 1858 | 0 | 3C / 11H | 100.0 | [alpine--stable-fpm-alpine__6a9e483b11f4.cdx.json.gz](./current/alpine--stable-fpm-alpine__6a9e483b11f4.cdx.json.gz) |
| alpine | `fpm-alpine` | `6a9e483b11f4` | alpine 3.25.1 | 1858 | 0 | 3C / 11H | 100.0 | [alpine--fpm-alpine__6a9e483b11f4.cdx.json.gz](./current/alpine--fpm-alpine__6a9e483b11f4.cdx.json.gz) |
| official | `35.0.4-apache` | `83198f896396` | debian 13.8 | 11362 | 0 | 7C / 64H | 100.0 | [official--35.0.4-apache__83198f896396.cdx.json.gz](./current/official--35.0.4-apache__83198f896396.cdx.json.gz) |
| alpine | `35.0.4-fpm-alpine` | `6a9e483b11f4` | alpine 3.25.1 | 1858 | 0 | 3C / 11H | 100.0 | [alpine--35.0.4-fpm-alpine__6a9e483b11f4.cdx.json.gz](./current/alpine--35.0.4-fpm-alpine__6a9e483b11f4.cdx.json.gz) |
| official | `35.0.3-apache` | `a46ea519c0e1` | debian 13.8 | 11364 | 0 | 14C / 80H | 100.0 | [official--35.0.3-apache__a46ea519c0e1.cdx.json.gz](./current/official--35.0.3-apache__a46ea519c0e1.cdx.json.gz) |
| alpine | `35.0.3-fpm-alpine` | `6243a295dc19` | alpine 3.24.4 | 1851 | 0 | 9C / 48H | 100.0 | [alpine--35.0.3-fpm-alpine__6243a295dc19.cdx.json.gz](./current/alpine--35.0.3-fpm-alpine__6243a295dc19.cdx.json.gz) |
| official | `35.0.2-apache` | `3139d734aa87` | debian 13.7 | 11364 | 0 | 23C / 144H | 100.0 | [official--35.0.2-apache__3139d734aa87.cdx.json.gz](./current/official--35.0.2-apache__3139d734aa87.cdx.json.gz) |
| alpine | `35.0.2-fpm-alpine` | `c62a2489d9e8` | alpine 3.24.4 | 1851 | 0 | 17C / 96H | 100.0 | [alpine--35.0.2-fpm-alpine__c62a2489d9e8.cdx.json.gz](./current/alpine--35.0.2-fpm-alpine__c62a2489d9e8.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `35.0.4-apache` | `b36d9b6662ca` | debian 13.8 | 11362 | 0 | 7C / 65H | 100.0 | [official--35.0.4-apache__b36d9b6662ca.cdx.json.gz](./archive/official--35.0.4-apache__b36d9b6662ca.cdx.json.gz) |
| alpine | `35.0.4-fpm-alpine` | `b6facf6262fd` | alpine 3.25.1 | 1858 | 0 | 8C / 13H | 100.0 | [alpine--35.0.4-fpm-alpine__b6facf6262fd.cdx.json.gz](./archive/alpine--35.0.4-fpm-alpine__b6facf6262fd.cdx.json.gz) |
| official | `35.0.4-apache` | `8f6f90db7785` | debian 13.8 | 11366 | 0 | 23C / 117H | 100.0 | [official--35.0.4-apache__8f6f90db7785.cdx.json.gz](./archive/official--35.0.4-apache__8f6f90db7785.cdx.json.gz) |
| alpine | `35.0.4-fpm-alpine` | `d499e05fdd95` | alpine 3.25.0 | 1858 | 0 | 8C / 19H | 100.0 | [alpine--35.0.4-fpm-alpine__d499e05fdd95.cdx.json.gz](./archive/alpine--35.0.4-fpm-alpine__d499e05fdd95.cdx.json.gz) |
| official | `35.0.1-apache` | `8cfe6765cdfe` | debian 13.7 | 11366 | 3 | 28C / 188H | 100.0 | [official--35.0.1-apache__8cfe6765cdfe.cdx.json.gz](./archive/official--35.0.1-apache__8cfe6765cdfe.cdx.json.gz) |
| alpine | `35.0.1-fpm-alpine` | `f77b02a52251` | alpine 3.24.2 | 1872 | 3 | 29C / 129H | 100.0 | [alpine--35.0.1-fpm-alpine__f77b02a52251.cdx.json.gz](./archive/alpine--35.0.1-fpm-alpine__f77b02a52251.cdx.json.gz) |
| official | `35.0.0-apache` | `e594a5d68fa3` | debian 13.7 | 11366 | 3 | 33C / 218H | 100.0 | [official--35.0.0-apache__e594a5d68fa3.cdx.json.gz](./archive/official--35.0.0-apache__e594a5d68fa3.cdx.json.gz) |
| alpine | `35.0.0-fpm-alpine` | `33f8addb50e4` | alpine 3.24.2 | 1872 | 3 | 29C / 132H | 100.0 | [alpine--35.0.0-fpm-alpine__33f8addb50e4.cdx.json.gz](./archive/alpine--35.0.0-fpm-alpine__33f8addb50e4.cdx.json.gz) |
| official | `34.0.7-apache` | `e9e1548eef5c` | debian 13.8 | 11355 | 0 | 7C / 64H | 100.0 | [official--34.0.7-apache__e9e1548eef5c.cdx.json.gz](./archive/official--34.0.7-apache__e9e1548eef5c.cdx.json.gz) |
| official | `34.0.7-apache` | `d73dcdc1d791` | debian 13.8 | 11355 | 0 | 7C / 65H | 100.0 | [official--34.0.7-apache__d73dcdc1d791.cdx.json.gz](./archive/official--34.0.7-apache__d73dcdc1d791.cdx.json.gz) |
| alpine | `34.0.7-fpm-alpine` | `27afd89bd8ab` | alpine 3.25.1 | 1851 | 0 | 3C / 11H | 100.0 | [alpine--34.0.7-fpm-alpine__27afd89bd8ab.cdx.json.gz](./archive/alpine--34.0.7-fpm-alpine__27afd89bd8ab.cdx.json.gz) |
| alpine | `34.0.7-fpm-alpine` | `2855940653e1` | alpine 3.25.1 | 1851 | 0 | 8C / 13H | 100.0 | [alpine--34.0.7-fpm-alpine__2855940653e1.cdx.json.gz](./archive/alpine--34.0.7-fpm-alpine__2855940653e1.cdx.json.gz) |
| official | `34.0.7-apache` | `cedacad1e138` | debian 13.8 | 11359 | 0 | 23C / 117H | 100.0 | [official--34.0.7-apache__cedacad1e138.cdx.json.gz](./archive/official--34.0.7-apache__cedacad1e138.cdx.json.gz) |
| alpine | `34.0.7-fpm-alpine` | `c6c611f0e604` | alpine 3.25.0 | 1851 | 0 | 8C / 19H | 100.0 | [alpine--34.0.7-fpm-alpine__c6c611f0e604.cdx.json.gz](./archive/alpine--34.0.7-fpm-alpine__c6c611f0e604.cdx.json.gz) |
| official | `34.0.6-apache` | `c384979ba712` | debian 13.8 | 11357 | 0 | 14C / 80H | 100.0 | [official--34.0.6-apache__c384979ba712.cdx.json.gz](./archive/official--34.0.6-apache__c384979ba712.cdx.json.gz) |
| alpine | `34.0.6-fpm-alpine` | `476c0cc11e7f` | alpine 3.24.4 | 1844 | 0 | 9C / 48H | 100.0 | [alpine--34.0.6-fpm-alpine__476c0cc11e7f.cdx.json.gz](./archive/alpine--34.0.6-fpm-alpine__476c0cc11e7f.cdx.json.gz) |
| official | `34.0.5-apache` | `3447e26fc888` | debian 13.7 | 11357 | 0 | 23C / 144H | 100.0 | [official--34.0.5-apache__3447e26fc888.cdx.json.gz](./archive/official--34.0.5-apache__3447e26fc888.cdx.json.gz) |
| alpine | `34.0.5-fpm-alpine` | `b63d8b087e59` | alpine 3.24.4 | 1844 | 0 | 17C / 96H | 100.0 | [alpine--34.0.5-fpm-alpine__b63d8b087e59.cdx.json.gz](./archive/alpine--34.0.5-fpm-alpine__b63d8b087e59.cdx.json.gz) |
| official | `34.0.4-apache` | `1d154af14e2e` | debian 13.7 | 11359 | 3 | 28C / 188H | 100.0 | [official--34.0.4-apache__1d154af14e2e.cdx.json.gz](./archive/official--34.0.4-apache__1d154af14e2e.cdx.json.gz) |
| alpine | `34.0.4-fpm-alpine` | `a6a2089e2454` | alpine 3.24.2 | 1865 | 3 | 29C / 129H | 100.0 | [alpine--34.0.4-fpm-alpine__a6a2089e2454.cdx.json.gz](./archive/alpine--34.0.4-fpm-alpine__a6a2089e2454.cdx.json.gz) |
| official | `34.0.3-apache` | `6db41df8956d` | debian 13.6 | 11349 | 3 | 43C / 249H | 100.0 | [official--34.0.3-apache__6db41df8956d.cdx.json.gz](./archive/official--34.0.3-apache__6db41df8956d.cdx.json.gz) |
| alpine | `34.0.3-fpm-alpine` | `e3801a14aed5` | alpine 3.24.1 | 1863 | 3 | 27C / 114H | 100.0 | [alpine--34.0.3-fpm-alpine__e3801a14aed5.cdx.json.gz](./archive/alpine--34.0.3-fpm-alpine__e3801a14aed5.cdx.json.gz) |
| official | `34.0.2-apache` | `32466d0c4e54` | debian 13.6 | 11349 | 3 | 45C / 287H | 100.0 | [official--34.0.2-apache__32466d0c4e54.cdx.json.gz](./archive/official--34.0.2-apache__32466d0c4e54.cdx.json.gz) |
| alpine | `34.0.2-fpm-alpine` | `7e26058ebeb2` | alpine 3.24.1 | 1859 | 3 | 32C / 153H | 100.0 | [alpine--34.0.2-fpm-alpine__7e26058ebeb2.cdx.json.gz](./archive/alpine--34.0.2-fpm-alpine__7e26058ebeb2.cdx.json.gz) |
| official | `stable-apache` | `c384979ba712` | debian 13.8 | 11357 | 0 | 14C / 80H | 100.0 | [official--stable-apache__c384979ba712.cdx.json.gz](./archive/official--stable-apache__c384979ba712.cdx.json.gz) |
| official | `latest` | `a46ea519c0e1` | debian 13.8 | 11364 | 0 | 14C / 80H | 100.0 | [official--latest__a46ea519c0e1.cdx.json.gz](./archive/official--latest__a46ea519c0e1.cdx.json.gz) |
| official | `stable-apache` | `b36d9b6662ca` | debian 13.8 | 11362 | 0 | 7C / 65H | 100.0 | [official--stable-apache__b36d9b6662ca.cdx.json.gz](./archive/official--stable-apache__b36d9b6662ca.cdx.json.gz) |
| official | `latest` | `b36d9b6662ca` | debian 13.8 | 11362 | 0 | 7C / 65H | 100.0 | [official--latest__b36d9b6662ca.cdx.json.gz](./archive/official--latest__b36d9b6662ca.cdx.json.gz) |
| alpine | `stable-fpm-alpine` | `476c0cc11e7f` | alpine 3.24.4 | 1844 | 0 | 9C / 48H | 100.0 | [alpine--stable-fpm-alpine__476c0cc11e7f.cdx.json.gz](./archive/alpine--stable-fpm-alpine__476c0cc11e7f.cdx.json.gz) |
| alpine | `fpm-alpine` | `6243a295dc19` | alpine 3.24.4 | 1851 | 0 | 9C / 48H | 100.0 | [alpine--fpm-alpine__6243a295dc19.cdx.json.gz](./archive/alpine--fpm-alpine__6243a295dc19.cdx.json.gz) |
| alpine | `stable-fpm-alpine` | `b6facf6262fd` | alpine 3.25.1 | 1858 | 0 | 8C / 13H | 100.0 | [alpine--stable-fpm-alpine__b6facf6262fd.cdx.json.gz](./archive/alpine--stable-fpm-alpine__b6facf6262fd.cdx.json.gz) |
| official | `stable-apache` | `8f6f90db7785` | debian 13.8 | 11366 | 0 | 23C / 117H | 100.0 | [official--stable-apache__8f6f90db7785.cdx.json.gz](./archive/official--stable-apache__8f6f90db7785.cdx.json.gz) |
| official | `latest` | `8f6f90db7785` | debian 13.8 | 11366 | 0 | 23C / 117H | 100.0 | [official--latest__8f6f90db7785.cdx.json.gz](./archive/official--latest__8f6f90db7785.cdx.json.gz) |
| alpine | `fpm-alpine` | `b6facf6262fd` | alpine 3.25.1 | 1858 | 0 | 8C / 13H | 100.0 | [alpine--fpm-alpine__b6facf6262fd.cdx.json.gz](./archive/alpine--fpm-alpine__b6facf6262fd.cdx.json.gz) |
| alpine | `stable-fpm-alpine` | `d499e05fdd95` | alpine 3.25.0 | 1858 | 0 | 8C / 19H | 100.0 | [alpine--stable-fpm-alpine__d499e05fdd95.cdx.json.gz](./archive/alpine--stable-fpm-alpine__d499e05fdd95.cdx.json.gz) |
| alpine | `fpm-alpine` | `d499e05fdd95` | alpine 3.25.0 | 1858 | 0 | 8C / 19H | 100.0 | [alpine--fpm-alpine__d499e05fdd95.cdx.json.gz](./archive/alpine--fpm-alpine__d499e05fdd95.cdx.json.gz) |
