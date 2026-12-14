# AOSAR 品牌素材

[English](README.md) | 简体中文

![AOSAR、Classic、四个规划中的子项目、组织头像和 Configurator 应用图标](family.png)

蓝绿图形构成 **AOSAR** 的首字母 **A**，右侧的 **OSAR** 补全项目名。两段图形之间的留白像道路分叉，也呼应软件模块之间的接口。子项目名称统一放在字标下方，靠右对齐。

## 选择文件

| 标识 | 版本 | 文件 |
| --- | --- | --- |
| AOSAR | 浅色背景 | [SVG][aosar-l-svg] · [PNG][aosar-l-png] |
| AOSAR | 深色背景 | [SVG][aosar-d-svg] · [PNG][aosar-d-png] |
| AOSAR | 单色 | [黑色][aosar-black] · [白色][aosar-white] |
| AOSAR Classic | 浅色背景 | [SVG][cp-l-svg] · [PNG][cp-l-png] |
| AOSAR Classic | 深色背景 | [SVG][cp-d-svg] · [PNG][cp-d-png] |
| AOSAR Classic | 单色 | [黑色][cp-black] · [白色][cp-white] |
| 独立图形 | 浅色背景 | [SVG][mark-l-svg] · [PNG][mark-l-png] |
| 独立图形 | 深色背景 | [SVG][mark-d-svg] · [PNG][mark-d-png] |
| 独立图形 | 单色 | [黑色][mark-black] · [白色][mark-white] |

- **组织头像** — 选用 [800 × 800 PNG](organization/aosar-avatar.png) 或 [SVG](organization/aosar-avatar.svg)。保留深蓝底色和四周留白，适配[方形和圆形裁切](preview.png)。
- **图标** — 提供
  [16](mark/aosar-icon-16.png)、[32](mark/aosar-icon-32.png)、[64](mark/aosar-icon-64.png)、[128](mark/aosar-icon-128.png)
  和 [512](mark/aosar-icon-512.png) 像素版本。最小的两种尺寸加宽了图形内部的留白，方便辨认。

需要缩放时优先使用 SVG，所有文字均已转为路径。表中每款标识都有同名透明底 PNG。请保持原始比例，空间有限时可选用独立图形。

### 带全称的 AOSAR 标识

需要用一张图同时展示标识和英文全称时，可选用以下版本。**Automotive Open Software Architecture**
位于字标下方，左右两端与字标对齐。组织主页和主项目 README 使用标准标识，在下方单独排印全称。

| 配色 | 矢量图 | PNG（702 × 180 像素） |
| --- | --- | --- |
| 浅色背景 | [SVG][full-color-svg] | [PNG][full-color-png] |
| 深色背景 | [SVG][full-dark-svg] | [PNG][full-dark-png] |
| 纯黑 | [SVG][full-black-svg] | [PNG][full-black-png] |
| 纯白 | [SVG][full-white-svg] | [PNG][full-white-png] |

## 规划中的项目

以下名称均为[路线图](../ROADMAP.zh-CN.md)中的提案。标识已提前设计，项目范围和时间安排仍待确定。

| 标识 | 版本 | 文件 |
| --- | --- | --- |
| AOSAR Configurator | 浅色背景 | [SVG][cfg-l-svg] · [PNG][cfg-l-png] |
| AOSAR Configurator | 深色背景 | [SVG][cfg-d-svg] · [PNG][cfg-d-png] |
| AOSAR Configurator | 单色 | [黑色][cfg-black] · [白色][cfg-white] |
| AOSAR Adaptive | 浅色背景 | [SVG][ap-l-svg] · [PNG][ap-l-png] |
| AOSAR Adaptive | 深色背景 | [SVG][ap-d-svg] · [PNG][ap-d-png] |
| AOSAR Adaptive | 单色 | [黑色][ap-black] · [白色][ap-white] |
| AOSAR OS | 浅色背景 | [SVG][os-l-svg] · [PNG][os-l-png] |
| AOSAR OS | 深色背景 | [SVG][os-d-svg] · [PNG][os-d-png] |
| AOSAR OS | 单色 | [黑色][os-black] · [白色][os-white] |
| AOSAR Examples | 浅色背景 | [SVG][ex-l-svg] · [PNG][ex-l-png] |
| AOSAR Examples | 深色背景 | [SVG][ex-d-svg] · [PNG][ex-d-png] |
| AOSAR Examples | 单色 | [黑色][ex-black] · [白色][ex-white] |

### Configurator 应用图标

字母 A 下方的滑杆用来区分配置工具和组织头像。Windows
快捷方式和安装包可使用[多尺寸 ICO](aosar-configurator/icon/configurator.ico)。[PNG 图标](aosar-configurator/icon/)覆盖
16 至 1024 像素。16、24 和 32
像素版本使用[小尺寸 SVG](aosar-configurator/icon/configurator-small.svg)，加粗了滑轨并放大了滑块。
更大尺寸使用[标准 SVG](aosar-configurator/icon/configurator.svg)。

