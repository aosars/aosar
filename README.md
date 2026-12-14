<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/aosar/aosar-dark.svg">
    <img src="brand/aosar/aosar-color.svg" alt="AOSAR" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture</p>

[![Version][version-badge]](CHANGELOG.md)

English | [简体中文](README.zh-CN.md)

AOSAR is an independent automotive basic software (BSW) project, starting with
Classic BSW and aiming for an open-source release.

Classic uses C11 with C99-compatible external interfaces and takes AUTOSAR CP
R26-11 as its reference. The planned Rust configuration tool will provide a CLI
and GUI.

> Classic passes RX-01 through RX-08 on Windows and Linux using a simulated CAN
> driver and handwritten configuration tables. Configuration generation and MCU
> validation are still pending.

## Repositories

- [aosar-classic](https://github.com/aosars/aosar-classic): Classic BSW
  development and build instructions.

## Documentation

- [Roadmap](ROADMAP.md) — project direction and proposed milestones.
- [Classic architecture](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.md)
  — design draft and module boundaries.
- [Brand assets](brand/README.md) — logos, icons, and usage guidelines.
- [Contributing](CONTRIBUTING.md) — contribution workflow and commit conventions.
- [Changelog](CHANGELOG.md) — notable project changes.

## License

AOSAR-owned code and documentation in this repository are licensed under [Apache-2.0](LICENSE).

Copyright 2026 AOSAR.

[version-badge]: https://img.shields.io/badge/version-dev-3156a3
