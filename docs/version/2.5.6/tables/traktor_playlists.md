# `traktor_playlists`

Traktor由来のプレイリスト定義を保持する外部ライブラリ取込テーブル

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | TraktorプレイリストID |
| `name` | `varchar(100)` | 任意 | 〇 | プレイリスト名 |
