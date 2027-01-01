# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.1](https://github.com/DanNixon/teeny-rpc/compare/v0.3.0...v0.3.1) - 2027-01-01

### Added

- allow logging to be configured independant of std/no_std

### Other

- *(deps)* update cobs requirement
- *(deps)* bump DeterminateSystems/nix-installer-action from 22 to 23

## [0.3.0](https://github.com/DanNixon/teeny-rpc/compare/v0.2.0...v0.3.0) - 2026-10-28

### Fixed

- address unreliable test
- client checks channel number on response receive

### Other

- vastly improve readme
- [**breaking**] refactor client, server and transports
- remove old Treeformat config
- update buildsystem and CI
- update flake inputs

## [0.2.0](https://github.com/DanNixon/teeny-rpc/compare/v0.1.2...v0.2.0) - 2026-07-11

### Added

- [**breaking**] support multiple clients over a single multidrop bus

### Other

- *(deps)* bump DeterminateSystems/nix-installer-action from 21 to 22
- *(deps)* bump actions/checkout from 6 to 7
- *(deps)* update cargo dependencies
- *(deps)* update actions versions

## [0.1.2](https://github.com/DanNixon/teeny-rpc/compare/v0.1.1...v0.1.2) - 2026-01-01

### Fixed

- unused import
- fixed markdown lint warnings

### Other

- set Dependabot to semianually
- replace devenv.sh with simple Nix flake
- update cargo dependencies
- *(deps)* update embassy-rp requirement
- update devenv inputs
- *(ci)* disable persist-credentials for release jobs
- *(deps)* bump actions/checkout from 5 to 6

## [0.1.1](https://github.com/DanNixon/teeny-rpc/compare/v0.1.0...v0.1.1) - 2025-11-06

### Added

- add the ability for a server to ignore a client request

### Other

- *(deps)* update Pi Pico example dependencies
- *(deps)* bump the cargo-dependencies group
- *(deps)* bump actions/checkout from 4 to 5
- Update devenv
- Update cargo dependencies
- add readme badges

## [0.1.0](https://github.com/dannixon/teeny-rpc/releases/tag/v0.1.0) - 2025-07-04

### Other

- add release-plz
- Update defmt requirement in the cargo-dependencies group
- Bump the cargo-dependencies group in /examples/pi-pico with 3 updates
- Update devenv and dependabot config
- Remove hardcoded ack timeout
- Remove hardcoded TX buffer length in embedded transport
- Initial move out of hoshiguma repo
