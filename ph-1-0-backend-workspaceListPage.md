# [ph-1-0] Workspace List Page Backend Logic

## Overview

This document describes the frontend and backend logic used by the Project and Library list pages:

- `src/pages/WorkspaceListPage/ProjectListPage.tsx`
- `src/pages/WorkspaceListPage/LibraryListPage.tsx`
- `src/pages/WorkspaceListPage/workspaceList.tsx`
- `src/pages/TopPage.tsx`

It also covers the supporting Zustand store, Tauri API adapter, Rust commands, and SQLite `WORKSPACE` table.

## Purpose

The Workspace list feature provides a common implementation for:

- displaying Project and Library workspaces;
- creating and duplicating workspaces;
- renaming workspaces;
- toggling favorite status;
- soft-deleting Projects;
- sorting the displayed list; and
- opening a selected item in the current or a new tab.

Project and Library records are stored in the same `WORKSPACE` table and distinguished by `workspace_type`.

## Changes in the latest commit

Commit `312ce58` introduced the shared Workspace list view on the Top page.

The main changes are:

- the former Top-page `workspaces` tab was split into `project` and `library`;
- the Top page now has three tabs: `project`, `library`, and `recent`;
- the initial Top-page tab changed from `workspaces` to `project`;
- the hard-coded Workspace sample array and local `WorkspaceItem` component were removed;
- `WorkspaceListView` was extracted from `workspaceList.tsx`;
- Project and Library tabs now retrieve records through the existing Zustand, Tauri, Rust, and SQLite flow;
- the Top page uses `WorkspaceListView` and therefore does not display Create New, Sort, or the creation dialog;
- the full `WorkspaceList` component continues to provide Create New and Sort on the dedicated Project and Library list pages; and
- English and Japanese labels for the new Project and Library tabs were added.

## Architecture

```text
ProjectListPage / LibraryListPage --> WorkspaceList
TopPage                         --> WorkspaceListView
                                      |
                                      v
       useWorkspaceStore (Zustand)
                |
                v
          workspaceApi
                |
                v
        Tauri invoke commands
                |
                v
      Rust workspace module
                |
                v
        SQLite WORKSPACE table
```

### Responsibility boundaries

| Layer | File | Responsibility |
|---|---|---|
| Page configuration | `ProjectListPage.tsx` | Configures the shared list for Project workspaces |
| Page configuration | `LibraryListPage.tsx` | Configures the shared list for Library workspaces |
| Top-page tabs | `TopPage.tsx` | Displays list-only Project and Library tabs plus the Recent tab |
| List-only UI | `WorkspaceListView` in `workspaceList.tsx` | Loads and renders Workspace items without Create New or Sort controls |
| Full list page | `WorkspaceList` in `workspaceList.tsx` | Adds Create New, Sort, and the creation dialog around `WorkspaceListView` |
| Shared state | `workspaceStore.ts` | Stores Workspace records and coordinates asynchronous mutations |
| Tauri adapter | `workspaceApi.ts` | Maps TypeScript methods to Tauri command names and arguments |
| Backend logic | `src-tauri/src/workspace.rs` | Validates input and performs SQLite operations |
| Persistence | `src-tauri/db/schema.sql` | Defines the `WORKSPACE` table, constraints, and indexes |

## Workspace types

The frontend defines Workspace types as binary values.

| Constant | Value | Meaning |
|---|---:|---|
| `WORKSPACE_TYPE.PROJECT` | `0` | Project |
| `WORKSPACE_TYPE.LIBRARY` | `1` | Library |

The frontend passes this binary value to the generic `list_workspaces` command. The backend validates that the value is either `0` or `1`.

## Page-specific configuration

### ProjectListPage

`ProjectListPage` configures `WorkspaceList` as follows:

| Property | Value |
|---|---|
| Workspace type | `WORKSPACE_TYPE.PROJECT` (`0`) |
| Icon | `Kanban` |
| Stored icon ID | `kanban` |
| Default description | Empty string |
| Selection destination | `project` |
| New-tab destination | `project` |
| Deletion menu | Available |

Labels and descriptions are retrieved through i18n:

- `workspace.projects`
- `workspace.projectDescription`

### LibraryListPage

`LibraryListPage` configures `WorkspaceList` as follows:

| Property | Value |
|---|---|
| Workspace type | `WORKSPACE_TYPE.LIBRARY` (`1`) |
| Icon | `BookOpenText` |
| Stored icon ID | `book-open-text` |
| Default description | `Project Document for Task Document pages` |
| Selection behavior | Opens the document identified by `name` |
| New-tab behavior | Opens the document identified by `name` in a new tab |
| Deletion menu | Not available |

