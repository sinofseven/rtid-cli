# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.2] - 2026-12-15
### Changed
- clap を 4.6.6 から 4.6.10 に更新
- ビルド・リリースワークフローで使用する GitHub Actions の固定 SHA を更新（`actions/checkout`、`Swatinem/rust-cache`、`dtolnay/rust-toolchain`、`actions/upload-artifact`、`actions/download-artifact`、`softprops/action-gh-release`）

### Fixed
- Homebrew Formula の自動公開時に、リリースタグをバージョンとして渡すように修正

## [0.2.1] - 2026-09-04
### Added
- Dependabot に github-actions エコシステムを追加

### Changed
- clap を 4.6.1 から 4.6.6 に更新

## [0.2.0] - 2026-07-16
### Added
- READMEにHomebrewでのインストール手順を追加
- Dependabot による Rust 依存ライブラリ管理を追加
- GitHub Actions によるビルド・リリースワークフローを追加
- Homebrew Formula の自動公開ワークフローを追加

### Changed
- Homebrew Formula の name を `rtid` に変更し `display_name` を追加
- clap を 2.33.3 から 4.6.1 に更新し、derive スタイルへ移行

## [0.1.0] - 2020-10-01
### Added
- 初回リリース
