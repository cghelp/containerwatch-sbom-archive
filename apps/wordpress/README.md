# WordPress — Historical SBOM Archive

Popular open-source CMS and blogging platform.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/wordpress/](https://sbompulse.dev/apps/wordpress/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-01T13:54:10+00:00

## VEX Exclusions

Per-container VEX statements for `WordPress` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/wordpress/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `71ccb7bfefe5` | debian 13.8 | 10717 | 0 | 3C / 51H | 100.0 | [official--latest__71ccb7bfefe5.cdx.json.gz](./current/official--latest__71ccb7bfefe5.cdx.json.gz) |
| official | `fpm-alpine` | `6b6b4cee0394` | alpine 3.25.1 | 1632 | 0 | 1C / 11H | 100.0 | [official--fpm-alpine__6b6b4cee0394.cdx.json.gz](./current/official--fpm-alpine__6b6b4cee0394.cdx.json.gz) |
| official | `7.2.0` | `71ccb7bfefe5` | debian 13.8 | 10717 | 0 | 3C / 51H | 100.0 | [official--7.2.0__71ccb7bfefe5.cdx.json.gz](./current/official--7.2.0__71ccb7bfefe5.cdx.json.gz) |
| official | `7.1.5` | `c0e9307f299d` | debian 13.8 | 10719 | 0 | 10C / 68H | 100.0 | [official--7.1.5__c0e9307f299d.cdx.json.gz](./current/official--7.1.5__c0e9307f299d.cdx.json.gz) |
| official | `7.1.4` | `e119cb71b436` | debian 13.7 | 10719 | 0 | 15C / 81H | 100.0 | [official--7.1.4__e119cb71b436.cdx.json.gz](./current/official--7.1.4__e119cb71b436.cdx.json.gz) |
| official | `7.1.3` | `6d8749264938` | debian 13.7 | 10719 | 0 | 15C / 102H | 100.0 | [official--7.1.3__6d8749264938.cdx.json.gz](./current/official--7.1.3__6d8749264938.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `7.2.0` | `b7e75a20416c` | debian 13.8 | 10721 | 0 | 19C / 103H | 100.0 | [official--7.2.0__b7e75a20416c.cdx.json.gz](./archive/official--7.2.0__b7e75a20416c.cdx.json.gz) |
| official | `latest` | `c0e9307f299d` | debian 13.8 | 10719 | 0 | 10C / 68H | 100.0 | [official--latest__c0e9307f299d.cdx.json.gz](./archive/official--latest__c0e9307f299d.cdx.json.gz) |
| official | `latest` | `b7e75a20416c` | debian 13.8 | 10721 | 0 | 19C / 103H | 100.0 | [official--latest__b7e75a20416c.cdx.json.gz](./archive/official--latest__b7e75a20416c.cdx.json.gz) |
| official | `fpm-alpine` | `684f14459d73` | alpine 3.25.0 | 1632 | 0 | 6C / 20H | 100.0 | [official--fpm-alpine__684f14459d73.cdx.json.gz](./archive/official--fpm-alpine__684f14459d73.cdx.json.gz) |
| official | `fpm-alpine` | `3f8868e9567c` | alpine 3.25.0 | 1630 | 0 | 1C / 14H | 100.0 | [official--fpm-alpine__3f8868e9567c.cdx.json.gz](./archive/official--fpm-alpine__3f8868e9567c.cdx.json.gz) |
| official | `fpm-alpine` | `80d188cafbbd` | alpine 3.24.4 | 1628 | 0 | 1C / 15H | 100.0 | [official--fpm-alpine__80d188cafbbd.cdx.json.gz](./archive/official--fpm-alpine__80d188cafbbd.cdx.json.gz) |
