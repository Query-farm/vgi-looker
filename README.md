<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Looker Dashboards, Explores, Lineage and Usage in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-looker/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-looker/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-looker/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-looker?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/looker/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-looker</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Looker metadata and usage as SQL, read-only, through the
[Looker API 4.0](https://cloud.google.com/looker/docs/reference/looker-api/latest). Works
with Looker (Google Cloud core) and original (self-hosted or Looker-hosted) instances:
inventory dashboards, tiles and Looks; audit users, roles and connections; trace explores
back to warehouse tables; review schedules and alerts; and measure adoption and query
performance from [System Activity](https://cloud.google.com/looker/docs/system-activity-pages).

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/looker/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'looker' AS looker (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-looker'
);

-- The dashboards columns (binds only; create a looker secret and drop LIMIT
-- 0 for rows)
SELECT tool, id, title, folder_path, owner, view_count, url
FROM looker.main.dashboards
LIMIT 0;

-- The query_history columns (binds only; create a looker secret and drop
-- LIMIT 0 for rows)
SELECT created_at, runtime_seconds, status, source, explore
FROM looker.main.query_history
LIMIT 0;

-- Profile every column of Look 42 (min, max, distinct and null counts)
SUMMARIZE SELECT * FROM looker.main.run_look('42', row_limit := 100);
```

## Documentation

- **[Orchard: Query Looker Dashboards, Explores, Lineage and Usage](https://query.farm/products/orchard/connectors/looker/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/looker/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (filter escaping, windows, masking, typing, login/retry)
make test-sql                  # test/sql/looker.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