## 配色

| 背景 | 蓝色 | 绿色 | 字标 | 子项目名称 |
| --- | --- | --- | --- | --- |
| 浅色 | `#1046F5` | `#00CDA0` | `#0A1532` | `#0A1532` |
| 深色 | `#527EFF` | `#12E8B1` | `#FFFFFF` | `#12E8B1` |

组织头像使用深色背景配色，底色为深蓝色（`#0A1532`）。

## 维护素材

先修改本目录中的 SVG，再更新对应的 PNG 和预览图。主项目 README 直接引用这里的 SVG。标识变更后，将对应的 `-color.svg` 和
`-dark.svg` 同步到使用它们的仓库。组织主页在 `.github/profile/assets/` 保存 AOSAR 标识，Classic 在
`aosar-classic/docs/assets/` 保存 AOSAR Classic 标识。

## 标识使用与授权

项目代码和文档采用 [Apache-2.0](../LICENSE)，其中第 6 条说明了商标使用范围。本指南不授予额外的商标使用权。介绍 AOSAR 时，请避免让读者误以为项目为某款产品背书或与其开发者存在合作关系。若希望将标识用于其他产品的品牌宣传，请联系项目维护者洽谈授权。

[aosar-l-svg]: aosar/aosar-color.svg
[aosar-l-png]: aosar/aosar-color.png
[aosar-d-svg]: aosar/aosar-dark.svg
[aosar-d-png]: aosar/aosar-dark.png
[aosar-black]: aosar/aosar-black.svg
[aosar-white]: aosar/aosar-white.svg
[full-color-svg]: aosar/aosar-color-full.svg
[full-color-png]: aosar/aosar-color-full.png
[full-dark-svg]: aosar/aosar-dark-full.svg
[full-dark-png]: aosar/aosar-dark-full.png
[full-black-svg]: aosar/aosar-black-full.svg
[full-black-png]: aosar/aosar-black-full.png
[full-white-svg]: aosar/aosar-white-full.svg
[full-white-png]: aosar/aosar-white-full.png
[cp-l-svg]: aosar-classic/aosar-classic-color.svg
[cp-l-png]: aosar-classic/aosar-classic-color.png
[cp-d-svg]: aosar-classic/aosar-classic-dark.svg
[cp-d-png]: aosar-classic/aosar-classic-dark.png
[cp-black]: aosar-classic/aosar-classic-black.svg
[cp-white]: aosar-classic/aosar-classic-white.svg
[mark-l-svg]: mark/aosar-mark-color.svg
[mark-l-png]: mark/aosar-mark-color.png
[mark-d-svg]: mark/aosar-mark-dark.svg
[mark-d-png]: mark/aosar-mark-dark.png
[mark-black]: mark/aosar-mark-black.svg
[mark-white]: mark/aosar-mark-white.svg
[cfg-l-svg]: aosar-configurator/aosar-configurator-color.svg
[cfg-l-png]: aosar-configurator/aosar-configurator-color.png
[cfg-d-svg]: aosar-configurator/aosar-configurator-dark.svg
[cfg-d-png]: aosar-configurator/aosar-configurator-dark.png
[cfg-black]: aosar-configurator/aosar-configurator-black.svg
[cfg-white]: aosar-configurator/aosar-configurator-white.svg
[ap-l-svg]: aosar-adaptive/aosar-adaptive-color.svg
[ap-l-png]: aosar-adaptive/aosar-adaptive-color.png
[ap-d-svg]: aosar-adaptive/aosar-adaptive-dark.svg
[ap-d-png]: aosar-adaptive/aosar-adaptive-dark.png
[ap-black]: aosar-adaptive/aosar-adaptive-black.svg
[ap-white]: aosar-adaptive/aosar-adaptive-white.svg
[os-l-svg]: aosar-os/aosar-os-color.svg
[os-l-png]: aosar-os/aosar-os-color.png
[os-d-svg]: aosar-os/aosar-os-dark.svg
[os-d-png]: aosar-os/aosar-os-dark.png
[os-black]: aosar-os/aosar-os-black.svg
[os-white]: aosar-os/aosar-os-white.svg
[ex-l-svg]: aosar-examples/aosar-examples-color.svg
[ex-l-png]: aosar-examples/aosar-examples-color.png
[ex-d-svg]: aosar-examples/aosar-examples-dark.svg
[ex-d-png]: aosar-examples/aosar-examples-dark.png
[ex-black]: aosar-examples/aosar-examples-black.svg
[ex-white]: aosar-examples/aosar-examples-white.svg
