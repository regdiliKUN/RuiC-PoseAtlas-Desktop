[简体中文](README.md) | [English](README.en.md) | **日本語**

# RuiC-PoseAtlas Desktop アイコン更新

このリポジトリには、Windows デスクトップ版の青紫色のマネキンのロゴと、新しいアイコンを埋め込んだ起動プログラムが入っています。

![RuiC-PoseAtlas Desktop のロゴ](assets/poseatlas-icon.png)

## 既存のデスクトップ版に適用する

1. RuiC-PoseAtlas を終了します。
2. 既存の `RuiC-PoseAtlas.exe` をバックアップしてから、本リポジトリの `windows/` にある EXE と ICO を元のインストールフォルダにコピーします。
3. デスクトップのショートカットも更新する場合は、その「プロパティ → アイコンの変更」を開き、インストールフォルダの `RuiC-PoseAtlas.ico` を選びます。

起動プログラムは、既存の Windows パッケージのアイコンリソースを置き換えて作ったものです。実行には引き続き、そのパッケージに付属する `_internal/` と `site/` フォルダが必要です。図鑑のサイト、参考画像、単体のインストールパッケージは本リポジトリに含まれていません。

図鑑の上流は [HRuiCcc/RuiC-PoseAtlas](https://github.com/HRuiCcc/RuiC-PoseAtlas) です。上流ソフトのライセンスは [MIT ライセンスの原文](licenses/RuiC-PoseAtlas-MIT.txt) を参照してください。
