# `crate_tracks`

Mixxxクレートとトラックの対応を保持する中間テーブルである。

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `crate_id` | `INTEGER` | 必須 | × | `crates.id` への参照 |
| `track_id` | `INTEGER` | 必須 | × | 対象トラックID。`library.id` への参照 |

`crate_id` と `track_id` の組み合わせは一意である。
