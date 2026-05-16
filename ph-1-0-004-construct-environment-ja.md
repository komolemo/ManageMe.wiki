ph-1-0-003-construct-environment-ja

# [ph-1-0] 環境構築

# ■ 概要
ManageMe の初期開発環境を構築する。

対象フレームワークとライブラリは以下とする。

# framework
* Tauri
* React

## libraries
### design
* shadcn/UI
  * Radix UI based components
* Tailwind CSS

### State Management
* Zustand

# ■ 目的
Tauri デスクトップアプリとして ManageMe を実装するために、UI コンポーネント、スタイリング、状態管理の基盤を整える。

# ■ ブランチ名
`feature/construct-environment`

# ■ npm コマンド
```ps
npm install zustand
npm install @radix-ui/react-slot class-variance-authority clsx tailwind-merge lucide-react
npm install -D tailwindcss @tailwindcss/vite
npx shadcn@latest init
```

# ■ 子課題
- [x] Tailwind CSS を導入し、グローバルスタイルを設定する
- [x] shadcn/UI の初期設定を行う
- [x] Radix UI を利用できる状態にする
- [x] Zustand を導入し、状態管理用ストアの初期構成を作成する
- [x] Tauri とフロントエンドの開発起動手順を確認する

# ■ 受け入れ条件
* アプリケーションを開発モードで起動できる
* Tailwind CSS のスタイルが適用できる
* shadcn/UI と Radix UI のコンポーネントを追加できる
* Zustand のストアをアプリケーションから参照できる
