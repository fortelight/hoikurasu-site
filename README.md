# ほいくらす 公開ページ

App Store / Google Play の審査で必要な、アプリ外の公開ページ。

- `index.html` — サポート・問い合わせ先（App Store のサポートURL）
- `privacy.html` — プライバシーポリシー（App Store のプライバシーポリシーURL）
- `terms.html` — 利用規約

アプリ本体のリポジトリとは分けている。本体の `docs/` にはサーバー構成を含む
設計書があり、GitHub Pages で公開すると内部情報が読めてしまうため。

## 公開手順

1. GitHub に公開リポジトリを作成して push
2. リポジトリの Settings → Pages → Source を `main` / `/ (root)` に設定
3. `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される

## 公開前に必ず埋めること

各ページの `〔運営者名〕` `〔連絡先メールアドレス〕` `〔2026年〇月〇日〕` と、
オレンジ色の注意書き（`.todo`）を削除する。
