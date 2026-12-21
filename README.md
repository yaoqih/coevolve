# Coevolve

**Human-AI Co-evolutionary System** 是一套以意图、共享认知、证据和价值判断为核心的人机协作理念。这个仓库把它拆成稳定的协作模型和当前的 Codex 适配层。

它帮助人和 AI 理解彼此、发现未知、取得现实反馈，并把有长期价值的认识变成可复用能力。不同项目可以按自己的风险和不确定性选择协作方式。

## 这个仓库提供什么

- 一份简明的理念模型，帮助团队理解协作中的已知、未知、意图和证据。
- 一组 Codex skills，用于初始化项目、诊断和迁移老项目，以及同步项目认知。
- 一个最小项目入口模板，让项目按需建立共享认知，不预先铺设庞大的文档和流程。

## 快速开始

安装后，在目标项目里启动新的 Codex 会话，运行 `$coevolve-init`。一次调用会检查现有入口，并建立或更新项目协作说明。

CLI 首次安装分为添加 marketplace 和安装插件两条命令。此后，每个项目用一次 `$coevolve-init` 建立入口。桌面端可以在 Plugins Directory 中完成插件安装。

现有项目可运行 `$coevolve-diagnose` 做独立诊断。需要同步近期变化时运行 `$coevolve-brief`。运行 `$coevolve-migrate` 时，可基于已有诊断或对当前范围的调查推进改动。

远程仓库地址确定并发布后，Codex CLI 用户可这样安装：

```bash
codex plugin marketplace add yaoqih/coevolve
codex plugin add coevolve@coevolve
```

GitHub 仓库地址是 [github.com/yaoqih/coevolve](https://github.com/yaoqih/coevolve)。本地贡献者可按 [Codex 安装说明](docs/codex-setup.md) 安装和验证。

插件安装与启用之后，新项目在目标目录调用一次 `$coevolve-init` 即可建立项目级入口。插件安装提供可复用能力，目标项目里的 `AGENTS.md` 和项目文档保存长期上下文。

## 使用方式

### 新项目

在空项目或刚创建的仓库中运行 `$coevolve-init`。它会识别已有入口和技术信息，提取关键意图，并补充缺少的协作上下文。缺少会影响决策的人类背景时再提问，不会替项目编造愿景。

也可以从 `templates/new-project/` 复制最小入口，再按真实需要演化。

### 现有项目

先运行 `$coevolve-diagnose`。诊断会按当前问题读取项目入口和相关证据，识别认知差异、重复成本、可由 AI 补充的认知，以及需要现实反馈的未知问题。诊断不修改项目文件。

用户已经授权应用某项明确、低风险且可恢复的建议时，`$coevolve-migrate` 可以直接实施并展示差异。涉及冲突、重要价值选择或高后果操作时再询问。

### 只了解理念

从 [核心模型](docs/core-model.md) 开始，再查看 [采用与迁移](docs/adoption.md) 和 [诊断框架](docs/diagnostic.md)。

## 当前适配范围

理念模型保持 Agent 中立。当前提供 Codex Plugin、独立 Skill 和项目级 `AGENTS.md` 模板。Codex CLI 和桌面端可使用 Plugin，IDE 扩展可通过项目 `.agents/skills/` 加载独立 Skill。Codex 没有由仓库直接设置的全局协作模式开关，项目采用由 `$coevolve-init` 在目标仓库中完成。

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
