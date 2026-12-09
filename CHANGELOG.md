# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This project uses [towncrier](https://towncrier.readthedocs.io/) and the changes for the upcoming release can be found in [changes](changes).

<!-- towncrier release notes start -->

## [mammos-parser 0.2.0](https://github.com/MaMMoS-project/mammos-parser/tree/0.2.0) – 2026-12-09

### Changed

- Require mammos-entity >= 0.15.0 to get csv v4/yaml v3. ([#18](https://github.com/MaMMoS-project/mammos-parser/pull/18))
- Ms and Js are now converted to absolute values. ([#19](https://github.com/MaMMoS-project/mammos-parser/pull/19))


## [mammos-parser 0.1.1](https://github.com/MaMMoS-project/mammos-parser/tree/0.1.1) – 2026-12-02

### Added

- Optionally save Kuz'min plots for manual inspection.

### Changed

- Round entities to a sensible number of digits.


## [mammos-parser 0.1.0](https://github.com/MaMMoS-project/mammos-parser/tree/0.1.0) – 2026-04-22

### Added

- Parser for Uppsala datasets: the command line tool can validate a dataset and generate derived files (such as intrinsic_properties.yaml)
