# Changelog

All notable changes to Sylk are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[semantic versioning](https://semver.org/).

## [Unreleased]

### Changed

- Dropdowns on Android phones use the phone's own list, so long subtitle names
  are readable in full.

### Fixed

- The subtitle and audio dropdowns on detail pages now also open on Android
  phones with a narrow screen.
- Backdrops on detail pages on phones are also dimmed when "Faster animations"
  is off, so the text stays readable.
- Dropdown lists in Firefox have one even dark background instead of loose
  blocks.

## [1.1.2] - 2026-12-30

### Fixed

- The pause, rewind and fast forward buttons in the video player no longer get
  a blue ring when you pause or skip with the keyboard.

## [1.1.1] - 2026-12-28

### Fixed

- The row arrows on detail pages (cast, scenes, more like this) sit in the
  middle of their pill again, also when you hover them.

## [1.1.0] - 2026-12-22

### Added

- Soft loading animations: posters come in one by one, detail pages build up
  from top to bottom, and other pages and the home hero fade in. They are off
  when your device asks for reduced motion.

### Changed

- Images fade in more gently, and the loading spinner only shows when loading
  takes a while.

## [1.0.0] - 2026-12-22

First public version, for Jellyfin Web 12.x (Modern and TV layout, dark).

### Added

- Frosted-glass look with pearl-white accents for all content pages and every
  library tab: movies, shows, music, books, collections and playlists.
- Detail pages with an optional title logo instead of the text title.
- Home hero styling for the Media Bar plugin.
- Glass now-playing bar, queue, lyrics view, volume popup and book reader bars.
- Video player overlays: on-screen controls, settings menu, Playback Info and
  Up Next.
- User settings pages, all dialogs and menus, and the signed-out pages
  (login, server selection, forgot password).
- Optional custom header logo: `--sylk-logo`, `--sylk-logo-height` and
  `--sylk-show-server-name`.
- Layouts for phones, tablets and TVs.
