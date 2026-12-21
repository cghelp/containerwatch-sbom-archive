# Neo4j — Historical SBOM Archive

Native graph database engine for connected data and Cypher queries.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/neo4j/](https://sbompulse.dev/apps/neo4j/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-21T13:00:38+00:00

## VEX Exclusions

Per-container VEX statements for `Neo4j` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/neo4j/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `08194cba6e08` | debian 13.8 | 5644 | 0 | 2C / 18H | 100.0 | [official--latest__08194cba6e08.cdx.json.gz](./current/official--latest__08194cba6e08.cdx.json.gz) |
| official | `5` | `5b29b1fbda62` | debian 13.8 | 5565 | 0 | 2C / 18H | 100.0 | [official--5__5b29b1fbda62.cdx.json.gz](./current/official--5__5b29b1fbda62.cdx.json.gz) |
| official | `5.26.35` | `5b29b1fbda62` | debian 13.8 | 5565 | 0 | 2C / 18H | 100.0 | [official--5.26.35__5b29b1fbda62.cdx.json.gz](./current/official--5.26.35__5b29b1fbda62.cdx.json.gz) |
| official | `5.26.34` | `4285d3492265` | debian 13.8 | 5565 | 0 | 2C / 22H | 100.0 | [official--5.26.34__4285d3492265.cdx.json.gz](./current/official--5.26.34__4285d3492265.cdx.json.gz) |
| official | `5.26.33` | `3cbb98bbdc5d` | debian 13.7 | 5563 | 0 | 2C / 26H | 100.0 | [official--5.26.33__3cbb98bbdc5d.cdx.json.gz](./current/official--5.26.33__3cbb98bbdc5d.cdx.json.gz) |
| official | `5.26.32` | `544e5f3f1e92` | debian 13.7 | 5563 | 0 | 2C / 33H | 100.0 | [official--5.26.32__544e5f3f1e92.cdx.json.gz](./current/official--5.26.32__544e5f3f1e92.cdx.json.gz) |
| official | `5.26.31` | `f66ce7f38d68` | debian 13.7 | 5565 | 0 | 2C / 36H | 100.0 | [official--5.26.31__f66ce7f38d68.cdx.json.gz](./current/official--5.26.31__f66ce7f38d68.cdx.json.gz) |
| official | `5.26.30` | `3119115b370b` | debian 13.7 | 5563 | 0 | 2C / 38H | 100.0 | [official--5.26.30__3119115b370b.cdx.json.gz](./current/official--5.26.30__3119115b370b.cdx.json.gz) |
| official | `5.26.29` | `f0d31a1add53` | debian 13.6 | 5553 | 0 | 8C / 52H | 100.0 | [official--5.26.29__f0d31a1add53.cdx.json.gz](./current/official--5.26.29__f0d31a1add53.cdx.json.gz) |
| official | `5.26.28` | `77a7a788aa33` | debian 13.6 | 5557 | 0 | 8C / 62H | 100.0 | [official--5.26.28__77a7a788aa33.cdx.json.gz](./current/official--5.26.28__77a7a788aa33.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `5.26.35` | `56fba9f0bce6` | debian 13.8 | 5565 | 0 | 2C / 19H | 100.0 | [official--5.26.35__56fba9f0bce6.cdx.json.gz](./archive/official--5.26.35__56fba9f0bce6.cdx.json.gz) |
| official | `5.26.27` | `41f6fec4080d` | debian 13.5 | 5557 | 0 | 8C / 64H | 100.0 | [official--5.26.27__41f6fec4080d.cdx.json.gz](./archive/official--5.26.27__41f6fec4080d.cdx.json.gz) |
| official | `latest` | `1d3f7f7ac5e7` | debian 13.8 | 5644 | 0 | 2C / 19H | 100.0 | [official--latest__1d3f7f7ac5e7.cdx.json.gz](./archive/official--latest__1d3f7f7ac5e7.cdx.json.gz) |
| official | `5` | `56fba9f0bce6` | debian 13.8 | 5565 | 0 | 2C / 19H | 100.0 | [official--5__56fba9f0bce6.cdx.json.gz](./archive/official--5__56fba9f0bce6.cdx.json.gz) |
