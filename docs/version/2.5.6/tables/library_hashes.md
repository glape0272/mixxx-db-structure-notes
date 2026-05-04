# `LibraryHashes`

ライブラリスキャン時に、ディレクトリの変更検知に使われるテーブルである。

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `directory_path` | `VARCHAR(256)` | 主キー | 〇 | ディレクトリパス |
| `hash` | `INTEGER` | 任意 | × | ディレクトリ内容のハッシュ値 |
| `directory_deleted` | `INTEGER` | 任意 | × | ディレクトリ削除状態を示すフラグ |
| `needs_verification` | `INTEGER` | 任意 | × | 再検証が必要な状態を示すフラグ。デフォルト `0` |
