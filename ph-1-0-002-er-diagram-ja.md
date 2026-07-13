ph-1-0-002-er-diagram-ja

# ■ 概要
ManageMe の初期論理 E-R 図を Mermaid で定義する。

現在の英語版機能要件をもとに、プロジェクト、タスク、Document ページ、タスク属性、リファレンス、CSV 出力履歴のデータ関係を整理する。

# ■ 目的
実装前に永続化モデルを明確にし、テーブル、ストア、リポジトリ、タスク画面と Document ページ間の同期処理を設計する際の認識齟齬を減らす。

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

# ■ 補足
* `PROJECT` は、タスク、Document ページ、タスク属性、リファレンス、CSV 出力履歴のルートワークスペースとして扱う。
* `TASK` は必ず 1 つの `PROJECT` に所属する。
* `TASK.parent_task_id` は親子課題の関係を表す。循環参照と孫より深い階層はアプリケーション側の検証で禁止する。
* `TASK` と `DOCUMENT_PAGE` は 1 対 1 の関係とする。Document ページは対応するタスクなしでは作成できない。
* `BUCKET`、`MILESTONE`、`CATEGORY`、`TAG`、`REFERENCE` はプロジェクト単位で管理する。
* `TASK_TAG` と `TASK_REFERENCE` は多対多関係を表す中間エンティティとする。
* `CSV_EXPORT` は出力履歴を記録する。出力ファイルの内容はプロジェクトとタスクのデータから生成する。
