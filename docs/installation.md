# Installation and runtime prerequisites

## Current scope and safety boundary

All four patterns remain design-stage. The README describes Elasticsearch 8.19.13 single-node, but no runtime quickstart is certified and the repository does not start Elasticsearch in CI.

The sample configuration disables Elasticsearch security. It is for an isolated, disposable development environment only. Never expose it to a LAN, public interface, shared host, or non-disposable data. Prefer security-enabled defaults for any real deployment.

## Prerequisites

- Docker Engine and Docker Compose plugin **only if** using a containerized disposable experiment; the repository currently provides no verified Compose deployment.
- Elasticsearch 8.19.13 is the documented target version; verify the exact image/tag and publisher provenance before use.
- Bash or PowerShell and an HTTP client such as `curl`.
- Sufficient memory and disk for the selected Elasticsearch distribution; no production capacity baseline is established here.

For a local package installation, use the official [Elasticsearch installation documentation](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/install-elasticsearch.html) for the exact OS and release. Do not combine package artifacts from different Elasticsearch versions. Verify the installed version and service health using the release's documented method before testing.

## Local-only API verification

When an Elasticsearch instance has been independently provisioned and confirmed to bind only to loopback, verify its endpoint without sending real data:

```bash
curl --fail --silent --show-error http://127.0.0.1:9200/
curl --fail --silent --show-error http://127.0.0.1:9200/_cluster/health
```

These commands are checks only; they do not install or configure Elasticsearch. If security is enabled, use the configured authentication and HTTPS endpoint rather than disabling security to make the commands work.

## Validation gate

Before claiming a runnable cookbook path, add an exact-version disposable deployment definition, verify cluster health/version, run the fixture index and geo-query tests, and document removal of only that disposable instance and its data.

**Status: vendor installation reference and safety checks documented; no repository quickstart or runtime validation.**
