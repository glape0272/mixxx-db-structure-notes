# Mixxx DB構造メモ

## 前提

- 対象バージョン: Mixxx 2.5.6
- DBファイル: `mixxxdb.sqlite`
- ローカルの解析用ファイル: Git管理対象外
- スキーマバージョン: ログ上で version 39 まで適用済み
- upstream `main` の `res/schema.xml`: version 39 相当の後続差分として `library.tuning_frequency_hz` を追加

## 全体構成

Mixxx のDBは、ライブラリ本体、プレイリスト、クレート、キュー、外部ライブラリ取込、一部解析メタ情報をSQLiteで管理する構造

解析データ本体のうち波形キャッシュはSQLite内に直接保存されず、設定ディレクトリ配下の `analysis/` に数値名のバイナリファイルとして保存 / SQLite側は `track_analysis` テーブルでメタ情報とチェックサムのみ保持

詳細なカラム定義: [db-columns.md](./db-columns.md)

## 主要テーブル

| テーブル | 用途 |
| --- | --- |
| `library` | Mixxxライブラリのトラック本体情報 |
| `track_locations` | トラックファイルのパス、ファイル名、検証状態 |
| `track_analysis` | 波形解析キャッシュなどの解析メタ情報 |
| `cues` | ホットキュー、ループ、キュー位置 |
| `Playlists` | Mixxxプレイリスト |
| `PlaylistTracks` | プレイリストとトラックの対応 |
| `crates` | クレート定義 |
| `crate_tracks` | クレートとトラックの対応 |
| `directories` | ライブラリ対象ディレクトリ |
| `settings` | DB設定、スキーマ情報、UI状態など |
| `LibraryHashes` | ライブラリスキャン用のディレクトリハッシュ |

## 外部ライブラリ取込テーブル

| テーブル | 用途 |
| --- | --- |
| `itunes_library` | iTunesライブラリ |
| `itunes_playlists` | iTunesプレイリスト |
| `itunes_playlist_tracks` | iTunesプレイリスト内トラック |
| `traktor_library` | Traktorライブラリ |
| `traktor_playlists` | Traktorプレイリスト |
| `traktor_playlist_tracks` | Traktorプレイリスト内トラック |
| `rhythmbox_library` | Rhythmboxライブラリ |
| `rhythmbox_playlists` | Rhythmboxプレイリスト |
| `rhythmbox_playlist_tracks` | Rhythmboxプレイリスト内トラック |

外部ライブラリ系テーブルは、Mixxx内部の `library` とは分離 / インポート表示や外部ライブラリ参照のための中間領域

ローカルDBでは Rekordbox / Serato 系テーブルは未確認

## 主な関連

```mermaid
erDiagram
  track_locations ||--o{ library : "location"
  library ||--o{ cues : "track_id"
  library ||--o{ PlaylistTracks : "track_id"
  Playlists ||--o{ PlaylistTracks : "playlist_id"
  library ||--o{ crate_tracks : "track_id"
  crates ||--o{ crate_tracks : "crate_id"
  track_locations ||--o{ track_analysis : "track_id"
```

## インデックス

確認できる主なインデックス

| インデックス | 対象 |
| --- | --- |
| `track_analysis_track_id_index` | `track_analysis(track_id)` |
| `idx_PlaylistTracks_playlist_id_track_id` | `PlaylistTracks(playlist_id, track_id)` |
| `idx_PlaylistTracks_track_id` | `PlaylistTracks(track_id)` |
| `idx_crate_tracks_track_id` | `crate_tracks(track_id)` |
