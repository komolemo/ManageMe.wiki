# 現行 E-R 図

このドキュメントは `src-tauri/db/schema.sql` に実装されている現在のデータベース構造を表します。

```mermaid
erDiagram
    WORKPLACE {
        TEXT workplace_id PK
        TEXT workplace_key UK
        TEXT name
        TEXT icon_id
        INTEGER is_favorite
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
        TEXT workplace_id FK
        TEXT name
        INTEGER status_type
        INTEGER display_order
        TEXT created_at
        TEXT updated_at
    }

    MILESTONES {
        TEXT milestone_id PK
        TEXT workplace_id FK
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

    DICTIONARY_WORDS {
        TEXT dictionary_word_id PK
        TEXT workplace_id FK
        TEXT word
        TEXT normalized_word
        TEXT description
        TEXT created_by
        REAL confidence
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

    DOCUMENTS {
        TEXT document_id PK
        TEXT workplace_id FK
        TEXT document_type
        TEXT title
        TEXT content
        TEXT created_at
        TEXT updated_at
    }

    TASKS {
        TEXT task_id PK
        TEXT document_id FK
        TEXT start_date
        TEXT due_date
        TEXT status_id
        INTEGER priority_id FK
        INTEGER complete_percentage
        TEXT milestone_id FK
        TEXT bucket_id FK
        INTEGER display_order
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

    WORKPLACE_VIEW_SETTINGS {
        TEXT workplace_id PK, FK
        TEXT setting_key PK
        TEXT setting_value
        TEXT updated_at
    }

    COMPONENTS {
        TEXT component_id PK
        TEXT source_document_id FK
        TEXT created_at
        TEXT updated_at
    }

    TASK_BOARD_ORDER {
        TEXT workplace_id PK, FK
        TEXT board_group_type PK
        TEXT board_group_id PK
        TEXT task_id PK, FK
        INTEGER display_order
        TEXT created_at
        TEXT updated_at
    }

    DOCUMENT_TAG_BIND {
        TEXT document_id PK, FK
        TEXT tag_id PK, FK
    }

    DOCUMENT_RELATIVE_BIND {
        TEXT parent_document_id PK, FK
        TEXT child_document_id PK, FK
        INTEGER display_order
    }

    TASK_REFERENCE_BIND {
        TEXT task_id PK, FK
        TEXT reference_id PK, FK
    }

    DOCUMENT_COMPONENT_BIND {
        TEXT document_id PK, FK
        TEXT component_id PK, FK
        TEXT created_at
    }

    DOCUMENT_DICTIONARY_WORD_BIND {
        TEXT document_id PK, FK
        TEXT dictionary_word_id PK, FK
        TEXT source
        INTEGER occurrence_count
        INTEGER first_position
        TEXT created_at
        TEXT updated_at
    }

    LOG_SEARCH_WORD {
        TEXT log_id PK
        TEXT search_word
        TEXT created_at
    }

    LOG_SEARCH_DOCUMENT {
        TEXT log_id PK
        TEXT document_id PK, FK
    }

    TAG_COLORS ||--o{ WORKPLACE : colors
    TAG_COLORS ||--o{ TAGS : colors
    MASTER_TASK_PRIORITY ||--o{ TASKS : priority

    WORKPLACE ||--o{ BUCKETS : owns
    WORKPLACE ||--o{ MILESTONES : owns
    WORKPLACE ||--o{ DOCUMENTS : owns
    WORKPLACE ||--o{ DICTIONARY_WORDS : owns
    WORKPLACE ||--o{ WORKPLACE_VIEW_SETTINGS : settings
    WORKPLACE ||--o{ TASK_BOARD_ORDER : board_order

    DOCUMENTS ||--o| TASKS : task_info
    DOCUMENTS ||--o{ COMPONENTS : source_of
    DOCUMENTS ||--o{ DOCUMENT_TAG_BIND : has
    TAGS ||--o{ DOCUMENT_TAG_BIND : labels
    DOCUMENTS ||--o{ DOCUMENT_RELATIVE_BIND : parent
    DOCUMENTS ||--o| DOCUMENT_RELATIVE_BIND : child
    DOCUMENTS ||--o{ DOCUMENT_COMPONENT_BIND : embeds
    COMPONENTS ||--o{ DOCUMENT_COMPONENT_BIND : used_by
    DOCUMENTS ||--o{ DOCUMENT_DICTIONARY_WORD_BIND : mentions
    DICTIONARY_WORDS ||--o{ DOCUMENT_DICTIONARY_WORD_BIND : appears_in
    DOCUMENTS ||--o{ LOG_SEARCH_DOCUMENT : appears_in

    BUCKETS ||--o{ TASKS : groups
    MILESTONES ||--o{ TASKS : targets
    TASKS ||--o{ TASK_BOARD_ORDER : ordered_as
    TASKS ||--o{ TASK_REFERENCE_BIND : has
    URL_REFERENCES ||--o{ TASK_REFERENCE_BIND : linked_by
```

