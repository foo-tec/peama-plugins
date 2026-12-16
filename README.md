# peama-plugins

麻雀牌のパズルのアプリ「Peama」のプラグイン（`*.peamapack`）。foo-tec.com のプラグインのページ（<https://foo-tec.com/peama/plugins.html>）で紹介しているものの zip を、ここの Releases で配っている。

## 取り込み方

アプリの「牌」→「GitHub の URL から追加…」に、次の URL を入れる。

| プラグイン | 版 | URL |
|---|---|---|
| どうぶつ（サンプル） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/animals-v1.0.0/animals-1.0.0.zip` |
| 漢字の偏と旁（小学校） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/kanji-v1.0.0/kanji-1.0.0.zip` |
| 九九（かけ算） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/kuku-v1.0.0/kuku-1.0.0.zip` |
| 元素記号 | 1.1.0（アプリの 1.1.0 から） | `https://github.com/foo-tec/peama-plugins/releases/download/elements-v1.1.0/elements-1.1.0.zip` |
| 元素記号（前の版） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/elements-v1.0.0/elements-1.0.0.zip` |
| 物理の単位 | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/units-v1.0.0/units-1.0.0.zip` |
| 化学式 | 1.2.0（アプリの 1.1.0 から） | `https://github.com/foo-tec/peama-plugins/releases/download/formulas-v1.2.0/formulas-1.2.0.zip` |
| 化学式（前の版） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/formulas-v1.0.0/formulas-1.0.0.zip` |
| 四字熟語 | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/yojijukugo-v1.0.0/yojijukugo-1.0.0.zip` |
| 配置のサンプル | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/layouts-v1.0.0/layouts-1.0.0.zip` |

zip は Releases に置いている（タグ `{プラグインの ID}-v{版}`、ファイル名 `{プラグインの ID}-{版}.zip`）。1 つのリポジトリに複数のプラグインがあるので、`releases/latest/download/…` の形の URL は使えない。版を指定した上の URL を使う。

zip を落として展開し、できた `{ID}.peamapack` フォルダをアプリの「ファイルから追加…」で選んでもよい。

## 配るときの手順

1. プラグインの正本は foo-tec.com リポジトリの `docs/peama/plugins/{ID}-{版}/`（アプリの「サイトから追加…」が使う展開済みのフォルダ。目録は同じ場所の `index.json`）。そこで新しい版を作る
2. zip を作る（中のフォルダ名は `{ID}.peamapack`）: `mkdir -p tmp/{ID}.peamapack && cp -R {ID}-{版}/ tmp/{ID}.peamapack/ && ditto -c -k --norsrc --keepParent tmp/{ID}.peamapack {ID}-{版}.zip`
3. Release を作って zip を付ける: `gh release create {ID}-v{版} {ID}-{版}.zip --repo foo-tec/peama-plugins --title "{名前} {版}"`
4. この README の表と、foo-tec.com の `docs/peama/plugins.html` のリンクを新しい版に直す

## ライセンス

[Apache License 2.0](LICENSE)。Copyright 2026 foo-tec.com
