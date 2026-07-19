# [ph-1-0] Workspace一覧ページ バックエンドロジック

## 概要

本書では、Project一覧ページとLibrary一覧ページで使用するフロントエンドおよびバックエンドのロジックを説明する。

- `src/pages/WorkspaceListPage/ProjectListPage.tsx`
- `src/pages/WorkspaceListPage/LibraryListPage.tsx`
- `src/pages/WorkspaceListPage/workspaceList.tsx`
- `src/pages/TopPage.tsx`

あわせて、Zustand Store、Tauri APIアダプター、Rustコマンド、SQLiteの`WORKSPACE`テーブルについても記載する。

## 目的

Workspace一覧機能は、ProjectとLibraryに対して以下の共通機能を提供する。

- Workspace一覧の表示
- Workspaceの新規作成と複製
- Workspace名の変更
- お気に入り状態の切り替え
- Projectの論理削除
- 表示順の変更
- 現在または新しいタブでの項目表示

ProjectとLibraryは同じ`WORKSPACE`テーブルに保存し、`workspace_type`によって区別する。

## 最新コミットでの変更

コミット`312ce58`では、Topページへ共通Workspace一覧ビューを導入した。

主な変更は以下のとおり。

- Topページの旧`workspaces`タブを`project`と`library`へ分割した。
- Topページを`project`、`library`、`recent`の3タブ構成へ変更した。
- Topページの初期タブを`workspaces`から`project`へ変更した。
- 固定Workspaceサンプル配列とTopページ固有の`WorkspaceItem`を削除した。
- `workspaceList.tsx`から`WorkspaceListView`を分離した。
- Project／Libraryタブは既存のZustand、Tauri、Rust、SQLite経路からレコードを取得する。
- Topページは`WorkspaceListView`を使用するため、Create New、Sort、作成ダイアログを表示しない。
- 専用のProject／Library一覧ページでは、従来どおり完全版`WorkspaceList`がCreate NewとSortを提供する。
- Project／Libraryタブ用の英語・日本語ラベルを追加した。

## アーキテクチャ

```text
ProjectListPage / LibraryListPage --> WorkspaceList
TopPage                         --> WorkspaceListView
                                      |
                                      v
       useWorkspaceStore（Zustand）
                |
                v
          workspaceApi
                |
                v
        Tauri invokeコマンド
                |
                v
      Rust workspaceモジュール
                |
                v
        SQLite WORKSPACEテーブル
```

### 責務分担

| レイヤー | ファイル | 責務 |
|---|---|---|
| ページ設定 | `ProjectListPage.tsx` | 共通一覧をProject用に設定する |
| ページ設定 | `LibraryListPage.tsx` | 共通一覧をLibrary用に設定する |
| Topページタブ | `TopPage.tsx` | 一覧専用のProject／LibraryタブとRecentタブを表示する |
| 一覧専用UI | `workspaceList.tsx`の`WorkspaceListView` | Create New／SortなしでWorkspaceを取得・表示する |
| 完全版一覧ページ | `workspaceList.tsx`の`WorkspaceList` | `WorkspaceListView`へCreate New、Sort、作成ダイアログを追加する |
| 共有状態 | `workspaceStore.ts` | Workspaceデータを保持し、非同期処理を調整する |
| Tauriアダプター | `workspaceApi.ts` | TypeScriptメソッドをTauriコマンドと引数へ対応付ける |
| バックエンド | `src-tauri/src/workspace.rs` | 入力検証とSQLite操作を行う |
| 永続化 | `src-tauri/db/schema.sql` | `WORKSPACE`テーブル、制約、インデックスを定義する |

## Workspace種別

フロントエンドではWorkspace種別を二値で管理する。

| 定数 | 値 | 意味 |
|---|---:|---|
| `WORKSPACE_TYPE.PROJECT` | `0` | Project |
| `WORKSPACE_TYPE.LIBRARY` | `1` | Library |

フロントエンドは、この二値を汎用`list_workspaces`コマンドへ渡す。バックエンドは値が`0`または`1`であることを検証する。

