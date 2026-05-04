# `itunes_library`

iTunes由来のトラック情報を保持する外部ライブラリ取込テーブルである。

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | iTunesトラックID |
| `artist` | `varchar(48)` | 任意 | × | アーティスト |
| `title` | `varchar(48)` | 任意 | × | タイトル |
| `album` | `varchar(48)` | 任意 | × | アルバム |
| `year` | `varchar(16)` | 任意 | × | 年 |
| `genre` | `varchar(32)` | 任意 | × | ジャンル |
| `tracknumber` | `varchar(3)` | 任意 | × | トラック番号 |
| `location` | `varchar(512)` | 任意 | × | ファイル位置 |
| `comment` | `varchar(60)` | 任意 | × | コメント |
| `duration` | `INTEGER` | 任意 | × | 再生時間 |
| `bitrate` | `INTEGER` | 任意 | × | ビットレート |
| `bpm` | `INTEGER` | 任意 | × | BPM |
| `rating` | `INTEGER` | 任意 | × | 評価 |
| `grouping` | `TEXT` | 任意 | × | グルーピング。デフォルト 空文字 |
| `album_artist` | `TEXT` | 任意 | × | アルバムアーティスト。デフォルト 空文字 |
