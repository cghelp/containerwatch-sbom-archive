# Debian Slim — Historical SBOM Archive

Official Debian Slim Linux base images for production containers.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/debian/](https://sbompulse.dev/apps/debian/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-25T12:30:41+00:00

## VEX Exclusions

Per-container VEX statements for `Debian Slim` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/debian/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| slim | `trixie-20261123-slim` | `ab3b3c8c5159` | debian 13.8 | 2514 | 0 | 0C / 21H | 100.0 | [slim--trixie-20261123-slim__ab3b3c8c5159.cdx.json.gz](./current/slim--trixie-20261123-slim__ab3b3c8c5159.cdx.json.gz) |
| slim | `trixie-20260824-slim` | `abc9cb88a558` | debian 13.6 | 2505 | 0 | 5C / 33H | 100.0 | [slim--trixie-20260824-slim__abc9cb88a558.cdx.json.gz](./current/slim--trixie-20260824-slim__abc9cb88a558.cdx.json.gz) |
| slim | `trixie-20261005-slim` | `918311b7b6c4` | debian 13.7 | 2514 | 0 | 0C / 23H | 100.0 | [slim--trixie-20261005-slim__918311b7b6c4.cdx.json.gz](./current/slim--trixie-20261005-slim__918311b7b6c4.cdx.json.gz) |
| slim | `trixie-20260918-slim` | `7792b1f7702a` | debian 13.7 | 2514 | 0 | 0C / 25H | 100.0 | [slim--trixie-20260918-slim__7792b1f7702a.cdx.json.gz](./current/slim--trixie-20260918-slim__7792b1f7702a.cdx.json.gz) |
| slim | `trixie-20261104-slim` | `7378260c0a09` | debian 13.7 | 2514 | 0 | 0C / 22H | 100.0 | [slim--trixie-20261104-slim__7378260c0a09.cdx.json.gz](./current/slim--trixie-20261104-slim__7378260c0a09.cdx.json.gz) |
| slim | `trixie-20261020-slim` | `4876fdea29ca` | debian 13.7 | 2514 | 0 | 0C / 23H | 100.0 | [slim--trixie-20261020-slim__4876fdea29ca.cdx.json.gz](./current/slim--trixie-20261020-slim__4876fdea29ca.cdx.json.gz) |
| slim | `trixie-20260803-slim` | `38a76d016687` | debian 13.6 | 2505 | 0 | 5C / 33H | 100.0 | [slim--trixie-20260803-slim__38a76d016687.cdx.json.gz](./current/slim--trixie-20260803-slim__38a76d016687.cdx.json.gz) |
| slim | `trixie-20261027-slim` | `1e1a22175fbf` | debian 13.7 | 2514 | 0 | 0C / 23H | 100.0 | [slim--trixie-20261027-slim__1e1a22175fbf.cdx.json.gz](./current/slim--trixie-20261027-slim__1e1a22175fbf.cdx.json.gz) |
| slim | `stable-slim` | `23d55159e10b` | debian 13.8 | 2514 | 0 | 0C / 15H | 100.0 | [slim--stable-slim__23d55159e10b.cdx.json.gz](./current/slim--stable-slim__23d55159e10b.cdx.json.gz) |
| slim | `trixie-slim` | `110eb7328fd5` | debian 13.8 | 2514 | 0 | 0C / 15H | 100.0 | [slim--trixie-slim__110eb7328fd5.cdx.json.gz](./current/slim--trixie-slim__110eb7328fd5.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| slim | `trixie-slim` | `ab3b3c8c5159` | debian 13.8 | 2514 | 0 | 0C / 21H | 100.0 | [slim--trixie-slim__ab3b3c8c5159.cdx.json.gz](./archive/slim--trixie-slim__ab3b3c8c5159.cdx.json.gz) |
| slim | `trixie-20261218-slim` | `110eb7328fd5` | debian 13.8 | 2514 | 0 | 0C / 15H | 100.0 | [slim--trixie-20261218-slim__110eb7328fd5.cdx.json.gz](./archive/slim--trixie-20261218-slim__110eb7328fd5.cdx.json.gz) |
| slim | `stable-slim` | `97df7a62b823` | debian 13.8 | 2514 | 0 | 0C / 21H | 100.0 | [slim--stable-slim__97df7a62b823.cdx.json.gz](./archive/slim--stable-slim__97df7a62b823.cdx.json.gz) |
| slim | `bookworm-slim` | `311f7a192fd9` | debian 12.15 | 3076 | 0 | 0C / 12H | 100.0 | [slim--bookworm-slim__311f7a192fd9.cdx.json.gz](./archive/slim--bookworm-slim__311f7a192fd9.cdx.json.gz) |
