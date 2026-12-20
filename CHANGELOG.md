# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-12-20

### Fixed

- `compute_without_check` returned a negative remainder for input containing a character
  below `'0'` (`"!"` gave `-15`). The result is now always in `0..=96` (`"!"` gives `82`).
  For such input this differs on purpose from the `iso-7064` npm package, which returns
  the negative value. Validated input (`compute`, `is_valid`, `generate_check_digits`) is
  unaffected ([#1](https://github.com/trananhtung/iso7064/issues/1)).

## [0.1.0]

### Added

- Initial release: `compute`, `compute_without_check`, `is_valid`, and
  `generate_check_digits` — a zero-dependency, `no_std` port of the `iso-7064` npm package
  (ISO 7064 MOD 97-10).
