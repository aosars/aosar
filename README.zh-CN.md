<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/aosar/aosar-dark.svg">
    <img src="brand/aosar/aosar-color.svg" alt="AOSAR" width="420">
  </picture>
</h1>

<p align="center">Automotive Open Software Architecture（汽车开放软件架构）</p>

[![版本][version-badge]](CHANGELOG.zh-CN.md)

[English](README.md) | 简体中文

AOSAR 是独立的汽车基础软件（BSW）项目，从 Classic BSW 起步，目标是发展为开源项目。

Classic 以 AUTOSAR CP R26-11 为参考，采用 C11 实现，外部接口保持 C99 兼容。配置工具规划使用 Rust，提供 CLI 和 GUI。

> Classic 使用模拟 CAN 驱动和手写配置表，已在 Windows 和 Linux 主机上通过 RX-01 至 RX-08。配置生成和 MCU 验证尚未完成。

## 代码仓库

- [aosar-classic](https://github.com/aosars/aosar-classic/blob/main/README.zh-CN.md)：Classic
  BSW 开发与构建说明。

## 文档

- [路线图](ROADMAP.zh-CN.md) — 项目方向与拟议里程碑。
- [Classic 架构](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.zh-CN.md)
  — 设计草案与模块边界。
- [品牌素材](brand/README.zh-CN.md) — 标识、图标和使用指南。
- [贡献指南](CONTRIBUTING.zh-CN.md) — 贡献流程与提交规范。
- [更新日志](CHANGELOG.zh-CN.md) — 项目的重要变化。

## 许可证

本仓库中 AOSAR 自有的代码与文档采用 [Apache-2.0](LICENSE) 许可证。

Copyright 2026 AOSAR.

[version-badge]: https://img.shields.io/badge/version-dev-3156a3