Labels and descriptions are retrieved through i18n:

- `workspace.library`
- `workspace.libraryDescription`

## Frontend data model

```ts
type Workspace = {
  workspaceId: string;
  workspaceKey: string;
  workspaceType: 0 | 1;
  name: string;
  description: string;
  iconId: string | null;
  isFavorite: boolean;
  createdAt: string;
  updatedAt: string;
};
```

TypeScript uses camel-case property names. Rust structures use snake-case fields with `#[serde(rename_all = "camelCase")]`, so values are converted at the Tauri boundary.

## List loading

When `WorkspaceListView` mounts, it calls:

```text
loadWorkspaces(workspaceType)
```

The Zustand store:

1. checks whether that Workspace type is already loading;
2. skips the request when the type is already loaded unless `force` is `true`;
3. marks the type as loading;
4. invokes the appropriate Tauri list command;
5. replaces only records of the requested type in the shared store;
6. marks the type as loaded; and
7. clears the loading state.

The API calls `list_workspaces` with the binary `workspaceType` value. The backend uses that value as the `workspace_type` query key.

Both backend queries exclude rows where `deleted_at` is not `NULL`.

### List states

- While loading, the page displays `Loading...`.
- When loading completes with no records, it displays `workspace.notYetRegistered`.
- When records exist and the store has an error, the error is displayed.

## Create operation

Creation is available through the full `WorkspaceList` component. It is not available in the Top-page `WorkspaceListView`.

The Create New button opens a dialog containing a name input.

Before submission:

- leading and trailing whitespace is removed;
- an empty name is rejected;
- duplicate submission is prevented by `isCreating`; and
- the Create and Cancel buttons are disabled while the request is running.

The frontend generates:

```text
workspaceId  = crypto.randomUUID()
workspaceKey = "<workspaceType>-<workspaceId>"
```

The remaining values come from the selected page configuration:

- `workspaceType`;
- entered name;
- default description; and
- icon ID.

The call sequence is:

```text
WorkspaceList.createItem
  -> store.createWorkspace
  -> workspaceApi.create
  -> invoke("create_workspace")
  -> Rust create_workspace
  -> INSERT INTO WORKSPACE
```

After a successful insertion, the returned Workspace is appended to the Zustand store and the dialog is closed. Backend or connection errors are displayed inside the dialog.

## Duplicate operation

Duplicate uses the same `create_workspace` command as normal creation.

The frontend:

1. creates a base name using `workspace.copyName`;
2. checks names currently displayed for the same Workspace type;
3. appends a numeric suffix when necessary;
4. generates a new UUID and Workspace key;
5. copies the original description and icon ID; and
6. creates a new record.

Favorite status is not copied explicitly, so the database default is used.

## Rename operation

Inline name editing calls `updateWorkspace`.

The current implementation sends the complete editable Workspace state:

- new name;
- existing description;
- existing icon ID; and
- existing favorite status.

The call sequence is:

```text
Item.onSaveEditing
  -> store.updateWorkspace
  -> workspaceApi.update
  -> invoke("update_workspace", { workspaceId, input })
  -> Rust update
  -> UPDATE WORKSPACE
```

The backend trims and validates the name, updates the record, updates `updated_at`, and returns the updated Workspace. Soft-deleted records cannot be updated.

## Favorite toggle

Selecting the star button calls the dedicated frontend `toggleFavorite` operation.

The Zustand store:

1. finds the current Workspace;
2. reverses its `isFavorite` value;
3. sends only `workspaceId` and the new favorite value; and
4. replaces the corresponding Workspace with the backend response.

The call sequence is:

```text
Item.onToggleStar
  -> store.toggleFavorite
  -> workspaceApi.toggleFavorite
  -> invoke("update_workspace", { workspaceId, isFavorite })
  -> Rust update_favorite
  -> UPDATE WORKSPACE
```

Only `is_favorite` and `updated_at` are changed. Name, description, and icon remain unchanged.

## Project deletion

Only Project workspaces display the Delete action. Library workspaces do not currently expose deletion.

`delete_workspace` performs a soft delete:

```sql
UPDATE WORKSPACE
SET deleted_at = <current UTC timestamp>,
    updated_at = <current UTC timestamp>
WHERE workspace_id = ?
  AND workspace_type = 0
  AND deleted_at IS NULL;
```

No physical `DELETE` statement is executed.

Consequences:

- the Project row remains in the database;
- related tasks, documents, settings, and binding records remain intact;
- the deleted Project is excluded from normal reads and updates;
- calling delete for a missing, already deleted, or non-Project Workspace returns `false`; and
- after success, Zustand removes the Project from the visible list.

