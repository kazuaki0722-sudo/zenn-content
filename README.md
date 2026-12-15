# zenn-content

Zenn の GitHub 連携で管理している記事リポジトリです。`main` ブランチへの push で Zenn に反映されます。

## 使い方

```sh
npm install
npm run preview        # http://localhost:8000 でプレビュー
npx zenn new:article   # 新しい記事を作成
```

## 公開ルール

- 記事は `articles/<slug>.md` に置く（slug は半角英小文字・数字・`-`・`_` の12〜50字）
- 下書きは `published: false`。公開時は記事ごとに確認してから `published: true` に変更する
