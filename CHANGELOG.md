# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2025-01-13

### Added
- Initial release of `error-location`
- `ErrorLocation` struct for capturing file, line, and column information
- `Display` implementation with `[file:line:column]` format
- `Debug`, `Clone`, and `Copy` trait implementations
- Comprehensive documentation and examples
- Zero-dependency implementation using only `std`
- Support for `#[track_caller]` attribute
- MIT/Apache-2.0 dual licensing

[Unreleased]: https://github.com/yourusername/error-location/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/yourusername/error-location/releases/tag/v0.1.0
