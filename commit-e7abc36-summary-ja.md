# 最新コミットの概要

## コミット情報

- コミット：`e7abc36614a8e13e916f1e6b2b107280b5c6bac5`（`e7abc36`）
- 件名：`DOCUMENTS`テーブルを操作するCRUD処理を実装
- 作成者：komolemo
- 日時：2026年7月20日 23:14:18（JST）
- 変更規模：7ファイル、556行追加、122行削除

## 概要

このコミットでは、DocumentとTaskに関するSQLiteのデータモデルを拡張し、
`order_hint`による文字列ベースの並び順管理を導入しました。また、既存の
データベースからデータを保持したまま移行するためのマイグレーションを
追加しました。

## データベーススキーマの変更

### DocumentとTaskの関連

- `TASKS`に`description TEXT NOT NULL DEFAULT ''`を追加しました。
- Document内に埋め込まれたTaskブロックを表す
  `DOCUMENT_TASK_REFERENCES`を追加しました。
- 異なる`block_id`を使用することで、同じDocument内に同じTaskを複数回
  配置できます。
- DocumentおよびTaskの検索に必要なインデックスと、カスケード削除を行う
  外部キーを追加しました。

### 並び順管理

- 専用のORDERテーブルを維持しました。
- `BUCKET_ORDER`、`MILESTONE_ORDER`、`TASK_BOARD_ORDER`の整数型
  `display_order`を、次の定義に変更しました。

  ```sql
  order_hint TEXT NOT NULL COLLATE BINARY
  ```

- ルートDocumentおよび親Document内の子Documentの並び順を管理する
  `DOCUMENT_ORDER`を追加しました。
- Documentの作成時に、ルート用の`DOCUMENT_ORDER`レコードを自動作成する
  トリガーを追加しました。
- `order_hint`のバイナリ順による検索に対応した、コンテキスト単位の
  インデックスを追加しました。
- SQLiteのスキーマバージョンを15から17へ更新しました。

## マイグレーションの変更

- `TASKS.description`を追加する冪等なマイグレーションを追加しました。
- 従来の整数型ORDERテーブルを再構築し、その値を20桁のゼロ埋め文字列へ
  変換するマイグレーションを追加しました。
- 変換時にも、既存のBucket、MilestoneおよびTaskボードの並び順レコードを
  維持します。
- 現行スキーマを適用する前に新しいマイグレーションが実行されるよう、
  アプリケーションの起動処理へ登録しました。
- 古いデータベースへ`TASKS.description`を追加できるよう、開発用の
  スキーマ適用ヘルパーを更新しました。

## バックエンド動作の変更

- BucketとMilestoneの取得処理は、`order_hint`のバイナリ順でソートし、
  同じ値の場合は各IDをタイブレーカーとして使用します。
- BucketとMilestoneの作成時には、現在の末尾項目より後ろになる
  `order_hint`を追加します。
- 並べ替え時には、対象のORDERレコードを正規化されたゼロ埋め文字列で
  更新します。既存APIの`displayOrder`レスポンスとの互換性は維持します。
- Documentツリーの取得処理は、ルートと子要素の並び順に
  `DOCUMENT_ORDER`を使用します。
- Documentの移動時には、階層関係と`DOCUMENT_ORDER`のコンテキストおよび
  `order_hint`を同一トランザクション内で更新します。

## 追加・更新されたテスト

- 4種類すべてのORDERテーブルが存在し、`order_hint`が
  `TEXT NOT NULL COLLATE BINARY`として定義されていることを検証します。
- 整数型の並び順から、データを失わず冪等に移行できることを検証します。
- 新しい`order_hint`形式によってMilestoneの並び順を補完できることを
  検証します。
- `TASKS.description`を冪等に追加し、既存レコードを補完できることを
  検証します。
- 異なるブロックIDを使用して、1つのDocument内に同じTaskを複数回
  配置できることを検証します。

## 変更されたファイル

- `src-tauri/db/schema.sql`
- `src-tauri/db/apply_schema.py`
- `src-tauri/src/database_migrations.rs`
- `src-tauri/src/lib.rs`
- `src-tauri/src/document.rs`
- `src-tauri/src/bucket.rs`
- `src-tauri/src/milestone.rs`
