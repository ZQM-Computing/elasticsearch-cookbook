# Elasticsearch Cookbook — single-node index and geospatial search patterns

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Elasticsearch cookbook** for single-node indices, mappings, and geo search. Patterns are drawn from the ZQM fleet's Elasticsearch 8.19.13 installs (single-node, 1g heap, xpack disabled) on Node-3 and Node-4 (as of Oct 2026; verify against the current fleet), where GeoNetwork proved index-level connectivity. It is intended for Engineers who run a local search index behind a catalog or API. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — four design-stage examples. CI validates shell syntax, JSON/NDJSON fixtures, bulk-response contracts, and search assertions; Elasticsearch 8.19.13 runtime behavior remains pending.

**What this repository is:** Elasticsearch patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Engineers who run a local search index behind a catalog or API.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Elasticsearch 8.19.13 (single-node)
- Java runtime as bundled
- Bash or PowerShell for the HTTP passes

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

The single-node example is explicitly design-only and disables Elasticsearch security. Its configuration is restricted to localhost and must never be exposed beyond a disposable development host. The repository's CI checks shell syntax, JSON/NDJSON/XML fixtures, and script contracts; it does not start Elasticsearch. Review [pattern 01](examples/01-single-node/README.md) and the security warning before any local experiment. Do not use the sample configuration as a production deployment or connect it to non-disposable data. No runtime quickstart is certified by this repository.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-single-node](examples/01-single-node/README.md) | Written; runtime pending | Single-node setup: heap, discovery, and security-disabled dev configuration |
| 02 | [02-index-mapping](examples/02-index-mapping/README.md) | Written; response assertions added | Creating indices and mappings, including geo_point fields |
| 03 | [03-search-queries](examples/03-search-queries/README.md) | Written; runtime pending | Search, filter, and aggregation queries |
| 04 | [04-geonetwork-pairing](examples/04-geonetwork-pairing/README.md) | Written; mapping confirmation pending | Pairing with GeoNetwork's gn-records, gn-features, and gn-searchlogs indices |

## Repository layout

```text
elasticsearch-cookbook/
├── examples/          # four design-stage patterns with runtime gates
├── tests/             # JSON/NDJSON and response-contract tests
└── .github/workflows/ # shell/fixture/contract CI
├── README.md
└── LICENSE
```

## Roadmap

- Run the disposable Elasticsearch 8.19.13 instance and verify health/version on the target host.
- Exercise index creation, repeatable bulk indexing, query counts, and geo_point mapping against that instance.
- Confirm the actual GeoNetwork 4.4.12 index names and UUID field mapping on Node-3/Node-4 before promoting the pairing example beyond design-stage.

## Validation

The workflow runs Bash syntax checks, parses JSON/NDJSON and XML fixtures, and executes Python fixture/script contract tests. It does not start Elasticsearch 8.19.13, verify cluster health, create indices, execute geo queries, or validate GeoNetwork's live mappings. The four patterns remain design-stage; exact runtime evidence is still required on a disposable instance. A passing workflow proves fixture and contract behavior only.

## Coordinate reference systems and spatial semantics

The repository documents geo_point mappings but does not establish a repository-wide CRS or validate any stored coordinates against source data. Elasticsearch geo_point values use latitude/longitude semantics; verify the field mapping and coordinate order at ingest, and do not interchange longitude-first GeoJSON arrays with latitude-first object fields without explicit conversion. Record source CRS, units, and transformation lineage outside the index mapping. Geographic coordinates are not projected linear units for distance/area engineering analysis.

## Data provenance and licensing

The current fixtures are synthetic contract inputs; they do not represent a real catalog or live GeoNetwork records. For real indexed documents, retain source/provider, license, retrieval time, record identifier, source CRS, and processing lineage. Repository code is MIT-licensed; Elasticsearch, plugins, GeoNetwork, and indexed datasets retain their own licenses and terms.

## Performance and operational limits

No runtime capacity or query benchmark is established. The single-node design has no replica placement or failover and expects yellow health with unassigned replicas. The documented 1 GiB heap is a fleet snapshot, not a sizing recommendation. No evidence currently establishes indexing throughput, shard sizing, geo-query latency, backup/restore, or multi-node behavior.

## Security

**Critical boundary:** pattern 01 sets `xpack.security.enabled=false` and is dev-only. Keep it bound to localhost on a disposable host; never expose it to a network or use it with sensitive data. Before any service deployment, enable and validate authentication, TLS, role-based access, network restrictions, backups, and audit controls. Keep credentials out of source, command history, and logs. Review indexed location fields for privacy and infrastructure sensitivity. CI does not test these controls.

## Relationships

- **Catalog integration target:** [GeoNetwork cookbook](https://github.com/ZQM-Computing/geonetwork-cookbook) describes a planned Elasticsearch index relationship; this pairing remains unverified.
- **Spatial database source:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) covers database-side spatial storage; no automatic ingestion path is provided here.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the cookbook series and is not a runtime dependency.

### More from this series

- [geonetwork-cookbook](https://github.com/ZQM-Computing/geonetwork-cookbook) — Spatial metadata catalogs, harvesting, and CSW search
- [pgstac-cookbook](https://github.com/ZQM-Computing/pgstac-cookbook) — STAC catalogs in PostGIS, stac-fastapi APIs, bulk ingest
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC catalog creation, item validation, search API, bulk ops

## Maintenance

Maintained independently by ZQM Computing. The documented target is Elasticsearch 8.19.13, single-node, with a 1 GiB heap in the fleet snapshot from October 2026. Recheck the exact configuration and version on the target host before use. Keep auth enablement and live GeoNetwork mappings as unresolved fleet decisions until separately validated.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Elasticsearch, plugins, and datasets retain their own terms.
