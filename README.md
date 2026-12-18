# peama-plugins

麻雀牌のパズルのアプリ「Peama」のプラグイン（`*.peamapack`）。foo-tec.com が作って配っているものの正本で、直下の `{ID}.peamapack` が各プラグインの最新の版。zip はここの Releases で配っている。紹介はプラグインのページ（<https://foo-tec.com/peama/plugins.html>）、作り方は <https://foo-tec.com/peama/plugin-guide.html>。

| フォルダ | プラグイン |
|---|---|
| `animals.peamapack` | どうぶつ（サンプル。アイコンの画像を使う見本） |
| `kanji.peamapack` | 漢字の偏と旁（小学校。文字の牌の見本） |
| `kuku.peamapack` | 九九（かけ算） |
| `elements.peamapack` | 元素記号 |
| `units.peamapack` | 物理の単位 |
| `formulas.peamapack` | 化学式（行の配列・ファイルごとの既定値の見本） |
| `yojijukugo.peamapack` | 四字熟語 |
| `uohen.peamapack` | 魚へんの漢字 |
| `hyakunin-isshu.peamapack` | 百人一首（行の配列の見本） |
| `greek.peamapack` | ギリシャ文字 |
| `relatives.peamapack` | 英語の関係詞 |
| `layouts.peamapack` | 麻雀ソリティアの配置のサンプル |

## 取り込み方

アプリの「牌」→「GitHub の URL から追加…」に、次の URL を入れる。

| プラグイン | 版 | URL |
|---|---|---|
| どうぶつ（サンプル） | 1.1.0 | `https://github.com/foo-tec/peama-plugins/releases/download/animals-v1.1.0/animals-1.1.0.zip` |
| 漢字の偏と旁（小学校） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/kanji-v1.0.0/kanji-1.0.0.zip` |
| 九九（かけ算） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/kuku-v1.0.0/kuku-1.0.0.zip` |
| 元素記号 | 1.1.0（アプリの 1.1.0 から） | `https://github.com/foo-tec/peama-plugins/releases/download/elements-v1.1.0/elements-1.1.0.zip` |
| 元素記号（前の版） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/elements-v1.0.0/elements-1.0.0.zip` |
| 物理の単位 | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/units-v1.0.0/units-1.0.0.zip` |
| 化学式 | 1.2.0（アプリの 1.1.0 から） | `https://github.com/foo-tec/peama-plugins/releases/download/formulas-v1.2.0/formulas-1.2.0.zip` |
| 化学式（前の版） | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/formulas-v1.0.0/formulas-1.0.0.zip` |
| 四字熟語 | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/yojijukugo-v1.0.0/yojijukugo-1.0.0.zip` |
| 魚へんの漢字 | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/uohen-v1.0.0/uohen-1.0.0.zip` |
| 百人一首 | 1.0.0（アプリの 1.1.0 から） | `https://github.com/foo-tec/peama-plugins/releases/download/hyakunin-isshu-v1.0.0/hyakunin-isshu-1.0.0.zip` |
| ギリシャ文字 | 1.0.0（アプリの 1.1.0 から） | `https://github.com/foo-tec/peama-plugins/releases/download/greek-v1.0.0/greek-1.0.0.zip` |
| 関係詞 | 1.0.0（アプリの 1.1.0 から） | `https://github.com/foo-tec/peama-plugins/releases/download/relatives-v1.0.0/relatives-1.0.0.zip` |
| 配置のサンプル | 1.0.0 | `https://github.com/foo-tec/peama-plugins/releases/download/layouts-v1.0.0/layouts-1.0.0.zip` |

zip は Releases に置いている（タグ `{ID}-v{版}`、ファイル名 `{ID}-{版}.zip`、中のフォルダ名 `{ID}.peamapack`）。1 つのリポジトリに複数のプラグインがあるので、`releases/latest/download/…` の形の URL は使えない。版を指定した上の URL を使う。

zip を落として展開し、できた `{ID}.peamapack` フォルダをアプリの「ファイルから追加…」で選んでもよい。このリポジトリのフォルダをそのまま選んでもよい。

前の版（元素記号 1.0.0・化学式 1.0.0）は、アプリの 1.0.0 向けに Releases に残している（中身はこのリポジトリに置いていない）。

## 配るときの手順

Peama の側の手順（テスト・サイトの目録・公開の順）は、Peama のリポジトリの GDR-APP-021 と仕様書の §8。ここでは、このリポジトリで行うことだけを書く。

1. `{ID}.peamapack/manifest.json` の `version` を上げ、この README の URL の表も新しい版に直してコミットする
2. （Peama でテストを通し、サイトの目録を作ってから）push する
3. push したコミットから zip を作る（作業ツリーから作らない。隠しファイルを入れない）:

   ```sh
   rm -rf tmp && mkdir -p tmp
   git archive {コミット} {ID}.peamapack | tar -x -C tmp
   ditto -c -k --norsrc --keepParent tmp/{ID}.peamapack tmp/{ID}-{版}.zip
   ```

4. そのコミットにタグを付けて Release を作る:

   ```sh
   gh release create {ID}-v{版} tmp/{ID}-{版}.zip --repo foo-tec/peama-plugins --target {コミット} --title "{名前} {版}" --notes-file {説明のファイル}
   ```

### Release の説明の書き方

次の順に書く（既存の Release と同じ形）。

1. `manifest.json` の `summary`
2. `minAppVersion` があれば「Peama {minAppVersion} 以降が必要（それより前のアプリでは {ID}-v{前の版} を使う）」
3. 「アプリの「牌」→「GitHub の URL から追加…」に次の URL を入れる:」と、版を指定した URL
4. 「ファイルから入れるときは、zip を展開してできた `{ID}.peamapack` フォルダを、アプリの「牌」→「ファイルから追加…」で選ぶ。」
5. 「プラグインの紹介: https://foo-tec.com/peama/plugins.html#{ID}」
6. 「ライセンス: Apache License 2.0（https://github.com/foo-tec/peama-plugins/blob/main/LICENSE）」

## ライセンス

[Apache License 2.0](LICENSE)。Copyright 2026 foo-tec.com
