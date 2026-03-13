# Slidev テーマ・設定・デモ映え機能ガイド

## テーマ一覧

### seriph（推奨）

エレガントでプロフェッショナルな外観。デモ映えする。

```yaml
---
theme: seriph
---
```

特徴:
- セリフ体のタイトルフォント
- 洗練されたカラースキーム
- cover, section レイアウトが特に美しい

### default

シンプルでクリーンなデザイン。

```yaml
---
theme: default
---
```

### apple-basic

Apple風のミニマルデザイン。

```yaml
---
theme: apple-basic
---
```

## ヘッドマター設定

### 基本設定

```yaml
---
theme: seriph
title: プレゼンタイトル
info: |
  プレゼンの説明文。
  複数行可能。
author: 発表者名
keywords: slidev,presentation
transition: slide-left
mdc: true
---
```

### colorSchema（カラースキーム）

```yaml
---
colorSchema: dark    # ダークモード
colorSchema: light   # ライトモード
colorSchema: auto    # 自動（デフォルト）
---
```

### background（背景）

```yaml
---
background: https://cover.sli.dev
background: /local-image.png
background: '#1a1a2e'
---
```

### class（CSSクラス）

```yaml
---
class: text-center
class: text-white
---
```

## トランジション（ページ切替アニメーション）

### グローバル設定

```yaml
---
transition: slide-left
---
```

### 個別スライド設定

```yaml
---
transition: fade
---
```

### 利用可能なトランジション

| 名前 | 効果 |
|------|------|
| `slide-left` | 左にスライド（推奨） |
| `slide-right` | 右にスライド |
| `slide-up` | 上にスライド |
| `slide-down` | 下にスライド |
| `fade` | フェード |
| `fade-out` | フェードアウト |
| `none` | なし |

### トランジション組み合わせ

```yaml
---
transition: slide-left | slide-right
---
```
進む時は `slide-left`、戻る時は `slide-right`。

## デモ映え機能集

### 1. v-clicks（順次表示）

箇条書きをクリックで1つずつ表示:

```html
<v-clicks>

- ポイント1
- ポイント2
- ポイント3

</v-clicks>
```

### 2. v-mark（マーキング）

テキストに視覚的なマークを付ける:

```html
<!-- 丸で囲む（インパクト大） -->
<span v-mark.circle.red>重要キーワード</span>

<!-- ハイライト -->
<span v-mark.highlight.yellow>注目ポイント</span>

<!-- 下線 -->
<span v-mark.underline.orange>強調テキスト</span>

<!-- ボックス -->
<span v-mark.box.blue>囲み</span>
```

クリック番号指定で段階的マーキング:

```html
<span v-mark.circle.red="3">3クリック目で丸</span>
```

### 3. コードブロック段階ハイライト

````markdown
```ts {2,3|5|all}
function greet(name: string) {
  const greeting = `Hello, ${name}!`  // Step 1
  console.log(greeting)               // Step 1

  return greeting                      // Step 2
}
```
````

### 4. Mermaid図

````markdown
```mermaid
graph LR
  A[入力データ] --> B[AI分析]
  B --> C[スライド生成]
  C --> D[プレビュー]
  D --> E{OK?}
  E -->|Yes| F[完成]
  E -->|No| B
```
````

### 5. トランジション

```yaml
---
transition: slide-left
---
```

### 6. 背景画像・色

```yaml
---
background: '#2B90B6'
class: text-white
---
```

### 7. Iconifyアイコン

```html
<mdi-rocket-launch /> 高速生成
<carbon-document /> ドキュメント
<ph-magic-wand-bold /> 自動変換
```

### 8. CSSクラス（UnoCSS）

```html
<div class="text-3xl font-bold text-blue-500">大きな青文字</div>
<div class="grid grid-cols-2 gap-4">グリッドレイアウト</div>
<div class="mt-8 opacity-70">マージンと透明度</div>
```

## デモに効果的な組み合わせ

### パターン1: 段階的説明

```markdown
---
layout: default
---

# 機能紹介

<v-clicks>

- **入力**: 議事録やテキストを貼り付け
- **分析**: AIが構造を自動解析
- **生成**: Slidev Markdownを出力
- **プレビュー**: ブラウザで即確認

</v-clicks>
```

### パターン2: 強調ポイント

```markdown
---
layout: center
---

# <span v-mark.circle.red>このスライド自体</span>がAIで生成されています
```

### パターン3: 2カラム+Mermaid

````markdown
---
layout: two-cols
layoutClass: gap-16
---

# 仕組み

テキストを入力するだけで
スライドが自動生成されます

::right::

```mermaid
graph TD
  A[テキスト入力] --> B[AI分析]
  B --> C[Markdown生成]
  C --> D[Slidevレンダリング]
```
````
