# Coevolve

**Human-AI Co-evolutionary System** 是一套以意图、共享认知、证据和价值判断为核心的人机协作理念。这个仓库把它拆成稳定的协作模型和当前的 Codex 适配层。

它帮助人和 AI 理解彼此、发现未知、取得现实反馈，并把有长期价值的认识变成可复用能力。不同项目可以按自己的风险和不确定性选择协作方式。

## 这个仓库提供什么

- 一份简明的理念模型，帮助团队理解协作中的已知、未知、意图和证据。
- 一组 Codex skills，用于初始化项目、诊断和迁移老项目，以及同步项目认知。
- 一个最小项目入口模板，让项目按需建立共享认知，不预先铺设庞大的文档和流程。

## 快速开始

安装后，在目标项目里启动新的 Codex 会话，运行 `$coevolve-init`。它会先根据项目情况与方向状态建立足够的共同理解。方向开放时可以先讨论，不会把 AI 的提议写成已采纳的决定。只有当下一步清楚且在工作范围内时，才更新最小的相关入口。一次有价值的初始化对话可以不改文件。

CLI 首次安装分为添加 marketplace 和安装插件两条命令。此后，每个项目用一次 `$coevolve-init` 建立入口。桌面端可以在 Plugins Directory 中完成插件安装。

更新已安装的 CLI 插件时，运行 `codex plugin marketplace upgrade coevolve`。有意义的工作告一段落时，AI 会推荐当前最值得推进的一项工作并说明理由；若它需要你判断或授权，会指出具体事项。

现有项目可运行 `$coevolve-diagnose` 做独立诊断。需要同步近期变化时运行 `$coevolve-brief`。运行 `$coevolve-migrate` 时，可基于已有诊断或对当前范围的调查推进改动。

远程仓库地址确定并发布后，Codex CLI 用户可这样安装：

```bash
codex plugin marketplace add yaoqih/coevolve
codex plugin add coevolve@coevolve
```

GitHub 仓库地址是 [github.com/yaoqih/coevolve](https://github.com/yaoqih/coevolve)。本地贡献者可按 [Codex 安装说明](docs/codex-setup.md) 安装和验证。

插件安装与启用之后，新项目在目标目录调用 `$coevolve-init` 开始采用。初始化不要求预先决定文档结构。插件提供按需调用的 Skill，目标项目的 `AGENTS.md` 和已有文档保存长期项目认知。每次有意义的变化主动同步属于协作指导，当前 Coevolve 插件未附带生命周期 Hook 来强制触发或保证送达。

## 使用方式

### 新项目

在目标目录运行 `$coevolve-init`。方向开放时，AI 会先用大白话讲清目标、当前阶段和选择之间的依赖，主动指出容易遗漏的问题，让你选择深入方向。零散想法用于补充全景，“继续”沿用已明确的范围。AI 可以自主查清低成本事实，昂贵的研究或行动超出已授权范围时会先说明代价并等你决定。简单任务保持轻量。见[语音教练的讨论示例](docs/adoption.md#新项目)。

也可以从 `templates/new-project/` 复制最小入口，再按真实需要演化。

### 现有项目

先运行 `$coevolve-diagnose`。诊断会按当前问题读取项目入口和相关证据，识别认知差异、重复成本、可由 AI 补充的认知，以及需要现实反馈的未知问题。诊断不修改项目文件。

用户已经授权应用某项明确、低风险且可恢复的建议时，`$coevolve-migrate` 可以直接实施并展示差异。涉及冲突、重要价值选择或高后果操作时再询问。

### 只了解理念

从 [核心模型](docs/core-model.md) 开始，再查看 [采用与迁移](docs/adoption.md) 和 [诊断框架](docs/diagnostic.md)。

## 当前适配范围

理念模型保持 Agent 中立。当前提供 Codex Plugin、独立 Skill 和项目级 `AGENTS.md` 模板。Codex CLI 和桌面端可使用 Plugin，IDE 扩展可通过项目 `.agents/skills/` 加载独立 Skill。Codex 支持用户或项目级生命周期 Hook，也允许已启用插件打包 Hook。当前 Coevolve 插件没有打包生命周期 Hook。生命周期 Hook 需要用户审阅并信任，而包含 Hook 的插件不符合 OpenAI 公共插件目录上架条件，部署与体验仍需单独评估。项目现阶段采用由 `$coevolve-init` 建立协作入口。

## 设计约束

- Understand、Research、Decide & Plan、Execute、Verify & Review、Ship & Observe、Learn 是七组可组合活动，不是固定门禁。
- 新项目只获得最小入口，决策、评估、实验和 Skill 按实际摩擦逐渐增加。
- 老项目按当前意图和授权确定诊断与迁移范围，避免每项变更都经过同一串活动。
- 诊断结论必须引用项目内的证据，并区分观察、推断和建议。
- 每次新增资产都要降低未来的理解、沟通、实现或验证成本。
- 项目规模增长时，协作材料不应按同样比例膨胀。

## 仓库结构

```text
docs/                 理念、采用和诊断说明
plugins/coevolve/     Codex Plugin 与相关 skills
templates/new-project/ 新项目的最小入口模板
.agents/plugins/      本地开发用的插件市场清单
```

当前实现是 Codex 适配层，不代表多人多 AI 协作已经完整实现。此仓库提供项目入口模板，GitHub Template 功能保持关闭，避免把整套工具仓库复制进每个新项目。
