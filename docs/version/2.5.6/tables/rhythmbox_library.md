# `rhythmbox_library`

Rhythmbox由来のトラック情報を保持する外部ライブラリ取込テーブルである。

| カラム | 型 | 必須 | ユニーク | 概要 |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | 主キー | 〇 | RhythmboxトラックID |
| `artist` | `varchar(48)` | 任意 | × | アーティスト |
| `title` | `varchar(48)` | 任意 | × | タイトル |
| `album` | `varchar(48)` | 任意 | × | アルバム |
| `year` | `varchar(16)` | 任意 | × | 年 |
| `genre` | `varchar(32)` | 任意 | × | ジャンル |
| `tracknumber` | `varchar(3)` | 任意 | × | トラック番号 |
| `location` | `varchar(512)` | 任意 | 〇 | ファイル位置 |
| `comment` | `varchar(60)` | 任意 | × | コメント |
| `duration` | `INTEGER` | 任意 | × | 再生時間 |
| `bitrate` | `INTEGER` | 任意 | × | ビットレート |
| `bpm` | `FLOAT` | 任意 | × | BPM |
| `key` | `varchar(6)` | 任意 | × | キー情報 |
| `rating` | `INTEGER` | 任意 | × | 評価 |
