# Order Management Policy

## 1. Purpose

This document defines the policy for storing the display order of entities such
as Documents, Tasks, Milestones, and Buckets.

Manage ordering in dedicated `*_ORDER` tables. Do not deprecate these tables or
move context-dependent ordering into the entity tables.

This policy is intended to support the current local SQLite database and a
future MySQL database used for backup, synchronization, and AI utilization.

## 2. Why `*_ORDER` Tables Are Retained

An order belongs to a display context rather than necessarily being an
intrinsic property of an entity. For example, the same Task may have a
different position depending on its Workspace, board type, board group, view,
or user.

Dedicated order tables must therefore retain the columns that identify their
ordering context and the entity being ordered. Examples include:

- a Milestone within a Workspace;
- a Bucket within a Workspace;
- a Task within a board group; and
- a Document within its parent Document.

The exact context columns may differ between order tables.

## 3. `order_hint` Column

Use `order_hint` as the value that determines order within a context. It is a
string rather than an integer sequence so that an item can be inserted or moved
without necessarily updating every other item in the same context.

### SQLite

```sql
order_hint TEXT NOT NULL COLLATE BINARY
```

### MySQL

```sql
order_hint VARCHAR(255)
  CHARACTER SET ascii
  COLLATE ascii_bin
  NOT NULL
```

The application must treat 255 ASCII characters as the portable maximum even
though SQLite does not enforce this length limit.

## 4. Ordering Rules

Queries must compare `order_hint` using binary collation and must include the
entity ID as a deterministic tie-breaker.

```sql
ORDER BY order_hint, entity_id
```

Replace `entity_id` with the applicable identifier, such as `task_id`,
`document_id`, `milestone_id`, or `bucket_id`.

An `order_hint` generator must:

- produce ASCII-only values;
- produce values whose binary lexicographical order is the intended display
  order;
- produce no empty value;
- produce no value longer than 255 characters; and
- behave identically in SQLite and MySQL environments.

Business logic must not parse `order_hint` as a number or depend on a specific
internal format. Its only public meaning is its relative binary sort order.

## 5. Constraints and Indexes

Each order table must retain its primary key or unique constraint for the
combination of context columns and entity ID.

Each order table should also have an index beginning with its context columns
and followed by `order_hint`, so that ordered list retrieval can use an index.
For example:

```sql
CREATE INDEX idx_task_board_order_context_hint
ON TASK_BOARD_ORDER (
  workspace_id,
  board_group_type,
  board_group_id,
  order_hint
);
```

Whether `order_hint` itself is unique within a context is an implementation
decision. Consumers must always use the entity ID as a tie-breaker so that
concurrent writes or synchronization conflicts still produce a deterministic
order.

## 6. Rebalancing

Repeated insertions between adjacent items may cause order hints to grow.
Implementations may rebalance the hints for one ordering context when necessary.
A rebalance must:

- run atomically;
- preserve the visible order;
- affect only one ordering context; and
- generate values that satisfy the portable ASCII and length requirements.

Rebalancing is a maintenance operation and must not require removal of the
corresponding `*_ORDER` table.

## 7. Implementation Status

This document records the target policy only. Migration of the existing
`display_order` columns and implementation of the `order_hint` generation
algorithm are outside the scope of this change.
