# `track_analysis`

解析データのメタ情報を管理するテーブル / 解析データ本体はDB外の `analysis/{id}` に保存

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | 解析ID / `analysis/` 配下のファイル名と対応 |
| `track_id` | `INTEGER` | 必須 | × | 対象トラックID / スキーマ上は `track_locations.id` への参照 |
| `type` | `varchar(512)` | 任意 | × | 解析種別 |
| `description` | `varchar(1024)` | 任意 | × | 解析データの説明 |
| `version` | `varchar(512)` | 任意 | × | 解析データのバージョン |
| `created` | `未指定` | 任意 | × | 作成日時 / デフォルト `CURRENT_TIMESTAMP` |
| `data_checksum` | `varchar(512)` | 任意 | × | 圧縮済み解析ファイルのチェックサム |

## 解析種別

| 値 | 種別 |
| --- | --- |
| `0` | 不明 |
| `1` | 詳細波形 |
| `2` | 概要波形 |