## ページ固有設定

### ProjectListPage

`ProjectListPage`は`WorkspaceList`を以下の値で設定する。

| 項目 | 値 |
|---|---|
| Workspace種別 | `WORKSPACE_TYPE.PROJECT`（`0`） |
| アイコン | `Kanban` |
| 保存するアイコンID | `kanban` |
| 初期説明 | 空文字 |
| 選択時の遷移先 | `project` |
| 新しいタブの遷移先 | `project` |
| 削除メニュー | 表示する |

ラベルと説明には以下のi18nキーを使用する。

- `workspace.projects`
- `workspace.projectDescription`

### LibraryListPage

`LibraryListPage`は`WorkspaceList`を以下の値で設定する。

| 項目 | 値 |
|---|---|
| Workspace種別 | `WORKSPACE_TYPE.LIBRARY`（`1`） |
| アイコン | `BookOpenText` |
| 保存するアイコンID | `book-open-text` |
| 初期説明 | `Project Document for Task Document pages` |
| 選択時の処理 | `name`で特定したDocumentを開く |
| 新しいタブで開く処理 | `name`で特定したDocumentを新しいタブで開く |
| 削除メニュー | 表示しない |

ラベルと説明には以下のi18nキーを使用する。

- `workspace.library`
- `workspace.libraryDescription`

## フロントエンドのデータモデル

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

TypeScriptではcamelCase、Rustではsnake_caseのプロパティ名を使用する。Rust構造体の`#[serde(rename_all = "camelCase")]`により、Tauri境界で相互変換する。

## 一覧取得

`WorkspaceListView`のマウント時に以下を呼び出す。

```text
loadWorkspaces(workspaceType)
```

Zustand Storeは以下の順に処理する。

1. 対象種別が読み込み中か確認する。
2. `force`が`true`でない場合、取得済みの種別に対する重複リクエストを省略する。
3. 対象種別を読み込み中に設定する。
4. 対応するTauri一覧取得コマンドを呼び出す。
5. 共有Store内で対象種別のレコードだけを置き換える。
6. 対象種別を取得済みに設定する。
7. 読み込み中状態を解除する。

APIは、二値の`workspaceType`を指定して`list_workspaces`を呼び出す。バックエンドはその値を`workspace_type`の検索キーとして使用する。

バックエンドでは、`deleted_at`が`NULL`ではないレコードを一覧から除外する。

### 一覧の表示状態

- 読み込み中は`Loading...`を表示する。
- 読み込み完了後にレコードが0件の場合、`workspace.notYetRegistered`を表示する。
- レコードが存在し、Storeにエラーがある場合はエラー内容を表示する。

## 新規作成

作成機能は完全版`WorkspaceList`で提供する。Topページの`WorkspaceListView`では利用できない。

Create Newボタンを押すと、名前入力用ダイアログを開く。

送信前に以下を処理する。

- 名前の前後の空白を除去する。
- 空の名前を拒否する。
- `isCreating`によって二重送信を防止する。
- 処理中はCreateボタンとCancelボタンを無効にする。

フロントエンドで以下の値を生成する。

```text
workspaceId  = crypto.randomUUID()
workspaceKey = "<workspaceType>-<workspaceId>"
```

以下の値は各ページの設定から取得する。

- `workspaceType`
- 入力された名前
- 初期説明
- アイコンID

処理フローは以下のとおり。

```text
WorkspaceList.createItem
  -> store.createWorkspace
  -> workspaceApi.create
  -> invoke("create_workspace")
  -> Rust create_workspace
  -> INSERT INTO WORKSPACE
```

作成成功後は、返却されたWorkspaceをZustand Storeへ追加してダイアログを閉じる。バックエンドまたは接続エラーはダイアログ内に表示する。

## 複製

複製には通常の新規作成と同じ`create_workspace`コマンドを使用する。

フロントエンドでは以下を処理する。

