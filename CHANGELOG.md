# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0](https://github.com/tinted-software/egui_nodes/compare/v0.1.3...v0.2.0) - 2026-12-13

### Added

- add scroll-wheel zoom for the node canvas
- [**breaking**] add node groups

### Fixed

- *(deps)* update egui dependencies to 0.38.0
- disable selectable_labels
- *(zoom)* convert content_rect to local space before clip-rect intersection
- *(zoom)* stop dropping scroll input when pointer hovers a node/pin
- *(zoom)* make grid background and gridlines cover the full zoomed viewport
- *(style)* [**breaking**] update default colors to match egui
- *(deps)* update egui dependencies to 0.37.0
- *(deps)* update rust crate educe to 0.8.0
- *(deps)* update egui dependencies to 0.36.0 ([#53](https://github.com/tinted-software/egui_nodes/pull/53))

### Other

- *(deps)* update dtolnay/rust-toolchain digest to e3de266
- *(deps)* update release-plz/action digest to 9e6a522
- *(deps)* update dtolnay/rust-toolchain digest to 3900882
- *(config)* migrate config renovate.json
- *(deps)* update release-plz/action digest to 66b324f
- *(deps)* update release-plz/action digest to f67a7e7
- *(deps)* update release-plz/action digest to b2baf30
- use scope_id
- *(ci)* use mold
- use scope_id
- *(deps)* update release-plz/action digest to 6caa8d3
- *(deps)* update dtolnay/rust-toolchain digest to b725eda
- *(deps)* update release-plz/action digest to b8d6b54
- *(deps)* update release-plz/action digest to a80d79e
- *(deps)* update release-plz/action digest to aec534b
- *(deps)* update dtolnay/rust-toolchain digest to 6bed076
- *(deps)* update dtolnay/rust-toolchain digest to 4360b52
- *(deps)* update wild-linker/action action to v0.10.0 ([#52](https://github.com/tinted-software/egui_nodes/pull/52))
- *(deps)* update actions/checkout digest to 3d3c42e
- *(deps)* update release-plz/action digest to 2eb1d8b
- *(deps)* update dtolnay/rust-toolchain digest to 4cda84d
- migrate to educe

## [0.1.3](https://github.com/tinted-software/egui_nodes/compare/v0.1.2...v0.1.3) - 2026-07-13

### Fixed

- *(deps)* update egui dependencies to 0.35.0 ([#44](https://github.com/tinted-software/egui_nodes/pull/44))
- *(deps)* update egui dependencies to 0.34.0 ([#40](https://github.com/tinted-software/egui_nodes/pull/40))

### Other

- *(deps)* update dtolnay/rust-toolchain digest to 4be7066 ([#45](https://github.com/tinted-software/egui_nodes/pull/45))
- *(deps)* update actions/checkout action to v7 ([#43](https://github.com/tinted-software/egui_nodes/pull/43))
- *(deps)* update release-plz/action digest to e879257 ([#42](https://github.com/tinted-software/egui_nodes/pull/42))
- *(deps)* update actions/checkout digest to df4cb1c
- *(ci)* use the wild linker
- *(deps)* update release-plz/action digest to 064f4d1
- *(deps)* update actions/checkout digest to 0c366fd
- *(deps)* update release-plz/action digest to 1528104
- *(deps)* pin dtolnay/rust-toolchain action to 29eef33

## [0.1.2](https://github.com/tinted-software/egui_nodes/compare/v0.1.1...v0.1.2) - 2026-02-14

### Other

- *(deps)* update to egui 0.33.3
- *(deps)* update release-plz/action digest to 52440b5
- *(deps)* update actions/checkout action to v6

## [0.1.1](https://github.com/tinted-software/egui_nodes/compare/v0.1.0...v0.1.1) - 2025-08-09

### Fixed

- *(deps)* update egui to 0.32.0
- *(deps)* update all non-major dependencies to 0.31.1

### Other

- *(deps)* update actions/checkout digest to 8edcb1b
- *(deps)* pin release-plz/action action to ccf6dd9
- add release-plz
- add git-cliff
- *(deps)* update actions/checkout digest to 11bd719
- update renovate.json
- use stable rust in ci
- migrate to ui builder
- *(deps)* update all non-major dependencies to 0.29.0
## [0.1.0] - 2024-07-12

### 🚀 Features

- Add renovate.json

### 🐛 Bug Fixes

- Compile errors with egui 0.22
- Node dragging (#9)

### 📚 Documentation

- Update license copyright
- Update example link

### ⚙️ Miscellaneous Tasks

- Add cocogitto
- *(config)* Migrate renovate config (#5)
- Add github actions workflow (#8)
- Fix build errors with egui 0.28
- Prepare for release
- *(version)* 0.1.0
- Add bump hooks