## 補足

- `PROJECTS` は廃止予定です。Project の識別情報と Project にしかなかった列は `WORKPLACE` に統合しました。
- `DOCUMENT` は廃止予定です。Document ページは `document_type = 'document'` の `DOCUMENTS` レコードとして扱います。
- Task も Document として扱います。タイトルや本文などの共通項目は `DOCUMENTS`、Task 固有項目は `TASKS` に保持します。
- `TASKS.task_id` は引き続き主キーです。`TASKS.document_id` は `DOCUMENTS` への一意な外部キーです。
- `DOCUMENT_TAG_BIND` は `TASK_TAG_BIND` と `DOCUMENT_TAG_BIND` を置き換えます。
- `DOCUMENT_RELATIVE_BIND` は `TASK_RELATIVE_BIND` と `DOCUMENT_RELATIVE_BIND` を置き換えます。
- `LOG_SEARCH_DOCUMENT` は `LOG_SEARCH_TASK` と `LOG_SEARCH_DOCUMENT` を置き換えます。
- `DOCUMENT_COMPONENT_BIND` は `DOCUMENT_COMPONENT_BIND` を置き換えます。

## 簡易 E-R 図

```mermaid
erDiagram
    TAG_COLORS ||--o{ WORKPLACE : colors
    TAG_COLORS ||--o{ TAGS : colors
    MASTER_TASK_PRIORITY ||--o{ TASKS : priority

    WORKPLACE ||--o{ BUCKETS : owns
    WORKPLACE ||--o{ MILESTONES : owns
    WORKPLACE ||--o{ DOCUMENTS : owns
    WORKPLACE ||--o{ DICTIONARY_WORDS : owns
    WORKPLACE ||--o{ WORKPLACE_VIEW_SETTINGS : settings
    WORKPLACE ||--o{ TASK_BOARD_ORDER : board_order

    DOCUMENTS ||--o| TASKS : task_info
    DOCUMENTS ||--o{ COMPONENTS : source_of
    DOCUMENTS ||--o{ DOCUMENT_TAG_BIND : has
    TAGS ||--o{ DOCUMENT_TAG_BIND : labels
    DOCUMENTS ||--o{ DOCUMENT_RELATIVE_BIND : parent
    DOCUMENTS ||--o| DOCUMENT_RELATIVE_BIND : child
    DOCUMENTS ||--o{ DOCUMENT_COMPONENT_BIND : embeds
    COMPONENTS ||--o{ DOCUMENT_COMPONENT_BIND : used_by
    DOCUMENTS ||--o{ DOCUMENT_DICTIONARY_WORD_BIND : mentions
    DICTIONARY_WORDS ||--o{ DOCUMENT_DICTIONARY_WORD_BIND : appears_in
    DOCUMENTS ||--o{ LOG_SEARCH_DOCUMENT : appears_in

    BUCKETS ||--o{ TASKS : groups
    MILESTONES ||--o{ TASKS : targets
    TASKS ||--o{ TASK_BOARD_ORDER : ordered_as
    TASKS ||--o{ TASK_REFERENCE_BIND : has
    URL_REFERENCES ||--o{ TASK_REFERENCE_BIND : linked_by
```
