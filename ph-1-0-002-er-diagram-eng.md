ph-1-0-002-er-diagram-eng

# ■ Overview
This document defines the initial logical E-R diagram for ManageMe using Mermaid.

The model is based on the current English functional requirements and describes the data relationships between projects, tasks, Document pages, task attributes, references, and CSV export history.

# ■ Purpose
The purpose of this document is to clarify the persistence model before implementation and reduce ambiguity when designing tables, stores, repositories, and synchronization behavior between task screens and Document pages.

```mermaid
erDiagram
    PROJECT {
        string id PK
        string name
        string color
        string icon
        datetime created_at
        datetime updated_at
    }

    TASK {
        string id PK
        string project_id FK
        string parent_task_id FK
        string bucket_id FK
        string milestone_id FK
        string category_id FK
        string title
        string body
        date start_date
        date due_date
        string priority
        string status
        datetime created_at
        datetime updated_at
    }

    DOCUMENT_PAGE {
        string id PK
        string project_id FK
        string task_id FK
        string title
        string path
        string markdown_content
        datetime created_at
        datetime updated_at
    }

    BUCKET {
        string id PK
        string project_id FK
        string name
        int display_position
        datetime created_at
        datetime updated_at
    }

    MILESTONE {
        string id PK
        string project_id FK
        string name
        int display_position
        datetime created_at
        datetime updated_at
    }

    CATEGORY {
        string id PK
        string project_id FK
        string name
        int display_position
        datetime created_at
        datetime updated_at
    }

    TAG {
        string id PK
        string project_id FK
        string name
        datetime created_at
        datetime updated_at
    }

    TASK_TAG {
        string task_id PK, FK
        string tag_id PK, FK
    }

    REFERENCE {
        string id PK
        string project_id FK
        string title
        string url
        string note
        datetime created_at
        datetime updated_at
    }

    TASK_REFERENCE {
        string task_id PK, FK
        string reference_id PK, FK
    }

    CSV_EXPORT {
        string id PK
        string project_id FK
        string file_name
        datetime exported_at
    }

    PROJECT ||--o{ TASK : owns
    PROJECT ||--o{ DOCUMENT_PAGE : owns
    PROJECT ||--o{ BUCKET : defines
    PROJECT ||--o{ MILESTONE : defines
    PROJECT ||--o{ CATEGORY : defines
    PROJECT ||--o{ TAG : defines
    PROJECT ||--o{ REFERENCE : defines
    PROJECT ||--o{ CSV_EXPORT : creates

    TASK ||--o| DOCUMENT_PAGE : has
    TASK o|--o{ TASK : parent_child
    BUCKET ||--o{ TASK : groups
    MILESTONE ||--o{ TASK : targets
    CATEGORY ||--o{ TASK : classifies

    TASK ||--o{ TASK_TAG : has
    TAG ||--o{ TASK_TAG : labels

    TASK ||--o{ TASK_REFERENCE : has
    REFERENCE ||--o{ TASK_REFERENCE : links
```

# ■ Notes
* `PROJECT` is the root workspace for tasks, Document pages, task attributes, references, and CSV export history.
* `TASK` belongs to exactly one `PROJECT`.
* `TASK.parent_task_id` represents the parent-child issue relationship. Application validation must prevent circular references and hierarchies deeper than grandchild level.
* `TASK` and `DOCUMENT_PAGE` have a one-to-one relationship. A Document page cannot be created without a corresponding task.
* `BUCKET`, `MILESTONE`, `CATEGORY`, `TAG`, and `REFERENCE` are scoped to a project.
* `TASK_TAG` and `TASK_REFERENCE` represent many-to-many relationships.
* `CSV_EXPORT` records export history. The exported file contents are generated from project and task data.
