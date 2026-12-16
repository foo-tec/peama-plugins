# peama-plugins（foo-tec）

麻雀牌のパズルのアプリ「Peama」のプラグイン（`*.peamapack`）の正本。foo-tec.com が配るもの。Peama のリポジトリからは `submodules/foo-tec/peama-plugins` に submodule として入っている。配り方の決定は Peama の GDR-APP-021。手順は [README.md](README.md)。

## Git 運用ルール

- commit は、作業単位が終わったら明示の指示を待たずに行ってよい
- push・Release の作成（`gh release create`）・タグの push は、ユーザーが指示したときだけ行う（公開のリポジトリで、push と Release はすぐ人に見える）
- 強制 push・履歴の書き換え・公開したタグの移動と削除は、ユーザーの明示の指示がある場合だけ行う
- zip は作業ツリーからではなく、タグを付けるコミットの中身から作る（README の手順）
