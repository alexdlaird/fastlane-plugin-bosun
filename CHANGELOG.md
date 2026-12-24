# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.2.1...HEAD)

## [1.2.1](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.2.0...1.2.1) - 2026-12-24

### Fixed

- `bosun_submit_play_production` no longer says an approved release waits for a manual publish, which depends on the app's Play settings.

## [1.2.0](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.1.4...1.2.0) - 2026-12-23

### Added

- `skip_waiting_for_build_processing` on `bosun_testflight_upload`, to finish once the build is uploaded.

### Changed

- `bosun_submit_app_store` waits for App Store Connect to process the build, and refuses one it rejected, before changing anything.
- `wait_processing_timeout_duration` on `bosun_testflight_upload` is optional; without it, there's no limit.

## [1.1.4](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.1.3...1.1.4) - 2026-11-29

### Fixed

- Stability improvements.

## [1.1.3](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.1.2...1.1.3) - 2026-11-27

### Changed

- `bosun_submit_play_production` stamps the changelog for every language with a `default_release_notes.txt`, not only `en-US`.

## [1.1.2](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.1.1...1.1.2) - 2026-11-07

### Changed

- `bosun_submit_app_store` skips staging, instead of failing, while another version is with App Review or awaiting release.

## [1.1.1](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.1.0...1.1.1) - 2026-11-06

### Fixed

- Stability and bug fixes.

## [1.1.0](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.0.0...1.1.0) - 2026-11-05

### Added

- `replace_waiting_for_review` on `bosun_submit_app_store`, to replace a submission still waiting for review.

## [1.0.0](https://github.com/alexdlaird/fastlane-plugin-bosun/releases/tag/1.0.0) - 2026-11-05

- First stable release of `bosun`.
