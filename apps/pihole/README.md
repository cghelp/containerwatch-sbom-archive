# Pi-hole — Historical SBOM Archive

Network-wide ad blocking and local DNS sinkhole server.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/pihole/](https://sbompulse.dev/apps/pihole/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-31T13:39:46+00:00

## VEX Exclusions

Per-container VEX statements for `Pi-hole` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/pihole/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `3d4c14d39611` | alpine 3.25.1 | 1896 | 0 | 0C / 5H | 41.6 | [official--latest__3d4c14d39611.cdx.json.gz](./current/official--latest__3d4c14d39611.cdx.json.gz) |
| official | `2026.12.0` | `3d4c14d39611` | alpine 3.25.1 | 1896 | 0 | 0C / 5H | 41.6 | [official--2026.12.0__3d4c14d39611.cdx.json.gz](./current/official--2026.12.0__3d4c14d39611.cdx.json.gz) |
| official | `2026.11.0` | `52762e162016` | alpine 3.24.3 | 1882 | 0 | 2C / 41H | 100.0 | [official--2026.11.0__52762e162016.cdx.json.gz](./current/official--2026.11.0__52762e162016.cdx.json.gz) |
| official | `2026.10.1` | `1c7aba2fdaa0` | alpine 3.24.3 | 1893 | 0 | 2C / 57H | 100.0 | [official--2026.10.1__1c7aba2fdaa0.cdx.json.gz](./current/official--2026.10.1__1c7aba2fdaa0.cdx.json.gz) |
| official | `2026.10.0` | `d8d848307ffe` | alpine 3.24.2 | 1893 | 1 | 10C / 85H | 100.0 | [official--2026.10.0__d8d848307ffe.cdx.json.gz](./current/official--2026.10.0__d8d848307ffe.cdx.json.gz) |
| official | `2026.09.0` | `bd3fc82ee1b1` | alpine 3.24.1 | 1891 | 1 | 12C / 101H | 100.0 | [official--2026.09.0__bd3fc82ee1b1.cdx.json.gz](./current/official--2026.09.0__bd3fc82ee1b1.cdx.json.gz) |
| official | `2026.07.2` | `7c96327ecfb9` | alpine 3.24.1 | 1893 | 1 | 14C / 124H | 100.0 | [official--2026.07.2__7c96327ecfb9.cdx.json.gz](./current/official--2026.07.2__7c96327ecfb9.cdx.json.gz) |
| official | `2026.07.1` | `4ed398159568` | alpine 3.24.1 | 1893 | 1 | 14C / 124H | 100.0 | [official--2026.07.1__4ed398159568.cdx.json.gz](./current/official--2026.07.1__4ed398159568.cdx.json.gz) |
| official | `2026.07.0` | `06039fe9be1e` | alpine 3.24.1 | 1893 | 1 | 14C / 124H | 100.0 | [official--2026.07.0__06039fe9be1e.cdx.json.gz](./current/official--2026.07.0__06039fe9be1e.cdx.json.gz) |
| official | `2026.06.0` | `1969825bde76` | alpine 3.23.4 | 1890 | 1 | 22C / 143H | 100.0 | [official--2026.06.0__1969825bde76.cdx.json.gz](./current/official--2026.06.0__1969825bde76.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `2026.05.0` | `441d3146d6b4` | alpine 3.23.4 | 1892 | 1 | 23C / 146H | 100.0 | [official--2026.05.0__441d3146d6b4.cdx.json.gz](./archive/official--2026.05.0__441d3146d6b4.cdx.json.gz) |
| official | `2026.04.1` | `712b39f1fdb5` | alpine 3.23.4 | 1892 | 1 | 17C / 129H | 100.0 | [official--2026.04.1__712b39f1fdb5.cdx.json.gz](./archive/official--2026.04.1__712b39f1fdb5.cdx.json.gz) |
| official | `latest` | `52762e162016` | alpine 3.24.3 | 1882 | 0 | 2C / 41H | 100.0 | [official--latest__52762e162016.cdx.json.gz](./archive/official--latest__52762e162016.cdx.json.gz) |