1. `workspace.copyName`で複製名の基礎を作る。
2. 同じWorkspace種別で現在表示中の名前と比較する。
3. 重複する場合は連番を追加する。
4. 新しいUUIDとWorkspaceキーを生成する。
5. 元の説明とアイコンIDをコピーする。
6. 新しいレコードを作成する。

お気に入り状態は明示的にコピーしないため、データベースの初期値を使用する。

## 名前変更

インライン編集の保存時に`updateWorkspace`を呼び出す。

現在の実装では以下の編集可能な状態をまとめて送信する。

- 新しい名前
- 既存の説明
- 既存のアイコンID
- 既存のお気に入り状態

処理フローは以下のとおり。

```text
Item.onSaveEditing
  -> store.updateWorkspace
  -> workspaceApi.update
  -> invoke("update_workspace", { workspaceId, input })
  -> Rust update
  -> UPDATE WORKSPACE
```

バックエンドは名前をトリムして検証し、レコードと`updated_at`を更新して更新後のWorkspaceを返す。論理削除済みのレコードは更新できない。

## お気に入り切り替え

星ボタンを押すと、専用の`toggleFavorite`処理を呼び出す。

Zustand Storeでは以下を処理する。

1. 現在のWorkspaceを検索する。
2. `isFavorite`を反転する。
3. `workspaceId`と新しいお気に入り状態だけを送信する。
4. バックエンドの返却値でStore内の対象Workspaceを置き換える。

処理フローは以下のとおり。

```text
Item.onToggleStar
  -> store.toggleFavorite
  -> workspaceApi.toggleFavorite
  -> invoke("update_workspace", { workspaceId, isFavorite })
  -> Rust update_favorite
  -> UPDATE WORKSPACE
```

変更するカラムは`is_favorite`と`updated_at`だけである。名前、説明、アイコンは変更しない。

## Projectの削除

削除操作はProjectにのみ表示する。Libraryでは削除操作を提供しない。

`delete_workspace`は以下の論理削除を行う。

```sql
UPDATE WORKSPACE
SET deleted_at = <現在のUTC日時>,
    updated_at = <現在のUTC日時>
WHERE workspace_id = ?
  AND workspace_type = 0
  AND deleted_at IS NULL;
```

物理的な`DELETE`文は実行しない。

論理削除の結果は以下のとおり。

- Projectレコードはデータベース内に残る。
- 関連するTask、Document、設定、関連テーブルのレコードを保持する。
- 削除済みProjectは通常の取得・一覧・更新対象から除外する。
- 対象が存在しない、削除済み、またはProject以外の場合は`false`を返す。
- 成功後はZustand Storeから対象Projectを除去し、画面上から非表示にする。

物理削除と復元は現在実装していない。

## 並び替えとお気に入り優先表示

並び替えはフロントエンド内で完結し、データベースへの問い合わせは行わない。

Sort操作は完全版`WorkspaceList`が管理する。Topページを含む`WorkspaceListView`はSort操作を表示せず、渡された順序またはバックエンドの取得順で表示する。

対応する並び替え条件は以下のとおり。

- 名前
- 作成日時
- 更新日時

選択した方向に応じて昇順または降順で並べる。お気に入り優先表示では、お気に入りを先頭に配置した後、名前順で並べる。

並び替え設定はコンポーネントのローカルstateであり、永続化しない。

## データベースを変更しない操作

以下の操作ではテーブルを操作しない。

- 作成ダイアログの開閉
- 並び替え条件の変更
- Zustand Store内でのWorkspace種別フィルタリング
- Workspaceの選択
- 新しいタブで開く
- 現在のURLのコピー
- Loading、未登録、エラー状態の表示
- 作成前のUUID生成

## Tauriコマンド一覧

| 分類 | 操作 | コマンド | 対象ページでの使用 |
|---|---|---|---|
| CREATE | Workspaceを作成 | `create_workspace` | 使用する |
| CREATE | Workspaceを複製 | `create_workspace` | 使用する |
| READ | ID指定取得 | `get_workspace_by_id` | 使用しない |
| READ | キー指定取得 | `get_workspace_by_key` | 使用しない |
| READ | 二値の種別によるWorkspace一覧取得 | `list_workspaces` | 使用する |
| UPDATE | Workspace名・各項目の更新 | `update_workspace` | 使用する |
| UPDATE | お気に入り状態の切り替え | `update_workspace` | 使用する |
| DELETE | Projectの論理削除 | `delete_workspace` | 使用する |

