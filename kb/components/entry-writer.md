---
id: entry-writer
title: Entry Writer
type: component
tags:
- core
- storage
importance: 5
kind: module
path: pyrite/storage/entry_writer.py
owner: core
---

The only module that publishes an entry file's bytes. It does not decide what the bytes are ([[file-operations]] does); it decides how they reach disk without losing a concurrent change. Every write is rooted in the KB and goes through `KBFiles`, which refuses paths outside the root and unsafe links.

The invariants it keeps are [[adr-0042]] decisions 10, 12 and 13: optimistic writes compare against the bytes the change was based on; every entry-file write uses the common path; creates refuse an existing target. A KB outside git is written without a momentary git lock and reports `locked: false`.

## Public functions

- `create_entry_text(path, text, *, root)` — write a new entry file; refuses an existing target.
- `publish_entry_text(path, text, *, expect, root, lock_timeout=LOCK_TIMEOUT)` — replace an existing file only if it still holds the expected bytes; otherwise raises `FileChanged`.
- `move_entry_text(src, expect, dst, text, *, root, lock_timeout=LOCK_TIMEOUT)` — publish at a new path and remove the unchanged source as one operation.
- `entry_file_state(path, *, root)` and `remove_entry_files(expected, *, root, lock_timeout=LOCK_TIMEOUT)` — inspect and conditionally remove entry-file names.
- `updated_at_stamp(old, raw=None)` and `raw_scalar(yaml_text, key)` — preserve the spelling of timestamp values while updating them.
- `FileChanged` — re-exported from `pyrite/utils/atomic_write.py`.

The module also exports `entry_file_state` and `remove_entry_files`; see its `__all__`.

## Who calls it

- `KBService` uses `publish_entry_text` for updates and `create_entry_text` for creates.
- `KBRepository` uses the writer for repository saves and renames.
- `SchemaService` and software-kb migrations use the common entry-file write path.
- `ids pin` writes through `KBFiles.write_bytes` with the same expected-bytes compare; it is not an outstanding exception in `ENTRY_FILE_WRITERS_NOT_YET_CONVERTED`, which is empty.

## Related

- [[file-operations]] — computes the text this module publishes
- [[kb-repository]], [[kb-service]], [[document-manager]]
- [[adr-0042]]
