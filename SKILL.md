---
name: SlidevGen
description: 文書データ（議事録、テキスト、ファイル等）を入力すると、Slidev Markdownを自動生成してブラウザ(localhost:3030)でプレビューできるスキル。スライド作成、プレゼン資料生成、Slidevスライド自動生成時に使用。
---

# SlidevGen - Slidev スライド自動生成スキル

文書データ（議事録、企画書、メモ、テキスト等）を入力すると、Slidev Markdown形式のスライドを自動生成し、ブラウザでプレビューできる。

## ワークフロー

```
Step 0: 環境確認（Node.js、Slidevプロジェクト有無）
  ↓
Step 1: 入力受付（文書データの貼り付け or ファイルパス指定）+ 簡易ヒアリング
  ↓
Step 2: 文書分析 → アウトライン提示 → ユーザー確認
  ↓
Step 3: slides.md 生成（テーマ・レイアウト・アニメーション活用）
  ↓
Step 4: devサーバー起動・プレビュー案内（localhost:3030）
  ↓
Step 5: 修正サイクル（フィードバック → slides.md編集 → ホットリロード自動反映）
```

---

## Step 0: 環境確認（必須）

### Node.js確認

```bash
node --version
```

Node.js v18以上が必要。

### PDF入力への対応

入力がPDFファイルの場合、テキスト抽出に `poppler` が必要。未インストールなら:

```bash
# macOS
brew install poppler

# または Python venv + pypdf でも可
python3 -m venv /tmp/pdf-env && source /tmp/pdf-env/bin/activate && pip install pypdf
```

### Slidevプロジェクト確認

ユーザーの作業ディレクトリに `package.json` があり、`@slidev/cli` が依存に含まれているか確認する。

```bash
ls package.json 2>/dev/null && cat package.json | grep -q "slidev" && echo "Slidevプロジェクト検出" || echo "Slidevプロジェクト未検出"
```

**プロジェクトが未検出の場合**、以下でセットアップ:

```bash
# package.json作成
cat > package.json << 'EOF'
{
  "name": "slidev-presentation",
  "private": true,
  "scripts": {
    "dev": "slidev",
    "build": "slidev build",
    "export": "slidev export"
  },
  "dependencies": {
    "@slidev/cli": "latest",
    "@slidev/theme-seriph": "latest",
    "@iconify-json/mdi": "latest"
  }
}
EOF
npm install
```

**プロジェクトが検出済みの場合**、アイコンパッケージの有無を確認:

```bash
cat package.json | grep -q "iconify-json/mdi" && echo "アイコンパッケージあり" || (echo "アイコンパッケージ追加" && npm install @iconify-json/mdi --save)
```

---

## Step 1: 入力受付と簡易ヒアリング

### 入力方法

ユーザーに以下の形式で入力を受け付ける:

1. **テキスト貼り付け** - 議事録、企画書、メモ等をそのまま貼り付け
2. **ファイルパス指定** - ファイルを読み込んで内容を取得

### 簡易ヒアリング（最小限）

文書データから読み取れない場合のみ、以下を確認:

```
スライド作成にあたって確認させてください:

1. **対象者**: 誰に向けたプレゼンですか？（例: チームメンバー、経営層、勉強会参加者）
2. **発表時間**: 何分程度ですか？（目安: 5分=5-8枚、10分=8-12枚、20分=15-20枚）
3. **テーマ/デザイン**: 好みはありますか？（デフォルト: seriph）
   - seriph: エレガント・上品
   - default: シンプル・クリーン
   - apple-basic: Apple風ミニマル
```

**ポイント**: 文書から対象者・目的が明確な場合は自動判断し、確認のみ行う。

---

## Step 2: 文書分析とアウトライン

### 分析プロセス

1. 文書の主題・目的を特定
2. キーメッセージを抽出（3-5個）
3. 論理構造を把握（導入→本題→まとめ）
4. 図解化できるポイントを特定（フロー、比較、構成図）

### アウトライン提示

```markdown
## スライド構成案（全X枚）

1. **表紙** (cover) - タイトル、サブタイトル、発表者名
2. **アジェンダ/目次** (default) - 全体の流れ
3. **[セクション名]** (section) - セクション区切り
4. **[内容]** (default/two-cols/center) - 本題
   ...
N. **まとめ/Thank you** (center/end) - クロージング

この構成でよろしいですか？変更があればお知らせください。
```

**ユーザーが承認したら** Step 3へ進む。

---

## Step 3: slides.md 生成

### ★★★ 生成ルール（必須）★★★

**リファレンスファイルを必ず参照すること:**
- `references/slidev-syntax.md` - Markdown記法の詳細
- `references/layouts-guide.md` - レイアウト一覧と使い方
- `references/theme-config.md` - テーマ設定とデモ映え機能
- `references/icons-guide.md` - アイコン一覧（**存在しないアイコン名はビルドエラーになるため、必ずこのリストから選ぶこと**）
- `references/components-guide.md` - インタラクティブコンポーネント（AutoPlay・DarkMode切替・タイプライター・カウントダウン）

### ヘッドマター（1枚目のフロントマター）

```yaml
---
theme: seriph
title: '[タイトル]'
info: '[説明文]'
transition: slide-left
mdc: true
colorSchema: auto
---
```

**注意**: `colorSchema: auto` は DarkModeToggle コンポーネントの動作に必須。`dark` や `light` に固定すると切替が効かない。

### スライド生成の原則

