# `Playlists`

Mixxx内のプレイリスト定義を保持するテーブル

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | プレイリストID |
| `name` | `varchar(48)` | 任意 | × | プレイリスト名 |
| `position` | `INTEGER` | 任意 | × | 表示順 |
| `hidden` | `INTEGER` | 必須 | × | 非表示・履歴などの状態を示すフラグ / デフォルト `0` |
| `date_created` | `datetime` | 任意 | × | 作成日時 |
| `date_modified` | `datetime` | 任意 | × | 更新日時 |
| `locked` | `INTEGER` | 任意 | × | ロック状態を示すフラグ / デフォルト `0` |
