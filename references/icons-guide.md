# Slidev アイコンリファレンス

## 使い方

Slidevでは [Iconify](https://icon-sets.iconify.design/) のアイコンが使える。
書式: `<{collection}-{icon-name} />`

**前提**: 使用するアイコンセットのパッケージが必要。

```bash
# MDI（Material Design Icons）を使う場合
npm install @iconify-json/mdi
```

## 推奨アイコンセットと必要パッケージ

| コレクション | パッケージ | 特徴 |
|------------|----------|------|
| `mdi-` | `@iconify-json/mdi` | Material Design Icons。種類が最多、汎用的 |
| `carbon-` | `@iconify-json/carbon` | Carbon Icons（IBM）。ビジネス向き |
| `ph-` | `@iconify-json/ph` | Phosphor Icons。モダンで軽量 |
| `logos-` | `@iconify-json/logos` | 企業・技術ロゴ |

## MDI（Material Design Icons）よく使うアイコン一覧

### 人・ユーザー
| 書き方 | 説明 |
|--------|------|
| `<mdi-account />` | ユーザー |
| `<mdi-account-circle />` | ユーザー（丸） |
| `<mdi-account-group />` | グループ |
| `<mdi-account-tie />` | ビジネスパーソン |

### ビジネス・業務
| 書き方 | 説明 |
|--------|------|
| `<mdi-bank />` | 銀行 |
| `<mdi-briefcase />` | ビジネス |
| `<mdi-chart-line />` | 折れ線グラフ |
| `<mdi-chart-bar />` | 棒グラフ |
| `<mdi-chart-pie />` | 円グラフ |
| `<mdi-target />` | ターゲット |
| `<mdi-trophy />` | トロフィー |
| `<mdi-certificate />` | 資格・証明書 |
| `<mdi-presentation />` | プレゼン |

### テクノロジー・開発
| 書き方 | 説明 |
|--------|------|
| `<mdi-robot />` | ロボット・AI |
| `<mdi-code-braces />` | コード |
| `<mdi-github />` | GitHub |
| `<mdi-database />` | データベース |
| `<mdi-cloud />` | クラウド |
| `<mdi-server />` | サーバー |
| `<mdi-api />` | API |
| `<mdi-console />` | ターミナル |
| `<mdi-cellphone />` | モバイル |
| `<mdi-monitor />` | PC |

### アクション・操作
| 書き方 | 説明 |
|--------|------|
| `<mdi-rocket-launch />` | ロケット・ローンチ |
| `<mdi-auto-fix />` | 自動修正・魔法 |
| `<mdi-lightbulb />` | ひらめき |
| `<mdi-magnify />` | 検索 |
| `<mdi-pencil />` | 編集 |
| `<mdi-check-circle />` | チェック |
| `<mdi-close-circle />` | バツ |
| `<mdi-arrow-right />` | 矢印（右） |
| `<mdi-refresh />` | 更新 |
| `<mdi-download />` | ダウンロード |
| `<mdi-upload />` | アップロード |

### コミュニケーション
| 書き方 | 説明 |
|--------|------|
| `<mdi-email />` | メール |
| `<mdi-chat />` | チャット |
| `<mdi-phone />` | 電話 |
| `<mdi-twitter />` | Twitter/X |
| `<mdi-note-text />` | ノート |

### 汎用
| 書き方 | 説明 |
|--------|------|
| `<mdi-home />` | ホーム |
| `<mdi-star />` | 星 |
| `<mdi-heart />` | ハート |
| `<mdi-alert />` | 警告 |
| `<mdi-information />` | 情報 |
| `<mdi-help-circle />` | ヘルプ |
| `<mdi-calendar />` | カレンダー |
| `<mdi-clock />` | 時計 |
| `<mdi-map-marker />` | 位置 |
| `<mdi-school />` | 学校 |
| `<mdi-book />` | 本 |
| `<mdi-cog />` | 設定 |
| `<mdi-lock />` | ロック |
| `<mdi-fire />` | 炎 |
| `<mdi-thumb-up />` | いいね |

## 注意事項

- **存在しないアイコン名を使うとビルドエラーになる**。上記リストから選ぶか、[Iconify](https://icon-sets.iconify.design/mdi/) で検索して確認すること
- アイコン名はケバブケース（`mdi-rocket-launch`）で記述する
- アイコンセットごとにパッケージのインストールが必要
- デフォルトでは `@iconify-json/mdi` のみインストールする（最も汎用的なため）