1. **1スライド1メッセージ**: 情報を詰め込みすぎない
2. **レイアウトを活用**: 内容に応じて最適なレイアウトを選択
3. **アニメーション活用**: `v-clicks` で箇条書きを順次表示、`v-mark` でハイライト
4. **視覚要素**: Mermaid図、コードブロック、アイコンを適度に使用
5. **トランジション**: `transition: slide-left` をデフォルトに

### デモ映え機能（積極使用）

| 機能 | 書き方 | 効果 |
|------|--------|------|
| v-clicks | `<v-clicks>` で囲む | 箇条書きを順次表示 |
| v-mark circle | `<span v-mark.circle.red>テキスト</span>` | テキストを丸で囲む |
| v-mark highlight | `<span v-mark.highlight.yellow>テキスト</span>` | ハイライト |
| v-mark underline | `<span v-mark.underline.orange>テキスト</span>` | 下線 |
| コード行ハイライト | ` ```ts {2,3\|5\|all} ` | 行を段階的にハイライト |
| Mermaid図 | ` ```mermaid ` | フローチャート等 |
| トランジション | `transition: slide-left` | ページ切替アニメーション |
| AutoPlayButton | `<AutoPlayButton />` | スライド自動送り（play/pause/stop） |
| DarkModeToggle | `<DarkModeToggle />` | ダーク/ライトモード切替 |
| TypewriterText | `<TypewriterText text="..." />` | タイプライター効果 |
| CountdownTimer | `<CountdownTimer :seconds="5" />` | カウントダウン演出 |

### インタラクティブコンポーネントのセットアップ

デモ・勉強会・meetup 向けのスライドを生成する場合、インタラクティブコンポーネントをセットアップする。

1. プロジェクトに `components/` ディレクトリを作成
2. スキルの `components/` ディレクトリにある `.vue` ファイルを読み取り、プロジェクトの `components/` に書き出す
3. `references/components-guide.md` を参照して、適切なスライドにコンポーネントを配置

```bash
mkdir -p components
# スキルの components/ から各 .vue ファイルを読み取り、プロジェクトの components/ に書き出す
```

**配置の基本ルール:**
- `<AutoPlayButton />` と `<DarkModeToggle />` は**表紙スライドに1回だけ書く**（固定位置で全スライドに表示される）
- `<TypewriterText>` と `<CountdownTimer>` は使いたいスライドごとに配置
- **コンポーネントを追加した場合は Slidev サーバーの再起動が必要**

### 出力先

```bash
# slides.md をプロジェクトルートに書き出す
# 既存ファイルがある場合はユーザーに確認してから上書き
```

---

## Step 4: devサーバー起動・プレビュー案内

### サーバー起動

**重要**: Slidevは非インタラクティブシェル（stdinが閉じた状態）で起動するとプロセスが即終了する。
必ず以下の方法で起動すること:

```bash
# ポート3030が使用中なら先に停止
lsof -ti:3030 | xargs kill 2>/dev/null

# stdinを維持してバックグラウンド起動（tail -f で stdin を開いたままにする）
tail -f /dev/null | npx slidev --open false --port 3030 > /tmp/slidev.log 2>&1 &

# 起動確認（数秒待つ必要あり）
sleep 8 && curl -s -o /dev/null -w "%{http_code}" http://localhost:3030
```

**NGパターン（これだと即終了する）:**
```bash
# NG: バックグラウンド起動だけではstdinが閉じて終了する
npx slidev --open false &
# NG: nohupでも同様
nohup npx slidev --open false &
```

### ユーザーへの案内

```
スライドが生成されました！

**プレビュー**: http://localhost:3030
**プレゼンモード**: http://localhost:3030/presenter

ブラウザで上記URLを開いてください。
スライドの修正を行うと、ホットリロードで自動的に反映されます。
```

**注意**: すでにサーバーが起動中の場合は再起動不要（ホットリロードが効く）。

---

## Step 5: 修正サイクル

### 修正の受付

ユーザーからのフィードバックに基づき、`slides.md` を編集する。

**修正パターン例:**
- 「3枚目の内容を変えたい」→ 該当スライドのコンテンツを編集
- 「もう少しアニメーションを増やしたい」→ v-clicks/v-markを追加
- 「図を追加したい」→ Mermaid図やレイアウト変更
- 「スライドの順番を入れ替えたい」→ スライドブロックを移動
- 「デザインを変えたい」→ テーマやcolorSchemaを変更

### 修正後の確認

```
修正しました。ブラウザを確認してください（ホットリロードで自動反映されます）。

他に修正はありますか？
```

---

## 出力形式

```
## スライド生成完了

**ファイル**: [slides.mdのパス]
**プレビュー**: http://localhost:3030
**プレゼンモード**: http://localhost:3030/presenter
**スライド枚数**: X枚

### 使用した機能
- テーマ: [テーマ名]
- レイアウト: [使用レイアウト一覧]
- アニメーション: [使用アニメーション]
```

---

## 参照ファイル

| ファイル | 内容 |
|---------|------|
| `references/slidev-syntax.md` | Markdown記法リファレンス |
| `references/layouts-guide.md` | レイアウト一覧と使い方 |
| `references/theme-config.md` | テーマ設定とデモ映え機能 |
| `references/icons-guide.md` | アイコン一覧と使い方（**必須参照**） |
| `references/components-guide.md` | インタラクティブコンポーネント |
| `components/*.vue` | Vue コンポーネントテンプレート（プロジェクトにコピーして使用） |
| `examples/sample-slides.md` | サンプルスライド |
