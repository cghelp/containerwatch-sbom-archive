# Open WebUI — Historical SBOM Archive

Extensible self-hosted web interface for Ollama and OpenAI-compatible models.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/open-webui/](https://sbompulse.dev/apps/open-webui/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-21T13:00:38+00:00

## VEX Exclusions

Per-container VEX statements for `Open WebUI` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/open-webui/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `main` | `5b3466d1311a` | debian 13.8 | 11091 | 1 | 14C / 168H | 100.0 | [official--main__5b3466d1311a.cdx.json.gz](./current/official--main__5b3466d1311a.cdx.json.gz) |
| official | `v0.1.125` | `b1e7dcf09910` | debian 12.5 | 6006 | 4 | 75C / 483H | 100.0 | [official--v0.1.125__b1e7dcf09910.cdx.json.gz](./current/official--v0.1.125__b1e7dcf09910.cdx.json.gz) |
| official | `v0.1.124` | `9446723d934b` | debian 12.5 | 5952 | 4 | 74C / 472H | 100.0 | [official--v0.1.124__9446723d934b.cdx.json.gz](./current/official--v0.1.124__9446723d934b.cdx.json.gz) |
| official | `v0.1.123` | `3bea88219347` | debian 12.5 | 5952 | 4 | 74C / 473H | 100.0 | [official--v0.1.123__3bea88219347.cdx.json.gz](./current/official--v0.1.123__3bea88219347.cdx.json.gz) |
| official | `v0.1.122` | `b3f6bbaf0687` | debian 12.5 | 5944 | 4 | 74C / 473H | 100.0 | [official--v0.1.122__b3f6bbaf0687.cdx.json.gz](./current/official--v0.1.122__b3f6bbaf0687.cdx.json.gz) |
| official | `v0.1.121` | `c486eaba03fe` | debian 12.5 | 5936 | 4 | 73C / 473H | 100.0 | [official--v0.1.121__c486eaba03fe.cdx.json.gz](./current/official--v0.1.121__c486eaba03fe.cdx.json.gz) |
| official | `v0.1.120` | `81f12edeaee2` | debian 12.5 | 5904 | 4 | 73C / 469H | 100.0 | [official--v0.1.120__81f12edeaee2.cdx.json.gz](./current/official--v0.1.120__81f12edeaee2.cdx.json.gz) |
| official | `v0.1.119` | `4e45a4ebd4a3` | debian 12.5 | 5904 | 4 | 73C / 469H | 100.0 | [official--v0.1.119__4e45a4ebd4a3.cdx.json.gz](./current/official--v0.1.119__4e45a4ebd4a3.cdx.json.gz) |
| official | `v0.1.118` | `876d951acab4` | debian 12.5 | 5902 | 4 | 72C / 470H | 100.0 | [official--v0.1.118__876d951acab4.cdx.json.gz](./current/official--v0.1.118__876d951acab4.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `main` | `db2eb3f650c0` | debian 13.8 | 11205 | 1 | 17C / 188H | 100.0 | [official--main__db2eb3f650c0.cdx.json.gz](./archive/official--main__db2eb3f650c0.cdx.json.gz) |
| official | `main` | `1d4d711911cc` | debian 13.8 | 11519 | 1 | 19C / 201H | 100.0 | [official--main__1d4d711911cc.cdx.json.gz](./archive/official--main__1d4d711911cc.cdx.json.gz) |
| official | `main` | `9c431e0029ce` | debian 13.8 | 11091 | 1 | 17C / 178H | 100.0 | [official--main__9c431e0029ce.cdx.json.gz](./archive/official--main__9c431e0029ce.cdx.json.gz) |
| official | `main` | `801b91f9bf99` | debian 13.8 | 11091 | 1 | 14C / 168H | 100.0 | [official--main__801b91f9bf99.cdx.json.gz](./archive/official--main__801b91f9bf99.cdx.json.gz) |