Hard deletion and restoration are not currently implemented.

## Sorting and favorite ordering

Sorting is performed entirely in the frontend and does not issue database queries.

Sort controls are owned by the full `WorkspaceList` component. `WorkspaceListView`, including its use on the Top page, displays the supplied or backend-ordered list without a Sort control.

Supported criteria:

- name;
- creation time; and
- update time.

The selected direction determines ascending or descending order. Favorite ordering places favorite records first and then sorts them by name.

Sorting preferences are component-local state and are not persisted.

## Operations that do not modify the database

The following actions do not require table manipulation:

- opening and closing the creation dialog;
- changing sort settings;
- filtering the shared Zustand list by Workspace type;
- selecting a Workspace;
- opening a Workspace in a new tab;
- copying the current URL;
- displaying loading, empty, and error states; and
- generating a UUID before creation.

## Tauri command reference

| Category | Operation | Command | Used by these pages |
|---|---|---|---|
| CREATE | Create a Workspace | `create_workspace` | Yes |
| CREATE | Duplicate a Workspace | `create_workspace` | Yes |
| READ | Retrieve by ID | `get_workspace_by_id` | No |
| READ | Retrieve by key | `get_workspace_by_key` | No |
| READ | List Workspaces by binary type | `list_workspaces` | Yes |
| UPDATE | Rename/update Workspace fields | `update_workspace` | Yes |
| UPDATE | Toggle favorite status | `update_workspace` | Yes |
| DELETE | Soft-delete a Project | `delete_workspace` | Yes |

## `update_workspace` argument modes

The Rust command supports two mutually exclusive modes.

### General update

```ts
{
  workspaceId,
  input: {
    name,
    description,
    iconId,
    isFavorite
  }
}
```

### Favorite-only update

```ts
{
  workspaceId,
  isFavorite
}
```

Providing both modes or neither mode results in an error.

## Database schema

The relevant `WORKSPACE` columns are:

| Column | Type | Notes |
|---|---|---|
| `workspace_id` | `TEXT` | Primary key |
| `workspace_key` | `TEXT` | Required and unique |
| `workspace_type` | `INTEGER` | `0` or `1` |
| `name` | `TEXT` | Required |
| `description` | `TEXT` | Required; defaults to an empty string |
| `icon_id` | `TEXT` | Nullable |
| `is_favorite` | `INTEGER` | Boolean represented as `0` or `1` |
| `created_at` | `TEXT` | Creation timestamp |
| `updated_at` | `TEXT` | Last update timestamp |
| `deleted_at` | `TEXT` | `NULL` for active records; timestamp for soft-deleted records |

The list query is supported by:

```text
idx_workspace_type_deleted_updated_at
```

## Validation and error behavior

Backend validation includes:

- `workspaceId` must not be empty;
- `workspaceKey` must not be empty;
- `name` must not be empty;
- `workspaceType` must be `0` or `1`; and
- `update_workspace` must receive exactly one update mode.

SQLite constraint errors and backend validation errors are converted to strings and propagated through Tauri. The Zustand store stores the latest error in `error` and rethrows it to the caller.

## Database migration

At startup, the Rust backend migrates older development databases before applying the current schema. The migration handles:

- legacy Workspace table and column names;
- related `workspace_id` columns;
- Workspace view settings;
- missing `workspace_type`;
- missing `description`; and
- missing `deleted_at`.

Schema version `8` includes Project soft deletion support.

## Current limitations

- Library deletion is not implemented.
- Hard deletion is not implemented.
- Restoring a soft-deleted Project is not implemented.
- Sorting preferences are not persisted.
- Duplicate-name detection only checks records currently present in the frontend list.
- Copy URL copies the current browser/WebView URL rather than a Workspace-specific URL.
- Project selection uses a general `project` destination and does not pass the selected Workspace ID.
- Library selection uses the Workspace name rather than its ID.
- The Top page reuses the same mutable item cards, so rename, duplicate, favorite, URL-copy, and Project soft-delete actions remain available even though Create New and Sort are hidden.

## Acceptance criteria

- Project and Library lists load from SQLite through Tauri.
- Project uses Workspace type `0`.
- Library uses Workspace type `1`.
- New Workspace creation persists data and updates the visible list.
- Duplicate creates a distinct Workspace ID and key.
- Renaming updates the record and `updated_at`.
- Favorite toggle updates only favorite status and `updated_at`.
- Project deletion sets `deleted_at` without physically deleting the row.
- Soft-deleted Projects do not appear in normal reads.
- Library does not expose a delete action.
- Sorting does not mutate persisted data.
- Backend errors are propagated to the frontend state.
