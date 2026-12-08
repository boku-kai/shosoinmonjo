# 正倉院文書

奈良（日本）

この作品の、パブリックドメインの画像を集めたものです。書のお手本として見たり、臨書や研究に使ったりできます。

## 画像

| ファイル | 説明 | 作者・所蔵 | 権利 | 出典 |
|---|---|---|---|---|
| [images/01.jpg](images/01.jpg) | Todaiji temple Document Manuscript. ACE752, In Shosoin Collection in Nara, administrated to Imperial Agency, Japan | Unknown authorUnknown author | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Todaiji_Builder_Document_Shosoin.JPG) |
| [images/02.jpg](images/02.jpg) | Soukou Shujitsu | Hachiro Onoue | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Soukou_Shujitsu.jpg) |
| [images/03.jpg](images/03.jpg) | The "Tempyō Biwa Fu" 天平琵琶譜 [Tempyō Lute Score], which is a single-sheet manuscript preserved at the Imperial Storehouse  | Unknown authorUnknown author | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tempyo_Biwa_Fu.jpg) |

- `images/` は元の画像の解像度のままです。台・色見本・定規の写った撮影は作品の部分を切り抜き、meta.json の rect に元の画像のどこかを書いています。`thumbs/` は幅 500px のサムネイルです。

## 法帖・書跡の面 (books/)

所蔵館の公開した画像 (PDF・写真) の面から、作品の部分を切り抜いて向きを立てたものです。meta.json の rect は元の面 (原寸) のどこを切り抜いたか、rotate は切り抜いたあとに回した向き (時計回りの度数) です。

| フォルダ | 本 | 面数 | 出典・権利 |
|---|---|---|---|
| [books/cm-w070/](books/cm-w070/) | 正倉院文書 (Wikimedia Commons) | 2 | [Wikimedia Commons 「Soukou Shujitsu.jpg」 Hachiro Onoue / Public domain](https://commons.wikimedia.org/wiki/File:Soukou_Shujitsu.jpg) |

- `books/<名前>/images/` は元の面の原寸から切り抜いたもの (縮めていません)、`thumbs/` は幅 500px のサムネイルです。

## 書誌 (catalog.json)

作品の題・読み・別名 (aliases: 表記ゆれや通称。墨海の作品検索はこれでも探せます)・書家と書家の読み・書体・時代・国と、伝本や拓本の公開されているページへのリンク (witnesses) です。墨海の作品ページは、ここから書誌情報を出しています。誤りがあれば issue か pull request で知らせてください。

## 書き下しと現代語訳 (kundoku.json)

本文を段落ごとに分け、原文 (gen)・書き下し (kaki)・現代語訳 (yaku) を並べたものです。墨海で書いたもので、CC0 1.0 です。状態は「下校正済み」です。誤りがあれば issue で知らせてください。

- `meta.json` に、画像ごとの出典・作者・権利・元の画像の URL をまとめています。

## 権利

画像は、出典のページでパブリックドメイン (または CC0) とされているものだけです。
このリポジトリは [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) です (LICENSE)。
使うときに「墨海」と、画像の所蔵先・出典を書いていただけると助かります。

## 誤りを見つけたら

別の作品の画像が入っている、字の読みや枠がずれている、権利の表示が違う、などに気づいたら、issue で知らせてください。

ほかの作品の画像は [github.com/boku-kai](https://github.com/boku-kai) にあります。
