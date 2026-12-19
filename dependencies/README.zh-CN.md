# AOSAR 第三方依赖

[English](README.md) · [登记表](registry.csv) · [交付评审示例](REVIEW.zh-CN.md)

## 日常开发

- **没有依赖变更**　正常开发即可。无需填表或手动运行检查。
- **CI、工具、文档构建和主机测试**　确认来源与许可，在使用仓库登记一次即可。
  同一组件和版本用在多个工作流时共用一行。Action 可以继续使用 `@v7`。
  升级时看一下条款是否变化，更新版本与依据。移除最后一处使用时删行。
- **固件、客户交付或闭源再授权**　先确认相应用途的权利。把评审结论写在 PR
  或内部记录中，在登记表引用即可。可参考[简表](REVIEW.zh-CN.md)，已有记录不用重填。
  例如 Classic 按测试用途分别登记 CMock、Unity 和 CException。把测试程序交给客户时，
  要重新核对随包声明。

来源不明、没有许可或条款有冲突时先暂停相关使用。厂商 SDK、MCAL 和客户资料留在仓库外。
若工具将代码、模板或静态资源带入输出，单独审查随输出交付的部分。

## 直接依赖

在各仓库的 `dependencies/registry.csv` 中按来源和版本去重，复用时按实际最严格的用途登记。
例如，同一 Git 提交同时用于 CI 和固件时，只登记一行 runtime，评审覆盖两种用途。
仅在 `tests/` 与 `tools/` 共用时，按实际用途选 test、tool 或 build 登记一行即可。
后续用于产品时须重新评审。

- `scope` 使用 ci、docs、test、build 或 tool。进入运行代码用 runtime，
  随包交付用 ship，涉及闭源再许可用 commercial。
- `source` 和 `revision` 沿用清单中的地址和版本。Action 用 GitHub 地址及版本标签或提交号，
  Python 用 PyPI 项目地址和版本，Git 子模块用上游地址及 Git 记录的提交号。
  匹配 GitHub 仓库根地址时忽略大小写和末尾的 `.git`，不同 Action 子路径仍分开处理。
  发布 CSV 保留每处声明的原始地址。
- `license` 填许可标识（如 `MIT`）、表达式（如 `MIT OR Apache-2.0`）
  或有明确依据的 `LicenseRef-…`，`evidence` 填上游条款链接。
  检查器会拒绝常见占位值、顺序错误的括号、缺少操作数的表达式和空的 `LicenseRef-` 标识。
  实际许可条款和兼容性仍需人工核实。
- `review` 日常留空。runtime、ship、commercial 填通过记录的 HTTPS 链接或编号，
  例如 `PR-42` 或 `review-2026-07`。编号前缀由字母和数字组成，以字母开头，
  后接用短横线分隔的数字。合同和个人资料不公开。用途、权利或版本变化时重新确认。

Classic 的站点分发使用一份[站点清单][site]和一份[分发评审][decision]。
构建工具仍登记在 CSV 中。站点资源变化时，一起核对内嵌库、图标、搜索源码和可选的覆盖率资源。
离线站点附带同版本的清单。发布时保留清单作为依据，改作其他用途时另行评审。

## 检查和发布

在仓库根目录使用 Git 和 Python 3.10+。命令不下载依赖。

```sh
python tools/check_dependencies.py
python tools/check_dependencies.py --release
```

日常检查对工具版本差异、遗漏和多余登记给出提示。许可不清、用途冲突或缺少交付评审依据会报错。
主仓库运行准入检查，Classic 在 Linux 主机测试中检查一次。
Pages 单独检查站点，站点清单不计入 `--release` 输出的 CSV。

发布检查要求递归子模块已初始化，登记与实际声明一致，输出按路径展开的 CSV。

- 每个 Action 引用单独写一行，例如 `- uses: actions/checkout@v7`。
  不支持行内映射和跨行的 Action 引用。
- Python 依赖按 `name==version` 固定版本，写入 `requirements.txt`、`requirements.in`
  或 `requirements/` 下的 `.txt`、`.in` 文件。`requirements-dev.txt`、
  `test-requirements.txt` 等文件在包含包声明时也会检查。普通需求文档放在该目录之外。
- `pyproject.toml` 仅配置 Ruff、Black 或 isort 时无需登记。
  Python 3.10 下仅豁免 Ruff 和 Black 的简单行宽配置。
  依赖声明、构建配置、未知配置段或无法解析的 TOML 须在发布前处理。
- 发布前处理尚不支持的清单、CMake 外部下载和散装第三方源码。
  单独的 `find_package` 查找仅作提示，查找系统 Threads 时保持静默。

检查器无法验证评审真实性或发现所有间接依赖。

正式交付时以实际包、链接映射和构建记录补齐版本快照、传递依赖、SBOM、许可声明及应提供的源码。
Action 标签可移动，需要复现时从运行记录补上实际提交。第三方材料从自有商业授权范围中单列。

检查器在主仓库维护。修改后同步使用仓库的副本，并运行 `python -B tools/test_dependencies.py`。

[site]: https://github.com/aosars/aosar-classic/blob/main/docs/site/third-party.json
[decision]: https://github.com/aosars/aosar-classic/blob/main/docs/third-party.zh-CN.md
