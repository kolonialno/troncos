# Changelog

## [8.1.3](https://github.com/kolonialno/troncos/compare/8.1.2...8.1.3) (2026-12-11)


### Bug Fixes

* Bump ddtrace 4.17.2 -&gt; 4.17.3 ([#538](https://github.com/kolonialno/troncos/issues/538)) ([f7c3123](https://github.com/kolonialno/troncos/commit/f7c31236bc04f46077ebad455be4b5fb9d18b61f))

## [8.1.2](https://github.com/kolonialno/troncos/compare/8.1.1...8.1.2) (2026-12-10)


### Bug Fixes

* **deps:** support both python-ipware v4 and v5 ([#529](https://github.com/kolonialno/troncos/issues/529)) ([472f856](https://github.com/kolonialno/troncos/commit/472f856c295b676cc3130668d652aad51d3c99ec))

## [8.1.1](https://github.com/kolonialno/troncos/compare/8.1.0...8.1.1) (2026-11-13)


### Bug Fixes

* release ddtrace 4.17 security update ([#504](https://github.com/kolonialno/troncos/issues/504)) ([fd030fc](https://github.com/kolonialno/troncos/commit/fd030fc5fce19a962ed505946d45b9dbfabf0b63))

## [8.1.0](https://github.com/kolonialno/troncos/compare/8.0.3...8.1.0) (2026-09-29)


### Features

* add profiling that pushes to Grafana Pyroscope ([#465](https://github.com/kolonialno/troncos/issues/465)) ([3e4f15f](https://github.com/kolonialno/troncos/commit/3e4f15f67b393e2abeba63d1a5ede0651acf1f04))

## [8.0.3](https://github.com/kolonialno/troncos/compare/8.0.2...8.0.3) (2026-09-29)


### Bug Fixes

* **deps:** allow python-ipware v4 ([#477](https://github.com/kolonialno/troncos/issues/477)) ([2d49fe1](https://github.com/kolonialno/troncos/commit/2d49fe1fa1ed531a6f63f4f64d04bc38921fc669))

## [8.0.2](https://github.com/kolonialno/troncos/compare/8.0.1...8.0.2) (2026-08-31)


### Bug Fixes

* **deps:** upgrade ddtrace to 4.14.0, fix internals usage ([#464](https://github.com/kolonialno/troncos/issues/464)) ([ae7ae35](https://github.com/kolonialno/troncos/commit/ae7ae358e83d45fcc64008c2290009e4527178f5))
* export exception.message for ddtrace 4.x error tags ([#458](https://github.com/kolonialno/troncos/issues/458)) ([00f2b2c](https://github.com/kolonialno/troncos/commit/00f2b2c0ebac5bc7545107fd0efe45d40a9ad5c9))


### Documentation

* Add instructions for setting up traces after process forking ([#449](https://github.com/kolonialno/troncos/issues/449)) ([8b7deb3](https://github.com/kolonialno/troncos/commit/8b7deb33642e26664ac267edea1b54d3d9c61653))

## [8.0.1](https://github.com/kolonialno/troncos/compare/8.0.0...8.0.1) (2026-01-07)


### Bug Fixes

* Upgrade dependencies ([#434](https://github.com/kolonialno/troncos/issues/434)) ([649e78d](https://github.com/kolonialno/troncos/commit/649e78d0917db29406ad43f2b3e37a61fbdd6692))

## [8.0.0](https://github.com/kolonialno/troncos/compare/7.0.0...8.0.0) (2025-12-12)


### ⚠ BREAKING CHANGES

* Upgrade to ddtrace 4.0 ([#422](https://github.com/kolonialno/troncos/issues/422))

### Features

* Upgrade to ddtrace 4.0 ([#422](https://github.com/kolonialno/troncos/issues/422)) ([6da2821](https://github.com/kolonialno/troncos/commit/6da2821532a8463b452f1c1699c77e0c7757191a))


### Bug Fixes

* Remove unused pyroscope-io dependency ([#420](https://github.com/kolonialno/troncos/issues/420)) ([b915b1c](https://github.com/kolonialno/troncos/commit/b915b1c1066d8257dfe58e5e09f89926804163eb))

## [7.0.0](https://github.com/kolonialno/troncos/compare/6.1.1...7.0.0) (2025-10-16)


### ⚠ BREAKING CHANGES

* Bump ddtrace and remove profiling support ([#408](https://github.com/kolonialno/troncos/issues/408))

### Features

* Bump ddtrace and remove profiling support ([#408](https://github.com/kolonialno/troncos/issues/408)) ([5869d7f](https://github.com/kolonialno/troncos/commit/5869d7fcd121b0cbf5701f7b53f731734559693e))

## [6.1.1](https://github.com/kolonialno/troncos/compare/6.1.0...6.1.1) (2025-07-01)


### Bug Fixes

* Dont flush on stop() ([#395](https://github.com/kolonialno/troncos/issues/395)) ([3be9eda](https://github.com/kolonialno/troncos/commit/3be9edab18a0db760f5eb3e937149bd525ea14a3))

## [6.1.0](https://github.com/kolonialno/troncos/compare/6.0.0...6.1.0) (2025-07-01)


### Features

* Upgrade dependencies, pin ddtrace, and fix writer replacement ([#393](https://github.com/kolonialno/troncos/issues/393)) ([0ccd836](https://github.com/kolonialno/troncos/commit/0ccd836fe0713f4091972831a989b12e594eeb0d))

## [6.0.0](https://github.com/kolonialno/troncos/compare/5.2.1...6.0.0) (2025-04-11)


### ⚠ BREAKING CHANGES

* ddtrace continiously makes it harder for us to replace the trace agent writer ([#372](https://github.com/kolonialno/troncos/issues/372))

### Features

* ddtrace continiously makes it harder for us to replace the trace agent writer ([#372](https://github.com/kolonialno/troncos/issues/372)) ([5d44d09](https://github.com/kolonialno/troncos/commit/5d44d09a28a774691ee1024f8ecf85a492055f14))

## [5.2.1](https://github.com/kolonialno/troncos/compare/5.2.0...5.2.1) (2025-03-11)


### Bug Fixes

* translate_span: Make assert more specific ([#370](https://github.com/kolonialno/troncos/issues/370)) ([1145be0](https://github.com/kolonialno/troncos/commit/1145be0fd97433aca8db45262799981943deee44))

## [5.2.0](https://github.com/kolonialno/troncos/compare/5.1.0...5.2.0) (2025-02-28)


### Features

* Support ddtrace version 3 ([#366](https://github.com/kolonialno/troncos/issues/366)) ([91c83e1](https://github.com/kolonialno/troncos/commit/91c83e1166c586e070a6cdc7af1353c817226dd7))

## [5.1.0](https://github.com/kolonialno/troncos/compare/5.0.0...5.1.0) (2024-06-27)


### Features

* Use ruff for linting ([#340](https://github.com/kolonialno/troncos/issues/340)) ([25f4a56](https://github.com/kolonialno/troncos/commit/25f4a56dbda759b6c93efec8f80e483fee80b8c8))

## [5.0.0](https://github.com/kolonialno/troncos/compare/4.4.2...5.0.0) (2024-06-27)


### ⚠ BREAKING CHANGES

* Combine exporter and endpoint ([#293](https://github.com/kolonialno/troncos/issues/293))

### Bug Fixes

* Combine exporter and endpoint ([#293](https://github.com/kolonialno/troncos/issues/293)) ([e7c0c6c](https://github.com/kolonialno/troncos/commit/e7c0c6c6727d47a07c84ca54584b7a4ffac0e7cd))

## [4.4.2](https://github.com/kolonialno/troncos/compare/v4.4.1...4.4.2) (2024-02-05)


### Documentation

* run release-please using npx ([ff9e482](https://github.com/kolonialno/troncos/commit/ff9e482ed7c43d44c43e79de3f2f4eb5d117f855))
