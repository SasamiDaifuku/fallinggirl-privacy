# fallinggirl-privacy

iOS / Android アプリ **FallingGirl** のプライバシーポリシー公開用リポジトリ。

公開URL: https://sasamidaifuku.github.io/fallinggirl-privacy/

## このリポジトリの役割

App Store Connect に登録するプライバシーポリシーURL、およびアプリ内の
「プライバシーポリシー」ボタンのリンク先を提供する。

App Store Review Guideline 5.1.2(i) では、アプリからアクセスするWebコンテンツで
トラッキングCookieを収集する場合、App Tracking Transparency の許可取得が必要になる。
本アプリはATTを実装せず追跡も行わないため、**リンク先のページも追跡を行わないこと**が
必須条件になる。

## 変更時のルール

`index.html` に以下を持ち込まないこと。

- `<script>`（アクセス解析、広告、タグマネージャを含む）
- 外部ホストの CSS / フォント / 画像
- Cookie を設置するあらゆる仕組み

CSSはインラインで完結させる。原本はアプリ側リポジトリの `legal/privacy-policy.html`。
更新するときは両方を揃える。
