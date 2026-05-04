# `track_locations`

ファイルシステム上のトラック位置を管理するテーブルである。

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | ロケーションID |
| `location` | `varchar(512)` | 任意 | 〇 | トラックファイルのフルパス |
| `filename` | `varchar(512)` | 任意 | × | ファイル名 |
| `directory` | `varchar(512)` | 任意 | × | 親ディレクトリ |
| `filesize` | `INTEGER` | 任意 | × | ファイルサイズ |
| `fs_deleted` | `INTEGER` | 任意 | × | ファイルシステム上で削除された状態を示すフラグ |
| `needs_verification` | `INTEGER` | 任意 | × | ファイル存在確認などの再検証が必要な状態を示すフラグ |
