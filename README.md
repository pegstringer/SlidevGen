# SlidevGen

Claude Code のカスタムスキルとして動作する、Slidev スライド自動生成ツールです。

文書データ（議事録、企画書、メモ等）を入力すると、[Slidev](https://sli.dev/) Markdown 形式のスライドを自動生成し、ブラウザ（localhost:3030）でプレビューできます。

## 主な機能

- **文書からスライド自動生成** — テキストやファイルを渡すだけで、構成・レイアウト・アニメーション付きのスライドを作成
- **豊富なレイアウト** — cover / section / two-cols / center など、内容に応じた最適なレイアウトを自動選択
- **デモ映え演出** — v-clicks（順次表示）、v-mark（ハイライト・下線・丸囲み）、Mermaid 図、コード行ハイライト
- **インタラクティブコンポーネント** — AutoPlay、ダークモード切替、タイプライター効果、カウントダウンタイマー
- **ライブプレビュー** — Slidev dev サーバーでホットリロード、修正が即座に反映

## ワークフロー

```
環境確認 → 入力受付・ヒアリング → アウトライン提示 → slides.md 生成 → プレビュー → 修正サイクル
```

## ディレクトリ構成

```
SlidevGen/
├── SKILL.md                  # スキル定義（Claude Code が読み込む）
├── components/               # Vue コンポーネントテンプレート
│   ├── AutoPlayButton.vue    #   スライド自動送り
│   ├── CountdownTimer.vue    #   カウントダウン演出
│   ├── DarkModeToggle.vue    #   ダーク/ライトモード切替
│   └── TypewriterText.vue    #   タイプライター効果
├── references/               # Slidev リファレンス
│   ├── slidev-syntax.md      #   Markdown 記法
│   ├── layouts-guide.md      #   レイアウト一覧
│   ├── theme-config.md       #   テーマ設定
│   ├── icons-guide.md        #   アイコン一覧
│   └── components-guide.md   #   コンポーネントガイド
└── examples/
    └── sample-slides.md      # サンプルスライド
```

## 使い方

### 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) がインストール済みであること
- Node.js v18 以上

### セットアップ

1. このリポジトリをクローン
2. Claude Code のスキルディレクトリに配置、または `CLAUDE.md` からスキルとして参照

### スライド生成

Claude Code に以下のように指示するだけです:

```
/SlidevGen

以下の議事録からスライドを作ってください。

[議事録テキストを貼り付け]
```

アウトライン確認後、`slides.md` が生成され、`http://localhost:3030` でプレビューできます。

## ライセンス

MIT
