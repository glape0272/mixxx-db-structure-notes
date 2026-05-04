# `library`

Mixxx内のトラック情報を保持する中心テーブル / `id` はトラックID

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | トラックID |
| `artist` | `varchar(64)` | 任意 | × | アーティスト |
| `title` | `varchar(64)` | 任意 | × | タイトル |
| `album` | `varchar(64)` | 任意 | × | アルバム |
| `year` | `varchar(16)` | 任意 | × | 年 |
| `genre` | `varchar(64)` | 任意 | × | ジャンル |
| `tracknumber` | `varchar(3)` | 任意 | × | トラック番号 |
| `location` | `INTEGER` | 任意 | × | トラック位置への参照 / スキーマ上は `track_locations.location` への参照 |
| `comment` | `varchar(256)` | 任意 | × | コメント |
| `url` | `varchar(256)` | 任意 | × | URL |
| `duration` | `FLOAT` | 任意 | × | 再生時間 |
| `bitrate` | `INTEGER` | 任意 | × | ビットレート |
| `samplerate` | `INTEGER` | 任意 | × | サンプルレート |
| `cuepoint` | `INTEGER` | 任意 | × | メインキュー位置 |
| `bpm` | `FLOAT` | 任意 | × | BPM |
| `wavesummaryhex` | `BLOB` | 任意 | × | 旧波形サマリ領域 / 現行では `track_analysis` と `analysis/` が主な利用先 |
| `channels` | `INTEGER` | 任意 | × | チャンネル数 |
| `datetime_added` | `未指定` | 任意 | × | 追加日時 / デフォルト `CURRENT_TIMESTAMP` |
| `mixxx_deleted` | `INTEGER` | 任意 | × | Mixxx上の削除状態を示すフラグ |
| `played` | `INTEGER` | 任意 | × | 旧再生済みフラグ |
| `header_parsed` | `INTEGER` | 任意 | × | タグ解析済み状態を示すフラグ / デフォルト `0` |
| `filetype` | `varchar(8)` | 任意 | × | ファイル種別 / デフォルト `?` |
| `replaygain` | `FLOAT` | 任意 | × | ReplayGain / デフォルト `0` |
| `timesplayed` | `INTEGER` | 任意 | × | 再生回数 / デフォルト `0` |
| `rating` | `INTEGER` | 任意 | × | 評価 / デフォルト `0` |
| `key` | `varchar(8)` | 任意 | × | 旧キー情報 / デフォルト 空文字 |
| `beats` | `BLOB` | 任意 | × | 拍情報 |
| `beats_version` | `TEXT` | 任意 | × | 拍情報のバージョン |
| `composer` | `varchar(64)` | 任意 | × | 作曲者 / デフォルト 空文字 |
| `bpm_lock` | `INTEGER` | 任意 | × | BPM固定フラグ / デフォルト `0` |
| `beats_sub_version` | `TEXT` | 任意 | × | 拍情報のサブバージョン / デフォルト 空文字 |
| `keys` | `BLOB` | 任意 | × | キー解析情報 |
| `keys_version` | `TEXT` | 任意 | × | キー解析バージョン |
| `keys_sub_version` | `TEXT` | 任意 | × | キー解析サブバージョン |
| `key_id` | `INTEGER` | 任意 | × | グローバルキーID / デフォルト `0` |
| `grouping` | `TEXT` | 任意 | × | グルーピング / デフォルト 空文字 |
| `album_artist` | `TEXT` | 任意 | × | アルバムアーティスト / デフォルト 空文字 |
| `coverart_source` | `INTEGER` | 任意 | × | カバーアート取得元 / デフォルト `0` |
| `coverart_type` | `INTEGER` | 任意 | × | カバーアート種別 / デフォルト `0` |
| `coverart_location` | `TEXT` | 任意 | × | カバーアート位置 / デフォルト 空文字 |
| `coverart_hash` | `INTEGER` | 任意 | × | カバーアートハッシュ / デフォルト `0` |
| `replaygain_peak` | `REAL` | 任意 | × | ReplayGainピーク / デフォルト `-1.0` |
| `tracktotal` | `TEXT` | 任意 | × | 総トラック数 / デフォルト `//` |
| `color` | `INTEGER` | 任意 | × | トラック色 |
| `coverart_color` | `INTEGER` | 任意 | × | カバーアート背景色 |
| `coverart_digest` | `BLOB` | 任意 | × | カバーアート画像ダイジェスト |
| `last_played_at` | `DATETIME` | 任意 | × | 最終再生日時 / デフォルト `NULL` |
| `source_synchronized_ms` | `INTEGER` | 任意 | × | ソース同期時刻 / デフォルト `NULL` |

## upstream mainとの差分

upstream `main` の `res/schema.xml` では、`library` に `tuning_frequency_hz FLOAT DEFAULT 0.0` を追加 / ローカルの Mixxx 2.5.6 DBでは未確認のカラムのため、上記の2.5.6カラム一覧には未記載
