---
id: momentary-file-lock
title: Momentary file lock
type: component
tags:
- core
- storage
- concurrency
importance: 5
kind: module
path: pyrite/utils/file_lock.py
owner: core
---

The momentary lock used for compare-and-replace writes. Entry-file writers now pass `expect=` to `KBFiles.write_bytes` or `KBFiles.move_bytes`; those operations use the lock when the KB is inside a git work tree. This is the mechanism described by ADR-0042 decision 10 and its §10a amendments.

## Where the lock is

`lock_dir_for(path)` resolves the lock directory in the git directory of the repository whose work tree contains the file. It follows git's work-tree discovery rules without running git or trusting an exported `GIT_DIR`. Linked worktrees use their own git directory. Paths outside a work tree, inside a git directory, or in a bare repository are refused with `NotInGitRepository`.

## Permissions and identity

The lock directory and its stripe files follow the git directory's permissions. The lock key is based on the entry's parent-directory identity and normalized filename, so aliases of the same file resolve to the same lock. The key is recomputed under the lock.

## Stripes and bounded waits

The implementation uses 1024 stripe files, selected from the lock key's SHA-256 digest. Moves acquire both relevant stripes in ascending order. Each stripe combines an OS `flock` with an in-process `threading.Lock`; waits are bounded by `LOCK_TIMEOUT` unless a valid explicit timeout is supplied.

## Limits

- A stopped lock holder retains its lock until it resumes or exits.
- Filesystems that do not support `flock` fail the operation.
- Locks are per host; they do not coordinate writers on different hosts.
- A KB outside a git work tree has no git lock. Its compare-and-write path is explicitly reported as unlocked.
- See `pyrite/utils/file_lock.py` and its tests for the exact platform and path-resolution constraints.