## `update_workspace`の引数モード

Rustコマンドは、相互排他的な2種類の更新モードに対応する。

### 通常更新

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

### お気に入りのみ更新

```ts
{
  workspaceId,
  isFavorite
}
```

両方を指定した場合、またはどちらも指定しなかった場合はエラーになる。

## データベーススキーマ

`WORKSPACE`の主要カラムは以下のとおり。

| カラム | 型 | 説明 |
|---|---|---|
| `workspace_id` | `TEXT` | 主キー |
| `workspace_key` | `TEXT` | 必須、一意 |
| `workspace_type` | `INTEGER` | `0`または`1` |
| `name` | `TEXT` | 必須 |
| `description` | `TEXT` | 必須、初期値は空文字 |
| `icon_id` | `TEXT` | `NULL`を許容 |
| `is_favorite` | `INTEGER` | `0`または`1`で表す真偽値 |
| `created_at` | `TEXT` | 作成日時 |
| `updated_at` | `TEXT` | 最終更新日時 |
| `deleted_at` | `TEXT` | 有効なレコードでは`NULL`、論理削除済みでは削除日時 |

一覧取得には以下のインデックスを使用できる。

```text
idx_workspace_type_deleted_updated_at
```

## 入力検証とエラー処理

バックエンドでは以下を検証する。

- `workspaceId`が空ではないこと
- `workspaceKey`が空ではないこと
- `name`が空ではないこと
- `workspaceType`が`0`または`1`であること
- `update_workspace`に更新モードを1つだけ指定していること

SQLite制約エラーとバックエンド検証エラーは文字列へ変換し、Tauri経由でフロントエンドへ返す。Zustand Storeは最新エラーを`error`へ保存し、呼び出し元へ再スローする。

## データベースマイグレーション

Rustバックエンドは起動時に現在のスキーマを適用する前に、旧開発DBを移行する。

移行対象は以下のとおり。

- 旧Workspaceテーブル名とカラム名
- 関連テーブルの`workspace_id`
- Workspace表示設定
- 不足している`workspace_type`
- 不足している`description`
- 不足している`deleted_at`

スキーマバージョン`8`にはProjectの論理削除対応が含まれる。

## 現在の制約

- Libraryの削除は実装していない。
- 物理削除は実装していない。
- 論理削除済みProjectの復元は実装していない。
- 並び替え設定は永続化しない。
- 複製名の重複判定はフロントエンドに現在存在するレコードだけを対象とする。
- URLコピーはWorkspace固有URLではなく、現在のブラウザまたはWebViewのURLをコピーする。
- Project選択時は共通の`project`へ遷移し、選択したWorkspace IDを渡していない。
- Library選択時はIDではなくWorkspace名を使用する。
- Topページでも同じ変更可能な項目カードを再利用するため、Create NewとSortは非表示だが、名前変更、複製、お気に入り、URLコピー、Project論理削除は利用できる。

## 受け入れ条件

- ProjectとLibrary一覧をTauri経由でSQLiteから取得できる。
- ProjectではWorkspace種別`0`を使用する。
- LibraryではWorkspace種別`1`を使用する。
- 新規作成したWorkspaceが永続化され、一覧へ反映される。
- 複製時に異なるWorkspace IDとキーを生成する。
- 名前変更時にレコードと`updated_at`が更新される。
- お気に入り切り替え時にお気に入り状態と`updated_at`だけが更新される。
- Project削除時に物理削除せず`deleted_at`を設定する。
- 論理削除済みProjectが通常の一覧・取得に表示されない。
- Libraryに削除操作を表示しない。
- 並び替え操作で永続データを変更しない。
- バックエンドエラーがフロントエンドへ伝播する。
