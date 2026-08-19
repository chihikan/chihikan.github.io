# 設備PROシリーズ

設備工事の現場作業を効率化する計算ツール群への共通入口サイトです。

公開URL: https://chihikan.github.io/

## 掲載アプリ

- [配管勾配計算 Pro](https://chihikan.github.io/pipe-slope-calculator-pro/) — 汚水・雨水配管の勾配、レベル測定、始点・終点高さ、計算表を管理します。
- [パイプカット計算](https://chihikan.github.io/pipe-cut-calc/) — 配管加工時に必要な切断寸法を、現場で簡単に計算します。

## 構成

- `index.html` — 入口ページ本体（外部CSS/JS・広告・解析ツールなし、単一ファイルの静的サイト）
- `.nojekyll` — GitHub PagesでのJekyll処理を無効化するための空ファイル

ビルド作業は不要です。`main`ブランチへのpushでそのままGitHub Pagesに反映されます。

## 新しいアプリを追加する場合

`index.html` 内の `<section class="apps">` に `<article class="card">...</article>` のブロックを
1つ追加すれば、レスポンシブレイアウト（PC 2列 / スマホ1列）に自動で収まります。
