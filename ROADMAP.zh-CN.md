# AOSAR 项目路线图

[English](ROADMAP.md) | 简体中文 | [项目概览](README.zh-CN.md)

AOSAR 从 Classic 基础软件（BSW）起步。首个目标是让开发者配置一条 CAN 接收路径，在主机上验证信号值，再把同一套可移植模块接入
MCU。MCU + MPU T-Box 是首个预期应用，产品配置和板级依赖留在集成工程。

**当前进度**　[Classic](https://github.com/aosars/aosar-classic) 已在 Windows 和 Linux 上通过
RX-01 至 RX-08。主机构建可切换双路由和三路由 ECU 配置，无需修改 BSW 模块源码及其构建文件。

下列版本号用于安排工作，发布日期、标签和兼容性承诺须另行评审。

## 技术方向与分工

- **规范**
  - **已确定**　以
    [AUTOSAR CP R26-11](https://www.autosar.org/standards/classic-platform/)
    为初始参考，按需求独立实现并记录偏差。
  - **待评审**　逐模块 API、适用条款、测试证据和外部材料使用条件。
- **Classic**
  - **已确定**　C11 实现可移植核心，外部接口保持 C99 兼容。通过配置选择模块、路由和平台绑定。
  - **待评审**　资源预算、执行上下文、回调和故障恢复。
- **配置工具**
  - **已确定**　Rust 开发，CLI 和 GUI 共用配置模型、校验及 C 代码生成。
  - **待评审**　模式细节、GUI 框架、导入范围和工具分发方式。
- **OS 与 MCU**
  - **已确定**　优先复用现有 OS，通过 SchM 和平台适配隔离具体 OS、MCAL 与 SDK。
  - **待评审**　首个板卡、OS、工具链及厂商驱动组合。

`aosar` 维护项目方向和[共享贡献规范](CONTRIBUTING.zh-CN.md)。`aosar-classic` 维护[架构与模块边界](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.zh-CN.md)、配置要求和[各阶段验收条件](https://github.com/aosars/aosar-classic/blob/main/docs/roadmap.zh-CN.md)。两仓库同步维护中英文文档，在发布前各自整理中英文更新日志。

## Classic 里程碑

- **当前主机测试**　检查[公共基础类型][types]，按[接收契约][rx]验证 `CanIf → LSduR → PduR → Com`
  的两条默认路由。
- **v0.1**　用两套可替换的手写 ECU 配置验证主机接收，在无测试依赖时链接主机程序。
- **v0.2**　验证单个 I-PDU 的多信号接收、发送请求、忙状态、发送确认和控制器状态变化。
- **收发验证后**　用 Rust CLI 生成配置替换手写配置，复验 RX-01 至 RX-08，并通过 RX-09 检查句柄稳定性和无效输入拒绝行为。
- **v0.3**　在一个经评估的 MCU、OS 和驱动组合上验证真实 CAN 收发。
- **v0.4**　通过 CanTp 和 Dcm 验证选定的 UDS 服务。
- **v0.5**　通过 NvM、MemIf、Fee 和目标存储驱动验证数据持久化。
- **v0.6**　通过 EcuM、BswM、ComM、CanSM 协调启动、关闭和通信模式。
- **v0.7**　通过 CanNm 验证网络唤醒、保持和休眠。
- **v0.8**　用最小 RTE 连接示例应用和已验证的 BSW 服务。
- **v0.9**　用 CLI 和 GUI 完成同一参考 ECU 的配置、生成和集成回归。
- **v1.0**　按公开的模块、配置和平台支持矩阵复现构建与测试，查阅兼容性、偏差和迁移说明。

## 配置工具与平台演进

- **配置工具**　拟由 `aosar-configurator` 承载。先用 CLI 打通 YAML 输入、ECUC 概念模型、校验与 C
  文件生成，便于自动化验证。GUI 复用同一 Rust
  核心，提供编辑、引用导航、诊断定位和生成预览。详见[配置工具设计](https://github.com/aosars/aosar-classic/blob/main/config/README.zh-CN.md)。
- **格式与绑定阶段**　分别规划 DBC 通信矩阵导入和 ARXML 交换。优先支持 Pre-Compile，再评估 Link-Time 和 Post-Build。每种格式和阶段单独声明支持范围。
- **平台**　先用主机串行调度，再评估现有 MCU OS 或 FreeRTOS，后续可接入 Zephyr 或 AUTOSAR OS。YTM32B1ME05
  是候选目标。选择依据包括驱动能力、实时性、资源、许可和可复现的板级测试。
- **后续仓库**　参考工程可独立为 `aosar-examples`。仅在现有 OS 无法满足已验证需求时评估 `aosar-os`。Classic
  集成边界验证后再评估 Adaptive/SOA 和 `aosar-adaptive`。上述仓库名称均为规划。

## 标准维护与发布

参考版本升级时，先比较受影响的需求、接口、配置和生成结果，评估移植成本并重跑相关回归，再决定采用范围。模块按需求编号追踪设计、实现、测试和偏差。C 实现以
MISRA C:2025 为编码基线，记录规则检查结果与偏差理由，按功能评估 ISO 11898、ISO 15765-2 和 ISO
14229。功能安全与网络安全目标由具体项目按 ISO 26262、ISO/SAE 21434 等另行评估。

AOSAR 自有代码与文档采用 [Apache-2.0](LICENSE)。外部规范、工具、OS 和厂商材料分别审查使用与分发条件。项目不声明完整
AUTOSAR 合规或功能安全认证。

[types]: https://github.com/aosars/aosar-classic/blob/main/docs/foundation-types.zh-CN.md
[rx]: https://github.com/aosars/aosar-classic/blob/main/docs/rx-contract.zh-CN.md
