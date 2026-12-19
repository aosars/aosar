# 参与 AOSAR

简体中文 | [English](CONTRIBUTING.md)

本文是 AOSAR 各仓库共同遵循的贡献与变更记录规范。`aosar` 负责共享规范和项目方向；`aosar-classic` 负责 Classic 设计、代码、测试及本仓库的更新日志。共享规则在此维护，其他仓库引用链接，不复制另一套规则。中英文版本含义一致：同一改动同时更新两份文档，差异通过评审解决。

AOSAR 自有的代码与文档采用 [Apache-2.0](LICENSE) 许可证。仅提交你有权按这些条款贡献的材料。请勿提交厂商 SDK/MCAL
源码、产品专有信息或无权分享的材料。外部操作系统、SDK/MCAL 组件、AUTOSAR
规范及其他第三方材料仍适用各自的条款，本仓库不会为其重新授权。接受贡献前，应审查来源与许可。

## 第三方依赖

依赖有变化时，按[共享规范](dependencies/README.zh-CN.md)核对许可，
更新[本仓库登记表](dependencies/registry.csv)。开发工具和主机测试免填评审表。
固件、对外交付或闭源再授权需引用相应用途的评审结论。
日常检查由 CI 运行。发布前用 `python tools/check_dependencies.py --release` 核对声明。
检查器变更时同步使用仓库的副本，运行 `python -B tools/test_dependencies.py`。

可选用 Ruff 格式化 Python 代码。仓库根目录的 `pyproject.toml` 将行宽设为 100 个字符。

## 提出并评审变更

说明问题、范围及用户影响。设计 BSW 接口或配置前，先核对目标版本的适用条款，明确适用条件、项目裁剪和偏差。
实现前确定预期行为和验收用例。区分设计提案与已验证的行为。

使用聚焦的分支和 PR 检查清单。讨论、说明、提交信息和 PR 均可使用中文或英文。中英文文档一起更新；API
标识符和命令语法不翻译。设计或验证尚未完成时，可使用草稿 PR。

## 提交信息

遵循
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/zh-hans/v1.0.0/)。项目人工编写的提交信息和
PR 标题采用以下结构：

```text
type(optional-scope)!: 简明描述或 concise description

可选正文，说明原因和可观察到的影响。

BREAKING CHANGE: 适用时说明不兼容的契约变化及迁移方式
```

范围和 `!` 均可省略。正文或脚注与标题之间留空行。破坏性变更可使用 `!`、`BREAKING CHANGE:` 脚注或
`BREAKING-CHANGE:` 脚注标记，任何提交类型都可能包含破坏性变更。即使只使用 `!`，也应在正文或 PR
中交代新旧契约及迁移方式。这是项目的评审要求，不是规范额外强制要求必须有脚注。

项目采用的类型为
`feat`、`fix`、`docs`、`refactor`、`perf`、`test`、`build`、`ci`、`style`、`chore`、`revert`。
这是项目选择的词汇表，不是原规范限制的封闭列表。为保持一致，推荐类型小写；解析不区分大小写。范围可使用模块或关注点，例如
`canif`、`config`、`host`、`architecture`。描述允许使用中文。

以下为未来变更的假设示例，不代表当前已有能力：

```text
feat(canif): handle receive indications for reviewed routes
fix(config): reject an out-of-range route identifier
docs(architecture): 明确尚未决定的执行上下文
refactor(config)!: remove the legacy configuration field

BREAKING-CHANGE: replace the old field with the reviewed schema; regenerate configuration
```

按目的拆分提交，评审修正并入对应的未发布提交。改写已发布历史须经仓库所有者明确批准。无需追溯检查规范采用前的历史。
Git 自动生成的 merge/revert
信息属于人工提交约定的例外；人工编写的回退提交可采用 `revert:`，正文说明被回退的提交及回退后的行为。

本文不指定或配置仓库合并方式。PR 标题符合规范不等于提交均已验证：使用 squash 时，评审最终压缩提交信息；使用 rebase/merge 时，评审将进入历史的人工提交。维护者在合并前完成适用的检查。

## 发布流程

普通 PR 无需修改更新日志。发布前，维护者按
[Keep a Changelog 1.1.0](https://keepachangelog.com/zh-CN/1.1.0/)
手工整理[英文](CHANGELOG.md)和[中文](CHANGELOG.zh-CN.md)更新日志，重点说明用户可见的变化和不兼容变更的迁移步骤，省略空类别。

1. 在两份日志的 `## [Unreleased]` 下方为每个版本添加一个 `## [X.Y.Z] - YYYY-MM-DD`
   章节。两版使用相同的版本号和有效日期。用 `###` 标记类别，每版至少包含一条可见的无序列表条目。
   链接采用带绝对 URL 的行内写法，确保在发布正文中仍可访问。
2. 核对两版内容和链接，同步更新两份 README 的版本徽章。提交后在批准发布的提交上打标签。
3. 在要发布的仓库推送新的 `vX.Y.Z` 标签。[发布工作流](.github/workflows/release.yml)在同一个 GitHub
   Release 正文中完整展示该版本的中英文说明。

工作流核对版本和日期，检查两版是否包含非空的无序列表，并在发布前确认远端标签仍指向触发工作流的提交。

发布标签必须受保护，禁止修改和删除。已发布版本如需更正，使用新版本号。

## 版本与验证

当前未声明软件发布。[Semantic Versioning 2.0.0](https://semver.org/lang/zh-CN/spec/v2.0.0.html)
是拟采用的发布方案，1.0 之前的兼容性策略与首个版本号尚待确定，应在首次打标签前批准。提交类型和破坏性标记为该决策提供信息，不自动决定版本升级。CMake
中的 `0.0.0` 只是骨架项目值，不是已发布版本。

代码改动运行文档中的构建和测试；同时评审双语事实、相对链接、许可状态及架构表述。
