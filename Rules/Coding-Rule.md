# コーディングルール

すべての文書およびソースコードは UTF-8 で保存する。

英語版: [Coding-Rule-eng.md](./Coding-Rule-eng.md)

## 1. 目的

本書は ManageMe の実装・修正・レビューにおける共通基準を定める。人間の開発者だけでなく Codex がコードを生成、変更、レビューするときにも参照し、一貫性、可読性、保守性および性能を確保する。

既存コードを変更するときは本書を原則として適用する。ただし、既存の設計や外部ライブラリの制約と競合する場合は、影響範囲を確認し、必要に応じて理由を文書化する。

## 2. 基本方針

- TypeScript と React の型安全性を維持し、理由のない `any`、型アサーション、非 null アサーションを使用しない。
- コンポーネント、関数、フックは単一の責務を持たせ、名前から役割が分かるようにする。
- 重複する処理は、責務が明確になる単位で関数、フック、またはコンポーネントに抽出する。
- 複雑な処理には「何をしているか」ではなく「なぜ必要か」を説明するコメントを付ける。
- 未使用のコード、import、デバッグ出力を残さない。
- 変更範囲を必要最小限にし、既存の利用箇所との互換性を確認する。

## 3. 命名

- React コンポーネント、型、interface、enum: `PascalCase`
- 関数、変数、フック: `camelCase`
- 定数: 原則として `camelCase`。アプリケーション全体で不変の定数は `UPPER_SNAKE_CASE` も可とする。
- カスタムフック: `use` で始める。
- boolean: `is`、`has`、`can`、`should` など、真偽の意味が分かる接頭辞を付ける。
- コンポーネントファイル: exported component と同じ `PascalCase` 名にする。

略語より意味の明確な名称を優先し、同じ概念には同じ語を使用する。

## 4. TypeScript と関数

公開関数、コンポーネントの Props、共有データには明示的な型を定義する。型推論で明確なローカル変数には、冗長な型注釈を付けなくてよい。

### 4.1 引数の定義

引数が複数ある場合、各引数の定義（引数名と引数型）を必ず別の行に記述する。1 行に複数の引数を並べない。戻り値の型も公開関数では明示する。

```ts
// Good
function updateTask(
  taskId: string,
  title: string,
  completed: boolean,
): Promise<void> {
  // ...
}

// Bad
function updateTask(taskId: string, title: string, completed: boolean) {
  // ...
}
```

Props やオプションオブジェクトの各プロパティについても、プロパティ名と型を 1 項目ずつ別の行に記述する。

```ts
type TaskEditorProps = {
  taskId: string;
  initialTitle: string;
  onSave: (title: string) => Promise<void>;
};
```

引数が 1 個だけで短く明確な場合は、1 行で記述してよい。引数が増えやすい処理や同じプリミティブ型が続く処理には、名前付きのオブジェクト引数を優先する。

## 5. React / JSX

- コンポーネントの render は副作用を持たせない。通信、購読、DOM 連携などは適切なイベントハンドラーまたは `useEffect` に置く。
- state は、それを必要とする最も狭いコンポーネントに配置する。
- state から計算できる値を別の state として保持しない。
- 配列要素には、並べ替えや追加後も安定する一意な `key` を使用する。配列 index は原則使用しない。
- JSX 内に長い条件分岐や変換処理を直接書かず、意味のある変数、関数、または子コンポーネントへ分離する。
- `useMemo`、`useCallback`、`React.memo` は常用せず、再レンダリング範囲や計算コストを確認したうえで使用する。

### 5.1 `jsx.element` の構成

画面を構成する JSX element は、次の階層で整理する。

```text
page
└─ parts-layout
   └─ parts
```

- `page`: ルーティング対象となる画面。データ取得、画面単位の状態、parts-layout の組み合わせを担当する。
- `parts-layout`: レイアウトによって複数の `parts` をまとめた集合。ドロップダウンメニュー、テーブル、フォーム、ツールバーなどを担当する。
- `parts`: ボタン、入力欄、メニュー項目、テーブルセルなど、個々の対話要素または最小の表示要素を担当する。

