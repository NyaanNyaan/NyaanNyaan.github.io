このホームページは Hugo と GitHub Actions で生成しています。

## 記事を追加する

- Markdown の記事は [agc070e.md](content/docs/memo/agc070e.md) を参考に、`content/docs/` 以下に作成します。
- `<!doctype html>` から始まる HTML 文書は [習作 1](content/docs/shogi1/index.html) と同じように、`content/docs/記事名/index.html` に保存します。先頭の `---` で囲んだ設定に `layout: standalone` を指定すると、記事固有の CSS と JavaScript をそのまま使えます。
- 画像や棋譜は `index.html` と同じフォルダに置き、`src="initial.svg"` や `href="sanretsu.kif"` のようにファイル名で参照します。

「Article」の一覧とサイドバーは記事の `menu.docs.parent` を分類名、`title` をリンク名として自動生成されます。`_index.md` の編集は不要です。

## 表示を確認して公開する

初回は `npm ci` を実行し、`npm run start -- -D` でプレビューを起動します。
[記事一覧](http://localhost:1313/docs/) から記事を開いて確認します。

`draft: false` に設定し、`date` が未来の日時になっていないことを確認します。記事と添付ファイルをまとめてコミットし、`master` に push すると公開されます。
