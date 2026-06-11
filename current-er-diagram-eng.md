# Current E-R Diagram

This document describes the current database structure implemented in `src-tauri/db/schema.sql`.

```mermaid
erDiagram
    PROJECTS {
        TEXT project_id PK
        TEXT project_key UK
        TEXT name
        INTEGER color_id FK
        TEXT icon_id
        TEXT created_at
        TEXT updated_at
    }

    TAG_COLORS {
        INTEGER color_id PK
        TEXT name UK
        TEXT value
        TEXT background_value
        INTEGER display_order
    }

    MASTER_TASK_PRIORITY {
        INTEGER priority_id PK
        TEXT name UK
        INTEGER display_order
    }

    BUCKETS {
        TEXT bucket_id PK
        TEXT project_id FK
        TEXT name
        INTEGER status_type
        INTEGER display_order
        TEXT created_at
        TEXT updated_at
    }

    MILESTONES {
        TEXT milestone_id PK
        TEXT project_id FK
        TEXT name
        INTEGER display_order
        TEXT created_at
        TEXT updated_at
    }

    TAGS {
        TEXT tag_id PK
        TEXT name UK
        INTEGER color_id FK
        TEXT description
        TEXT last_used_at
        TEXT created_at
        TEXT updated_at
    }

    URL_REFERENCES {
        TEXT reference_id PK
        TEXT title
        TEXT url
        TEXT created_at
        TEXT updated_at
    }

    TASKS {
        TEXT task_id PK
        TEXT project_id FK
        TEXT task_title
        TEXT task_description
        TEXT start_date
        TEXT due_date
        INTEGER priority_id FK
        INTEGER complete_percentage
        TEXT milestone_id FK
        TEXT bucket_id FK
        INTEGER display_order
        TEXT created_at
        TEXT updated_at
    }

    WORKPLACE {
        TEXT workplace_id PK
        TEXT name
        TEXT icon_id
        INTEGER is_favorite
        TEXT created_at
        TEXT updated_at
    }

    WIKI {
        TEXT wiki_id PK
        TEXT workplace_id FK
        TEXT title
        TEXT content
        TEXT created_at
        TEXT updated_at
    }

    VIEW_SETTINGS {
        TEXT setting_key PK
        TEXT setting_value
        TEXT updated_at
    }

    APP_SETTING {
        TEXT setting_key PK
        TEXT setting_value
        TEXT updated_at
    }

    PROJECT_VIEW_SETTINGS {
        TEXT project_id PK, FK
        TEXT setting_key PK
        TEXT setting_value
        TEXT updated_at
    }

    COMPONENTS {
        TEXT component_id PK
        TEXT source_wiki_id FK
        TEXT created_at
        TEXT updated_at
    }

    TASK_BOARD_ORDER {
        TEXT project_id PK, FK
        TEXT board_group_type PK
        TEXT board_group_id PK
        TEXT task_id PK, FK
        INTEGER display_order
        TEXT created_at
        TEXT updated_at
    }

    TASK_TAG_BIND {
        TEXT task_id PK, FK
        TEXT tag_id PK, FK
    }

    TASK_RELATIVE_BIND {
        TEXT parent_task_id PK, FK
        TEXT sub_task_id PK, FK
        INTEGER display_order
    }

    TASK_REFERENCE_BIND {
        TEXT task_id PK, FK
        TEXT reference_id PK, FK
    }

    TASK_WIKI_BIND {
        TEXT task_id PK, FK
        TEXT wiki_id PK, FK
    }

    WIKI_TAG_BIND {
        TEXT wiki_id PK, FK
        TEXT tag_id PK, FK
    }

    WIKI_RELATIVE_BIND {
        TEXT parent_wiki_id PK, FK
        TEXT child_wiki_id PK, FK
        INTEGER display_order
    }

    WIKI_COMPONENT_BIND {
        TEXT wiki_id PK, FK
        TEXT component_id PK, FK
        TEXT created_at
    }

    LOG_SEARCH_TASK {
        TEXT log_id PK
        TEXT task_id PK, FK
    }

    LOG_SEARCH_WIKI {
        TEXT log_id PK
        TEXT wiki_id PK, FK
    }

    TAG_COLORS ||--o{ PROJECTS : colors
    TAG_COLORS ||--o{ TAGS : colors
    MASTER_TASK_PRIORITY ||--o{ TASKS : prioritizes

    PROJECTS ||--o{ BUCKETS : owns
    PROJECTS ||--o{ MILESTONES : owns
    PROJECTS ||--o{ TASKS : owns
    PROJECTS ||--o{ PROJECT_VIEW_SETTINGS : configures
    PROJECTS ||--o{ TASK_BOARD_ORDER : orders

    BUCKETS ||--o{ TASKS : groups
    MILESTONES ||--o{ TASKS : targets

    WORKPLACE ||--o{ WIKI : owns
    WIKI ||--o{ COMPONENTS : source_of

    TASKS ||--o{ TASK_BOARD_ORDER : ordered_as
    TASKS ||--o{ TASK_TAG_BIND : has
    TAGS ||--o{ TASK_TAG_BIND : labels
    TASKS ||--o{ TASK_REFERENCE_BIND : has
    URL_REFERENCES ||--o{ TASK_REFERENCE_BIND : linked_by
    TASKS ||--o| TASK_WIKI_BIND : documented_by
    WIKI ||--o| TASK_WIKI_BIND : documents

    TASKS ||--o{ TASK_RELATIVE_BIND : parent
    TASKS ||--o| TASK_RELATIVE_BIND : child

    WIKI ||--o{ WIKI_TAG_BIND : has
    TAGS ||--o{ WIKI_TAG_BIND : labels
    WIKI ||--o{ WIKI_RELATIVE_BIND : parent
    WIKI ||--o| WIKI_RELATIVE_BIND : child
    WIKI ||--o{ WIKI_COMPONENT_BIND : embeds
    COMPONENTS ||--o{ WIKI_COMPONENT_BIND : used_by

    TASKS ||--o{ LOG_SEARCH_TASK : appears_in
    WIKI ||--o{ LOG_SEARCH_WIKI : appears_in
```

