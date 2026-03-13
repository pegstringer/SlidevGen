# Slidev インタラクティブコンポーネント ガイド

## 概要

SlidevGen が提供するカスタム Vue コンポーネント。スライドにインタラクティブな演出を追加する。
プロジェクトの `components/` ディレクトリにファイルを配置すると、slides.md 内で自動的に使用可能になる（インポート不要）。

## セットアップ手順

1. プロジェクトルートに `components/` ディレクトリを作成
2. スキルの `components/` ディレクトリから使用するコンポーネントの `.vue` ファイルを読み取り、プロジェクトの `components/` に書き出す
3. **Slidev サーバーの再起動が必要**（新しいコンポーネントの検出には再起動が必要）
4. DarkModeToggle を使用する場合、ヘッドマターに `colorSchema: auto` が**必須**

```bash
mkdir -p components
# 各 .vue ファイルをプロジェクトの components/ に書き出す
```

## コンポーネント一覧

---

### AutoPlayButton

スライドを自動送りするコントローラー。Play/Pause/Stop の3状態で制御。

**推奨場面**: デモ展示、ブース展示、無人プレゼン

#### Props

| Prop | 型 | デフォルト | 説明 |
|------|------|----------|------|
| `interval` | Number | `5000` | 自動送りの間隔（ミリ秒） |

#### 使い方

```markdown
---
layout: cover
---

# プレゼンタイトル

<AutoPlayButton />

<!-- 間隔を変更する場合 -->
<AutoPlayButton :interval="3000" />
```

#### 動作

- **Play**: クリックするとスライドが `interval` ミリ秒ごとに自動送り
- **Pause**: 再度クリックで一時停止
- **Stop**: 停止ボタンで完全停止
- **間隔設定**: 秒数バッジ（例: `5s`）をクリックすると設定パネルが開き、「−」「+」ボタンで1秒刻みに調整可能（1秒〜30秒）。再生中でも即座に反映される
- v-clicks のアニメーションも1つずつ順次表示される
- 最後のスライドに到達すると自動停止
- プログレスバーで次の送りまでの残り時間を表示

#### 配置位置

画面右下（固定位置）。ナビバーと干渉しない。

---

### DarkModeToggle

ダークモードとライトモードを切り替えるトグルボタン。

**推奨場面**: 全般（会場の照明に合わせて切替）

#### Props

なし

#### 前提条件

**ヘッドマターに `colorSchema: auto` が必須**。`dark` や `light` に固定すると切替が効かない。

```yaml
---
theme: seriph
colorSchema: auto   # ← これが必須
---
```

#### 使い方

```markdown
---
layout: cover
---

# プレゼンタイトル

<DarkModeToggle />
```

#### 動作

- ダークモード時: 太陽アイコン表示（クリックでライトへ）
- ライトモード時: 月アイコン表示（クリックでダークへ）
- ホバーでアイコンが回転アニメーション

#### 配置位置

画面左下（固定位置）。

---

### TypewriterText

テキストが1文字ずつタイプライター風に表示される演出。

**推奨場面**: インパクトスライド、キーメッセージ、デモ演出

#### Props

| Prop | 型 | デフォルト | 説明 |
|------|------|----------|------|
| `text` | String | **必須** | 表示するテキスト |
| `speed` | Number | `50` | 1文字あたりの表示速度（ミリ秒） |
| `delay` | Number | `0` | 開始までの遅延（ミリ秒） |
| `cursor` | Boolean | `true` | カーソルの表示 |

#### 使い方

```markdown
---
layout: center
class: text-center
---

# <TypewriterText text="AIがスライドを自動生成する時代" :speed="80" />

<!-- 遅延付き -->
<div class="text-2xl mt-4">
  <TypewriterText text="このスライドもAIが作りました" :delay="2000" :speed="60" />
</div>
```

#### 動作

- スライドに入った瞬間から文字が1文字ずつ表示
- 全文字表示後はカーソルが点滅
- スライドを離れるとリセットされ、戻ると再度アニメーション

---

### CountdownTimer

カウントダウンタイマー。プレゼン開始前やセクション区切りに使用。

**推奨場面**: 発表開始前、セクション区切り、デモの「お膳立て」

#### Props

| Prop | 型 | デフォルト | 説明 |
|------|------|----------|------|
| `seconds` | Number | `5` | カウントダウンの秒数 |
| `autoAdvance` | Boolean | `false` | 完了後に自動で次のスライドへ進むか |
| `message` | String | `'Start!'` | カウントダウン完了後のメッセージ |

#### 使い方

```markdown
---
layout: center
class: text-center
---

<CountdownTimer :seconds="5" message="Let's Go!" />

<!-- 完了後に自動で次のスライドへ -->
<CountdownTimer :seconds="3" :autoAdvance="true" message="🚀" />
```

#### 動作

- スライドに入った瞬間からカウントダウン開始
- 数字が変わるたびにパルスアニメーション（拡大→縮小）
- 0になると `message` がフェードイン表示
- `autoAdvance: true` の場合、メッセージ表示1.5秒後に自動で次のスライドへ

---

## 組み合わせパターン

### パターン1: フルデモ構成

```markdown
<!-- スライド1: カウントダウン →自動で次へ -->
---
layout: center
---
<CountdownTimer :seconds="3" :autoAdvance="true" message="🚀" />

<!-- スライド2: 表紙（AutoPlayとDarkToggle付き） -->
---
layout: cover
---
# プレゼンタイトル
<AutoPlayButton :interval="5000" />
<DarkModeToggle />

<!-- スライド3: インパクトメッセージ -->
---
layout: center
---
# <TypewriterText text="AIがスライドを作る時代" :speed="80" />
```

### パターン2: シンプル構成

```markdown
---
layout: cover
---
# タイトル
<DarkModeToggle />
```

## 注意事項

- コンポーネントはグローバル登録される（slides.md 内のどのスライドでも使える）
- **AutoPlayButton と DarkModeToggle は固定位置**なので、どのスライドに書いても全スライドで表示される。表紙スライドに1回だけ書けばOK
- TypewriterText と CountdownTimer はスライド個別の位置に配置される
- 新しいコンポーネントを追加した場合、Slidev サーバーの再起動が必要
- `colorSchema: auto` を設定しないと DarkModeToggle が動作しない

## ダーク/ライトモード CSS の注意（重要）

Slidev は `html` 要素に `.dark` クラスを付与/除去してモードを切り替える。**`.light` クラスは存在しない**。

コンポーネントのスタイルを書くときは:
- **デフォルト（クラスなし）= ライトモード用**
- **`:global(.dark)` = ダークモード用のオーバーライド**

```css
/* ライトモード（デフォルト） */
.my-component {
  background: rgba(255, 255, 255, 0.85);
  color: #333;
}

/* ダークモード */
:global(.dark) .my-component {
  background: rgba(255, 255, 255, 0.15);
  color: white;
}
```

**NG**: `:global(.light)` は Slidev では機能しない（マッチしない）
