# Latest Commit Summary

## Commit

- Commit: `e7abc36614a8e13e916f1e6b2b107280b5c6bac5` (`e7abc36`)
- Subject: Implement CRUD operations for the `DOCUMENTS` table
- Author: komolemo
- Date: 2026-07-20 23:14:18 JST
- Scope: 7 files changed, 556 insertions, 122 deletions

## Summary

This commit expands the SQLite data model around Documents and Tasks, introduces
string-based ordering through `order_hint`, and adds migrations that preserve
data from existing databases.

## Database schema changes

### Document and Task relationships

- Added `description TEXT NOT NULL DEFAULT ''` to `TASKS`.
- Added `DOCUMENT_TASK_REFERENCES` to represent Task blocks embedded in
  Documents.
- A Task can be referenced more than once in the same Document when different
  `block_id` values are used.
- Added cascading foreign keys and indexes for Document and Task lookups.

### Order management

- Retained the dedicated ORDER tables.
- Replaced integer `display_order` values in `BUCKET_ORDER`,
  `MILESTONE_ORDER`, and `TASK_BOARD_ORDER` with:

  ```sql
  order_hint TEXT NOT NULL COLLATE BINARY
  ```

- Added `DOCUMENT_ORDER` for ordering root Documents and child Documents within
  their parent context.
- Added a trigger that creates a root `DOCUMENT_ORDER` record whenever a new
  Document is inserted.
- Added context-aware indexes for binary `order_hint` sorting.
- Increased the SQLite schema version from 15 to 17.

## Migration changes

- Added an idempotent migration for `TASKS.description`.
- Added migrations that rebuild legacy integer ORDER tables and convert their
  values into zero-padded 20-character order hints.
- Existing Bucket, Milestone, and Task board order records are retained during
  conversion.
- Registered the new migrations in application startup before applying the
  current schema.
- Updated the development schema helper to add `TASKS.description` to older
  databases.

## Backend behavior changes

- Bucket and Milestone queries now sort by binary `order_hint`, using their IDs
  as deterministic tie-breakers.
- Bucket and Milestone creation appends a new order hint after the current last
  item.
- Reordering rewrites the affected ORDER records with normalized, zero-padded
  hints while preserving the existing API-level `displayOrder` response.
- Document tree retrieval now uses `DOCUMENT_ORDER` for root and child order.
- Moving a Document updates both its hierarchy relationship and its
  `DOCUMENT_ORDER` context and hint in the same transaction.

## Tests added or updated

- Verifies that all four ORDER tables exist and define `order_hint` as
  `TEXT NOT NULL COLLATE BINARY`.
- Verifies lossless, idempotent migration from integer order values.
- Verifies Milestone order backfilling with the new hint format.
- Verifies idempotent addition and backfilling of `TASKS.description`.
- Verifies that the same Task can be placed multiple times in one Document by
  using distinct block IDs.

## Files changed

- `src-tauri/db/schema.sql`
- `src-tauri/db/apply_schema.py`
- `src-tauri/src/database_migrations.rs`
- `src-tauri/src/lib.rs`
- `src-tauri/src/document.rs`
- `src-tauri/src/bucket.rs`
- `src-tauri/src/milestone.rs`
