# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.1.4...HEAD)

## [1.1.4](https://github.com/alexdlaird/fastlane-plugin-bosun/compare/1.1.3...1.1.4) - 2026-11-29

### Fixed

- `bosun_next_build_number` also counts the app's existing builds, so numbers taken before an app transfer (whose uploads stay with the old team) aren't handed out again.
- `bosun_testflight_upload` only excuses a failed upload when the build it finds was uploaded since the upload began, not an older build with the same number.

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
