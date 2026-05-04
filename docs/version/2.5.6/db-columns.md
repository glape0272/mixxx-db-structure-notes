# Mixxx DBカラム定義メモ

## 前提

- 対象バージョンは Mixxx 2.5.6 である。
- スキーマバージョンは version 39 である。
- テーブル一覧と全体構成は [db-structure.md](./db-structure.md) に記載する。

## 主要テーブル

| テーブル | 詳細 |
| --- | --- |
| `library` | [tables/library.md](./tables/library.md) |
| `track_locations` | [tables/track_locations.md](./tables/track_locations.md) |
| `track_analysis` | [tables/track_analysis.md](./tables/track_analysis.md) |
| `cues` | [tables/cues.md](./tables/cues.md) |
| `Playlists` | [tables/playlists.md](./tables/playlists.md) |
| `PlaylistTracks` | [tables/playlist_tracks.md](./tables/playlist_tracks.md) |
| `crates` | [tables/crates.md](./tables/crates.md) |
| `crate_tracks` | [tables/crate_tracks.md](./tables/crate_tracks.md) |
| `settings` | [tables/settings.md](./tables/settings.md) |
| `LibraryHashes` | [tables/library_hashes.md](./tables/library_hashes.md) |
| `directories` | [tables/directories.md](./tables/directories.md) |

## 外部ライブラリ取込テーブル

| テーブル | 詳細 |
| --- | --- |
| `itunes_library` | [tables/itunes_library.md](./tables/itunes_library.md) |
| `itunes_playlists` | [tables/itunes_playlists.md](./tables/itunes_playlists.md) |
| `itunes_playlist_tracks` | [tables/itunes_playlist_tracks.md](./tables/itunes_playlist_tracks.md) |
| `traktor_library` | [tables/traktor_library.md](./tables/traktor_library.md) |
| `traktor_playlists` | [tables/traktor_playlists.md](./tables/traktor_playlists.md) |
| `traktor_playlist_tracks` | [tables/traktor_playlist_tracks.md](./tables/traktor_playlist_tracks.md) |
| `rhythmbox_library` | [tables/rhythmbox_library.md](./tables/rhythmbox_library.md) |
| `rhythmbox_playlists` | [tables/rhythmbox_playlists.md](./tables/rhythmbox_playlists.md) |
| `rhythmbox_playlist_tracks` | [tables/rhythmbox_playlist_tracks.md](./tables/rhythmbox_playlist_tracks.md) |
