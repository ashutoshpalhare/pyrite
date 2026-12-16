---
id: sqlite-backend
title: SQLite Backend
type: component
kind: service
path: pyrite/storage/backends/sqlite_backend.py
owner: core
dependencies:
- pyrite.storage.backends.protocol
tags:
- core
- storage
---

Default zero-dependency storage backend implementing the SearchBackend contract against a local SQLite database. It uses FTS5 for full-text search and optional sqlite-vec for vector search.

## Implementation split

`SQLiteBackend` inherits shared ORM and SQL behavior from `BaseBackend` (`pyrite/storage/backends/base_backend.py`). Methods such as `upsert_entry`, `get_backlinks`, `get_outlinks`, and `get_graph_data` are implemented in that shared base class, not in this module.

This module supplies the SQLite-specific execution layer, diff-based link synchronization, FTS5 keyword search and sqlite-vec embedding operations. The `_sync_links` override is SQLite-specific; common entry, tag, source, block and edge-endpoint persistence is shared through `BaseBackend`.

## Consumers

- `PyriteDB` uses the backend through the `SearchBackend` protocol during DB-backed operations.

## Related

- [[search-backend-protocol]] — interface implemented by the concrete backend classes
- [[postgres-backend]] — alternative PostgreSQL backend
- [[storage-layer]] — overall persistence architecture