## Notes

- `APP_SETTING` stores application-wide structural settings, such as the component workplace id.
- `VIEW_SETTINGS` stores global UI settings.
- `PROJECT_VIEW_SETTINGS` stores UI settings scoped to a project.
- `COMPONENTS.source_wiki_id` points to the Wiki page that the component was created from.
- Component usage locations are represented by `WIKI_COMPONENT_BIND`.
- The current schema does not yet include `CATEGORIES` or `CSV_EXPORTS`, although older design documents mention them.

## Simplified E-R Diagram

This simplified diagram shows only table names and relationships.

```mermaid
erDiagram
    TAG_COLORS ||--o{ PROJECTS : colors
    TAG_COLORS ||--o{ TAGS : colors
    MASTER_TASK_PRIORITY ||--o{ TASKS : prioritizes

    PROJECTS ||--o{ BUCKETS : owns
    PROJECTS ||--o{ MILESTONES : owns
    PROJECTS ||--o{ TASKS : owns
    PROJECTS ||--o{ PROJECT_VIEW_SETTINGS : configures
    PROJECTS ||--o{ TASK_BOARD_ORDER : orders

    BUCKETS ||--o{ TASKS : groups
    MILESTONES ||--o{ TASKS : targets

    WORKPLACE ||--o{ WIKI : owns
    WIKI ||--o{ COMPONENTS : source_of

    TASKS ||--o{ TASK_BOARD_ORDER : ordered_as
    TASKS ||--o{ TASK_TAG_BIND : has
    TAGS ||--o{ TASK_TAG_BIND : labels
    TASKS ||--o{ TASK_REFERENCE_BIND : has
    URL_REFERENCES ||--o{ TASK_REFERENCE_BIND : linked_by
    TASKS ||--o| TASK_WIKI_BIND : documented_by
    WIKI ||--o| TASK_WIKI_BIND : documents

    TASKS ||--o{ TASK_RELATIVE_BIND : parent
    TASKS ||--o| TASK_RELATIVE_BIND : child

    WIKI ||--o{ WIKI_TAG_BIND : has
    TAGS ||--o{ WIKI_TAG_BIND : labels
    WIKI ||--o{ WIKI_RELATIVE_BIND : parent
    WIKI ||--o| WIKI_RELATIVE_BIND : child
    WIKI ||--o{ WIKI_COMPONENT_BIND : embeds
    COMPONENTS ||--o{ WIKI_COMPONENT_BIND : used_by

    TASKS ||--o{ LOG_SEARCH_TASK : appears_in
    WIKI ||--o{ LOG_SEARCH_WIKI : appears_in
```
