# Overseerr — Historical SBOM Archive

Request management and media discovery UI built for Plex, Sonarr, and Radarr.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/overseerr/](https://sbompulse.dev/apps/overseerr/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-09T18:55:49+00:00

## VEX Exclusions

Per-container VEX statements for `Overseerr` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/overseerr/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `4d026271272e` | alpine 3.23.3 | 4713 | 1 | 16C / 146H | 100.0 | [official--latest__4d026271272e.cdx.json.gz](./current/official--latest__4d026271272e.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

_No historical releases archived yet. Once more than 10 releases or superseded mutable tags accumulate, older SBOMs are automatically preserved here forever._
