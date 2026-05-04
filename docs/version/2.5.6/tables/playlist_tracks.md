# `PlaylistTracks`

Mixxxプレイリストとトラックの対応を保持する中間テーブルである。

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | 対応ID |
| `playlist_id` | `INTEGER` | 任意 | × | `Playlists.id` への参照 |
| `track_id` | `INTEGER` | 任意 | × | 対象トラックID。`library.id` への参照 |
| `position` | `INTEGER` | 任意 | × | プレイリスト内の位置 |
| `pl_datetime_added` | `未指定` | 任意 | × | プレイリスト追加日時 |
