# 家電の型番ノート

型番・説明書・保証・お手入れを、ひとつに。

家にある家電の型番、説明書のURL、保証期限、写真、お手入れ・交換の予定をまとめて記録できる無料のWebアプリです。

- データは使う人のスマホ（ブラウザ）の中だけに保存されます。サーバーには送りません。
- 機種変更や家族との共有は「バックアップ・共有」からデータをコピーして、相手の画面で取り込みます。

## 公開のしかた（GitHub Pages）

1. GitHubで新しいリポジトリ `kaden-note` を作る（Public）
2. このフォルダの中身（index.html、manifest.webmanifest、icons・images・lab フォルダ）をアップロード
3. Settings → Pages → Branch を `main` / `/(root)` にして Save
4. 数分後に `https://tsukinopoke.github.io/kaden-note/` で開けます

リポジトリ名を変えた場合は、index.html の `og:url` と `og:image` の `kaden-note` の部分も同じ名前に直してください。

## TSUKINO LAB 用（lab フォルダ）

- lab/card.png … 説明画像（1080×1350）
- lab/ogp.png … SNSで共有したときの画像（1200×630。アプリ本体の共有画像にも使用）
- lab/screen-1〜3.png … 画面の例（トップ／家電の詳細／一覧）。データはすべて例です
- lab/info.json … サイト掲載用の情報

## 画像ファイル

| ファイル | サイズ | 使われる場所 |
| --- | --- | --- |
| icons/favicon-32.png | 32×32 | ブラウザのタブ |
| icons/apple-touch-icon.png | 180×180 | iPhoneのホーム画面 |
| icons/icon-192.png | 192×192 | Androidのホーム画面 |
| icons/icon-512.png | 512×512 | アプリとして追加したとき |
| icons/icon-maskable-512.png | 512×512 | Androidの丸いアイコン（大事な絵を中央80%に収める） |
| lab/ogp.png | 1200×630 | XやLINEでURLを送ったときのカード画像 |

アイコンはすべて入っています（元の画像は icons/icon-1024.png）。
