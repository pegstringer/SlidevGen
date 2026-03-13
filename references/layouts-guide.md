# Slidev レイアウト一覧ガイド

## レイアウトの指定方法

フロントマターで `layout` を指定する:

```markdown
---
layout: center
---
```

## レイアウト一覧

### cover（表紙）

プレゼンの1枚目に使用。タイトルスライド。

```markdown
---
layout: cover
background: https://cover.sli.dev
---

# プレゼンタイトル

サブタイトルや発表者名

<div class="abs-br m-6 text-xl">
  発表者名 / 2026.03.13
</div>
```

### default（デフォルト）

最も基本的なレイアウト。通常のコンテンツに使用。

```markdown
---
layout: default
---

# タイトル

- ポイント1
- ポイント2
- ポイント3
```

### center（中央寄せ）

テキストを画面中央に配置。インパクトのある一言に最適。

```markdown
---
layout: center
---

# このスライド自体がClaude Codeで作られています
```

### two-cols（2カラム）

左右2カラムレイアウト。比較や説明+図に最適。

```markdown
---
layout: two-cols
layoutClass: gap-16
---

# 左カラムのタイトル

左側の内容を書く

- ポイント1
- ポイント2

::right::

# 右カラムのタイトル

右側の内容を書く

- ポイントA
- ポイントB
```

**スロット**: `::right::` で右カラムの開始を指定。

### two-cols-header（2カラム+ヘッダー）

ヘッダー付きの2カラムレイアウト。

```markdown
---
layout: two-cols-header
---

# 共通タイトル

::left::

左側の内容

::right::

右側の内容
```

### image-right（右画像）

左にテキスト、右に画像を配置。

```markdown
---
layout: image-right
image: /path/to/image.png
---

# タイトル

テキスト内容をここに書く。
画像が右側に表示される。
```

### image-left（左画像）

左に画像、右にテキスト。

```markdown
---
layout: image-left
image: /path/to/image.png
---

# タイトル

テキスト内容をここに書く。
画像が左側に表示される。
```

### image（全画面画像）

画像を背景全体に表示。

```markdown
---
layout: image
image: /path/to/image.png
backgroundSize: cover
---

# オーバーレイテキスト
```

### section（セクション区切り）

大きなセクション区切りに使用。

```markdown
---
layout: section
---

# セクション名

サブテキスト
```

### statement（声明）

大きなテキストで主張を表示。

```markdown
---
layout: statement
---

# 重要なメッセージをここに
```

### fact（ファクト）

数字やデータを大きく表示。

```markdown
---
layout: fact
---

# 100%
自動生成されたスライド
```

### quote（引用）

引用文を表示。

```markdown
---
layout: quote
---

# "最良のプレゼンツールは、コンテンツに集中できるものだ"

--- 誰かの名言
```

### end（エンディング）

プレゼンの最後に使用。

```markdown
---
layout: end
---

Thank you!
```

### iframe（埋め込み）

Webページを埋め込む。

```markdown
---
layout: iframe
url: https://example.com
---
```

## レイアウト選択ガイド

| 用途 | 推奨レイアウト |
|------|--------------|
| 表紙 | cover |
| 通常の説明 | default |
| インパクト文 | center, statement |
| 比較・対比 | two-cols |
| 説明+画像 | image-right, image-left |
| セクション区切り | section |
| 数字・データ | fact |
| 引用 | quote |
| 最終スライド | end, center |