`page` に個々の対話要素の詳細を集中させない。再利用性だけを理由に過度に分割せず、責務、状態の境界、再レンダリング範囲を基準に分割する。

推奨する配置例:

```text
src/pages/ProjectPage/
├─ ProjectPage.tsx                 # page
├─ ProjectTable/                   # parts-layout
│  ├─ ProjectTable.tsx
│  ├─ ProjectTableRow.tsx          # parts
│  └─ ProjectNameInput.tsx         # parts
└─ ProjectActionsMenu/             # parts-layout
   ├─ ProjectActionsMenu.tsx
   └─ DeleteProjectMenuItem.tsx    # parts
```

## 6. 入力時の再レンダリング

テキストを 1 文字入力するたびに画面全体が再レンダリングされないよう、入力中の値をページ全体の state または広域 Context / Store に置かない。

具体的には次の方法を採用する。

1. 入力欄を `parts` コンポーネントとして分離する。
2. 入力中の値は、その入力コンポーネント内のローカル state（`useState`）で管理する。入力値を即時に React の表示へ反映する必要がなければ、非制御入力と `useRef` を使用してもよい。
3. 親、Context、Zustand、バックエンドへは、`blur`、送信、確定操作の時点で確定値だけを渡す。リアルタイム検索など逐次通知が必要な場合は debounce し、確定前の高頻度な更新を抑える。
4. 入力と無関係な重い領域は子コンポーネントへ分離する。必要な場合のみ `React.memo` を使い、object、array、callback の Props は参照が毎回変わらないようにする。

```tsx
type TitleInputProps = {
  initialValue: string;
  onCommit: (value: string) => void;
};

const TitleInput = React.memo(function TitleInput({
  initialValue,
  onCommit,
}: TitleInputProps) {
  const [draft, setDraft] = useState(initialValue);

  return (
    <input
      value={draft}
      onChange={(event) => setDraft(event.target.value)}
      onBlur={() => onCommit(draft)}
    />
  );
});
```

この例ではキー入力で再レンダリングされる範囲は `TitleInput` に限定され、ページ側は `onBlur` による確定時だけ更新される。`React.memo` だけでは、state をページに置いたままの画面全体の再レンダリングは解決できないため、最初に state の配置を狭める。

## 7. 状態管理とデータ更新

- UI 内だけで完結する一時的な state はコンポーネント内に置く。
- 複数の離れた領域で共有する state だけを Context または Zustand に置く。
- Store を購読するときは必要な値だけを selector で取得し、Store 全体を購読しない。
- 永続化や通信の失敗を握りつぶさず、ユーザーが復旧できるエラー状態を用意する。
- 非同期処理では多重送信、古いレスポンスによる上書き、アンマウント後の更新を考慮する。

## 8. スタイルとアクセシビリティ

- 既存の UI コンポーネントと Tailwind の規約を優先し、同じ見た目の実装を重複させない。
- 操作には意味に合った HTML 要素を使い、クリック可能な `div` でボタンを代用しない。
- フォーム要素には識別可能な label を関連付ける。
- キーボード操作、フォーカス表示、色のコントラストを維持する。
- アイコンだけのボタンにはアクセシブルな名前を付ける。

## 9. 品質確認

変更後は、変更内容に応じて次を確認する。

- TypeScript の型チェックおよびプロジェクトの build が成功する。
- 対象画面の主要操作、エラー時、空状態、境界値が正しく動作する。
- React DevTools Profiler またはコンポーネント内の計測により、テキスト入力時に `page` や無関係な parts-layout が再レンダリングされていないことを確認する。
- 新しいロジックには、プロジェクトへテスト環境が導入されている場合、正常系と重要な異常系のテストを追加する。
- 仕様または構成を変更した場合は、関連する Wiki も更新する。
