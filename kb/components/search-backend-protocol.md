---
id: search-backend-protocol
title: SearchBackend Protocol
type: component
kind: protocol
path: pyrite/storage/backends/protocol.py
owner: core
dependencies: []
tags:
- core
- storage
- protocol
---

The pluggable index-layer abstraction. `SearchBackend` declares the contract used by index backends. It covers lifecycle, entry CRUD, listing and filtering, full-text and semantic search, graph traversal, tags, timeline, folder queries, and aggregate counts. The protocol currently declares 40 members; consult `pyrite/storage/backends/protocol.py` for the live contract rather than relying on a copied count.

## Key Methods

**Entry and listing**
- `upsert_entry()`, `delete_entry()`, `get_entry()`, `get_entries()` — write, remove and retrieve indexed entries.
- `list_entries()`, `count_entries()`, `get_distinct_types()` — list and count entries with supported filters.

**Search**
- `search()`, `search_by_tag()`, `search_by_date_range()`, `search_by_tag_prefix()` — keyword and metadata search.
- `search_semantic()`, `upsert_embedding()`, `delete_embedding()`, `embedding_stats()` — vector search and embedding management.

**Graph and relationships**
- `get_backlinks()`, `get_outlinks()`, `get_graph_data()` — graph traversal.
- `get_edge_endpoints()`, `get_edges_by_endpoint()`, `get_edges_between()`, `get_refs_from()`, `get_refs_to()` — relationship and reference queries.

**Other queries**
- `get_all_tags()`, `get_tags_as_dicts()`, `get_timeline()`, `list_entries_in_folder()`, `count_entries_in_folder()`, `get_global_counts()`.

## Implementors

- `BaseBackend` (`pyrite/storage/backends/base_backend.py`) provides shared ORM/SQL behavior used by the concrete backends.
- `SQLiteBackend` (`pyrite/storage/backends/sqlite_backend.py`) supplies SQLite-specific execution, link synchronization, FTS5 search and sqlite-vec embedding operations.
- `PostgresBackend` (`pyrite/storage/backends/postgres_backend.py`) supplies PostgreSQL-specific execution, link synchronization, tsvector search and pgvector embedding operations. Its schema is upgraded through the Alembic chain when `ensure_schema()` runs; it is still experimental and is not selected by the product configuration today.

## Consumers

- `PyriteDB` delegates index reads and writes through this protocol.
- Embedding services use its embedding methods to persist and search generated vectors.

## Related

- [[storage-layer]] — PyriteDB and the overall storage architecture
- [[document-manager]] — write-path coordinator that triggers index updates
