# `rhythmbox_playlist_tracks`

RhythmboxプレイリストとRhythmboxトラックの対応を保持する外部ライブラリ取込テーブルである。

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | 対応ID |
| `playlist_id` | `INTEGER` | 任意 | × | RhythmboxプレイリストIDへの参照 |
| `track_id` | `INTEGER` | 任意 | × | `rhythmbox_library.id` への参照 |
| `position` | `INTEGER` | 任意 | × | プレイリスト内の位置。デフォルト `0` |
