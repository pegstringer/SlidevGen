# Slidev Markdown記法リファレンス

## スライド区切り

`---` を独立した行に書くとスライドが区切られる。

```markdown
# スライド1

内容

---

# スライド2

内容
```

## フロントマター

各スライドの先頭にYAMLフロントマターを書ける。1枚目はヘッドマター（グローバル設定）。

```markdown
---
theme: seriph
title: プレゼンタイトル
transition: slide-left
mdc: true
---
```

個別スライドのフロントマター:

```markdown
---
layout: center
class: text-white
background: /image.png
---
```

## v-click / v-clicks（クリックアニメーション）

### v-click（個別要素）

```html
<v-click>

この内容はクリックで表示される

</v-click>

<div v-click>ディレクティブとしても使える</div>
```

### v-clicks（複数要素を順次表示）

```html
<v-clicks>

- アイテム1
- アイテム2
- アイテム3

</v-clicks>
```

ネストリスト対応:

```html
<v-clicks depth="2">

- 親アイテム1
  - 子アイテム1.1
  - 子アイテム1.2
- 親アイテム2

</v-clicks>
```

## v-mark（テキストマーキング）

Rough Notationを使ったインラインマーク。

```html
<!-- 下線 -->
<span v-mark.underline.orange>テキスト</span>

<!-- 丸で囲む -->
<span v-mark.circle.red>重要</span>

<!-- ハイライト -->
<span v-mark.highlight.yellow>注目ポイント</span>

<!-- ボックス -->
<span v-mark.box.blue>囲み</span>

<!-- 取り消し線 -->
<span v-mark.strike-through.red>削除</span>
```

クリックで順次表示する場合:

```html
<span v-mark.highlight.yellow="2">2回目のクリックでハイライト</span>
```

## コードブロック

### 基本

````markdown
```ts
console.log('Hello')
```
````

### 行ハイライト

````markdown
```ts {2,3}
const a = 1
const b = 2  // ハイライト
const c = 3  // ハイライト
```
````

### 段階的行ハイライト（クリックで切替）

````markdown
```ts {2,3|5|all}
function example() {
  const a = 1  // 最初にハイライト
  const b = 2  // 最初にハイライト

  return a + b  // 次のクリックでハイライト
}
```
````

### 行番号表示

````markdown
```ts {2,3} {lines:true, startLine:5}
// 行番号付きで表示
const x = 1
const y = 2
```
````

## Mermaid図

````markdown
```mermaid
graph LR
  A[入力] --> B{判断}
  B -->|Yes| C[処理A]
  B -->|No| D[処理B]
  C --> E[出力]
  D --> E
```
````

````markdown
```mermaid
sequenceDiagram
  Alice->>Bob: リクエスト
  Bob-->>Alice: レスポンス
```
````

````markdown
```mermaid
flowchart TD
  A[開始] --> B[処理1]
  B --> C[処理2]
  C --> D[終了]
```
````

## LaTeX数式

インライン: `$E = mc^2$`

ブロック:

```markdown
$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
```

## コメント（非表示）

```html
<!-- このコメントはスライドに表示されない -->
```

## HTMLとVueコンポーネント

スライド内でHTMLとVueコンポーネントが使える:

```html
<div class="flex gap-4">
  <div class="flex-1">左カラム</div>
  <div class="flex-1">右カラム</div>
</div>
```

## アイコン（Iconify）

```html
<mdi-account /> ユーザー名
<carbon-logo-github /> GitHub
<uil-presentation-play /> プレゼン
<ph-rocket-launch-bold /> ロケット
```

書式: `<{collection}-{icon-name} />`

よく使うコレクション:
- `mdi-` : Material Design Icons
- `carbon-` : Carbon Icons
- `uil-` : Unicons Line
- `ph-` : Phosphor Icons
- `logos-` : ロゴアイコン
