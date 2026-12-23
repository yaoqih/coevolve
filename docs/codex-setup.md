# Codex 安装与使用

## 从远程仓库安装

```bash
codex plugin marketplace add yaoqih/coevolve
codex plugin add coevolve@coevolve
codex plugin list
```

第一条命令添加插件市场来源，第二条安装插件，第三条确认安装状态。之后在目标项目目录启动新的 Codex CLI 会话，调用 `$coevolve-init`、`$coevolve-diagnose`、`$coevolve-brief` 或 `$coevolve-migrate`。新会话会加载刚安装的 Skill。

## 在本地验证插件

在 Coevolve 仓库根目录运行：

```bash
codex plugin marketplace add ./
codex plugin add coevolve@coevolve
codex plugin list
```

安装后启动新的 Codex CLI 会话，再从目标项目调用对应 Skill。桌面端可在 Plugins Directory 中选择已添加的 marketplace，检查插件后安装。

## 在新项目采用

打开目标项目后调用 `$coevolve-init`。Skill 会按需核对项目目标、已有决定、真实命令、技术实现和不确定性。方向开放时先用具体情境说明理解和备选实现，讨论无需按阶段填表。若一次交流已足以形成后续工作依据，再建立或更新最小的项目级 `AGENTS.md`。目标不完整但不影响当前工作时可以保留为未知。问题能从项目资料、技术研究或实验中解答时由 AI 先查。缺失的人类背景会改变产品价值、技术承诺或授权时，再邀请用户决定。

手工采用时，可从 `templates/new-project/AGENTS.md` 开始。把模板复制到新项目后，填入真实目标和命令。既有 `AGENTS.md` 应先审阅并合并，避免覆盖项目自己的约定。

## 诊断、简报与迁移老项目

- `$coevolve-diagnose` 只读分析项目，给出证据范围、事实与推断、认知缺口、可由 AI 补充的方向和仍需现实验证的问题。
- `$coevolve-brief` 从负责人视角汇总项目方向、价值链、关键系统能力、重要实现与运行变化、证据和未知，并指出哪些选择值得人参与。结论附上来源。只在相关时展开技术路线、数据、成本、可靠性与恢复细节。
- `$coevolve-migrate` 根据用户授权应用具体建议。明确、低风险且可恢复的更改可以自主完成。遇到互相冲突的约定、价值选择或高后果操作时，Skill 才会询问。

## IDE 扩展

Codex Plugin 可在 CLI 和桌面端使用，IDE 扩展不支持 Plugin。IDE 扩展可以直接发现项目内的独立 Skill。把本仓库中的 Skill 目录复制到目标项目 `.agents/skills/`：

```bash
mkdir -p /path/to/project/.agents/skills
cp -R plugins/coevolve/skills/coevolve-* /path/to/project/.agents/skills/
```

从 Coevolve 仓库根目录运行复制命令。再将 `templates/new-project/AGENTS.md` 的适用内容合并到目标项目入口。独立 Skill 可在 CLI、IDE 扩展和桌面工作流中使用。

## Hooks 的适用边界

Codex 支持不同作用域的生命周期 Hook，也支持启用插件附带 Hook。它们需要用户审阅和信任。Hook 可以在支持的事件前后提供上下文、显示提醒或阻止某些受支持的工具调用。它不能判断用户是否理解或同意一项设计，也不能覆盖每一种外部变化。PreToolUse 的补充上下文不保证模型在工具执行前重新判断。

当前 Coevolve 插件没有附带 Hook。先通过项目指导和试用观察协作摩擦，只有一个明确、重复且 Hook 确实覆盖的遗漏能够被检验时，才评估加 Hook。带 Hook 的插件目前不符合 OpenAI 公共插件目录的上架条件。当前具体支持范围以 [Codex Hooks 官方文档](https://learn.chatgpt.com/docs/hooks) 和发布目标为准。

## 官方资料

- [Codex `AGENTS.md` 指南](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [创建和使用 Skills](https://learn.chatgpt.com/docs/build-skills)
- [Codex CLI Plugin 命令](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-plugin)
- [Codex Plugin 浏览与安装](https://learn.chatgpt.com/docs/plugins#plugin-browser-in-codex-cli)
- [打包和分发 Plugins](https://developers.openai.com/plugins/build/plugins)
