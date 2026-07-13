ph-0-1-001-class-diagram-ja

# ■ 概要
ManageMe の主要ドメインモデルを Mermaid のクラス図で表現する。

# ■ 目的
実装前に、プロジェクト、タスク、Document ページ、タスク属性、リファレンス、CSV 出力の関係と責務を整理する。

```mermaid
classDiagram
    class Project {
        +string id
        +string name
        +string color
        +string icon
        +createTask()
        +createDocumentPage(task)
        +exportCsv()
    }

    class Task {
        +string id
        +string title
        +string body
        +date startDate
        +date dueDate
        +Priority priority
        +TaskStatus status
        +setParent(parentTask)
        +addChild(childTask)
        +calculateProgress()
    }

    class DocumentPage {
        +string id
        +string title
        +string path
        +string markdownContent
        +renderMarkdown()
        +renderMermaid()
        +syncTaskHierarchy()
    }

    class Bucket {
        +string id
        +string name
        +int displayPosition
    }

    class Milestone {
        +string id
        +string name
        +int displayPosition
    }

    class Category {
        +string id
        +string name
        +int displayPosition
    }

    class Tag {
        +string id
        +string name
    }

    class Reference {
        +string id
        +string title
        +string url
        +string note
    }

    class CsvExport {
        +string id
        +string fileName
        +datetime exportedAt
        +generate(project)
    }

    class DocumentSearchService {
        +search(project, query)
        +openResult(result)
    }

    class TaskViewService {
        +showKanban(project)
        +showGrid(project)
        +showChildTasks(task)
        +syncTaskOperation(task)
    }

    class TaskStatus {
        <<enumeration>>
        Todo
        InProgress
        Done
        Archived
    }

    class Priority {
        <<enumeration>>
        Low
        Medium
        High
        Critical
    }

    Project "1" *-- "0..*" Task : owns
    Project "1" *-- "0..*" DocumentPage : owns
    Project "1" *-- "0..*" Bucket : defines
    Project "1" *-- "0..*" Milestone : defines
    Project "1" *-- "0..*" Category : defines
    Project "1" *-- "0..*" Tag : defines
    Project "1" *-- "0..*" Reference : defines
    Project "1" o-- "0..*" CsvExport : creates

    Task "0..1" --> "0..*" Task : parent_child
    Task "0..1" --> Bucket : assigned_to
    Task "0..1" --> Milestone : targets
    Task "0..1" --> Category : classified_as
    Task "0..*" --> "0..*" Tag : tagged_with
    Task "0..*" --> "0..*" Reference : references
    Task "1" --> "1" DocumentPage : documented_by
    Task --> TaskStatus
    Task --> Priority

    DocumentSearchService ..> Project : searches
    DocumentSearchService ..> DocumentPage : returns
    TaskViewService ..> Project : reads
    TaskViewService ..> Task : updates
```

# ■ 補足
* `Project` は、タスク、Document ページ、属性、リファレンス、CSV 出力のワークスペースとして扱う。
* `Task` と `DocumentPage` は 1 対 1 の関係とする。
* `Task` の親子関係は親、子、孫まで対応し、循環参照は禁止する。
* `Tag` と `Reference` は、1 つのタスクに複数紐づけられる。
* `DocumentSearchService` と `TaskViewService` は、永続化エンティティではなくアプリケーションサービスとして扱う。
