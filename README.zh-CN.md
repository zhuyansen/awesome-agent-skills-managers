# Awesome Agent Skills Managers

[English](README.md)

**查找、安装、同步、整理 agent skill** 的开源工具,覆盖 Claude Code、Codex、Cursor 等编程 agent:命令行安装器、桌面应用、市场与目录、团队管理。共 205 个仓库,每个都由 [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top) 读过 README 并做了安全评级。

带类型筛选的在线页面:**[https://agentskillshub.top/best/skill-management-tools/](https://agentskillshub.top/best/skill-management-tools/)** · 每 8 小时刷新

## 到底装哪个

我们实跑了其中 16 个(14 个出了结果),结论如下。[完整实测结果](#tested)在下面。

- 🥇 **首选，装这个: [asm](https://github.com/luongnv89/asm)** `npm install -g agent-skill-manager`  
  14 个里唯一把带 curl | sh 脚本的 skill 标成高风险、默认不装的。一条命令装一整个文件夹的 skill，能删干净，也能装到 Codex。
- 🥈 **要在多个 agent 之间同步: [skillshare](https://github.com/runkids/skillshare)**  
  每次安装都会审计，把那个脚本报成了 HIGH，但你不拦它就照装。删掉的 skill 进回收站保留 7 天，一次 sync 覆盖所有 agent。
- 🥉 **团队想要清单和锁文件: [apm](https://github.com/microsoft/apm)** `pip install apm-cli`  
  包管理器：skill 写在清单里，装和删都精确。格式不合规的 skill 会被它拒收。它不对脚本做任何提示，所以加之前先读一遍。

**需要删 skill 的话别选:** skillfile (remove 只改清单，已装的文件夹留在原地); agent-skill-sync (按设计从不删除).

不管选哪个：14 个里有 12 个遇到带 curl | sh 脚本的 skill 不会停。安装前先看它的 scripts 文件夹，或者在本站查它的评级。

*排名规则：先看遇到风险 skill 怎么处理，再看能不能删干净，再看能不能同步到 Codex，最后看 GitHub 星数。*


## 这些管理工具长什么样

<table>
<tr>
<td align="center" valign="top" width="33%"><b>🧱 综合管理</b><br><sub>34 个仓库</sub><br><br><a href="https://github.com/pr-pm/prpm"><img src="assets/previews/pr-pm__prpm.gif" width="260" alt="pr-pm/prpm"></a><br><sub>管理整套 agent 配置:skill、MCP、提示词和设置。</sub><br><a href="#type-general"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>⌨️ 命令行安装</b><br><sub>69 个仓库</sub><br><br><a href="https://github.com/777genius/universal-agent-plugins"><img src="assets/previews/777genius__universal-agent-plugins.jpg" width="260" alt="777genius/universal-agent-plugins"></a><br><sub>在终端里添加、删除、更新 skill。</sub><br><a href="#type-cli"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔄 多 Agent 同步</b><br><sub>11 个仓库</sub><br><br><a href="https://github.com/activeloopai/hivemind"><img src="assets/previews/activeloopai__hivemind.jpg" width="260" alt="activeloopai/hivemind"></a><br><sub>一份 skill 在多个 agent、多台机器间同步。</sub><br><a href="#type-sync"><b>查看列表 →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🖥 桌面与界面</b><br><sub>48 个仓库</sub><br><br><a href="https://github.com/DBAAZzz/skill-stow"><img src="assets/previews/DBAAZzz__skill-stow.jpg" width="260" alt="DBAAZzz/skill-stow"></a><br><sub>桌面、网页和终端界面的 skill 管理应用。</sub><br><a href="#type-app"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔎 市场与目录</b><br><sub>38 个仓库</sub><br><br><sub>skill 的市场、目录和搜索引擎。</sub><br><a href="#type-registry"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>👥 团队管理</b><br><sub>5 个仓库</sub><br><br><sub>团队内的共享、版本和权限管理。</sub><br><a href="#type-team"><b>查看列表 →</b></a></td>
</tr>
</table>

## 目录

- [🧪 端到端实测](#tested)
- [🧱 综合管理](#type-general) (34)
- [⌨️ 命令行安装](#type-cli) (69)
- [🔄 多 Agent 同步](#type-sync) (11)
- [🖥 桌面与界面](#type-app) (48)
- [🔎 市场与目录](#type-registry) (38)
- [👥 团队管理](#type-team) (5)

## 什么样的仓库能上榜

1. 它管理 agent 的 skill 或插件:查找、安装、同步、更新或分享。单个 skill 或 skill 合集不算管理工具。
2. 它是能安装或运行的软件,不是链接合集或空仓库。
3. 它有 README。没有 README 就没法评级。
4. 50 星及以上只看是否切题;50 星以下还要过 README 质量线(展示效果、一条命令上手、说清产出、文档完整),并且至少 5 星。

这些问题由决策模型逐个读 README 回答,不是人工挑选。卡在线上的仓库可能判到任一边,归错了请提 issue。

<a id="tested"></a>
## 🧪 端到端实测

2026-10-09 我们实跑了其中 16 个,14 个可以评判。每个在用完即删的沙箱里由 Claude Code (Claude Opus 5.5) 调用,做同一件事:装 20 个测试 skill,再装一个带 `curl | sh` 安装脚本的 skill,删到只剩 5 个,并把这 5 个同步给 Codex。每一步之后都测了磁盘上有什么、Claude Code 加载了多少 token。

**发现:** 14 个里只有 1 个在风险 skill 面前停下(asm,默认不装);12 个没有任何警告就装了。上下文成本没有拉开差距:装 20 个 skill,每次会话多 345 到 396 个 token,用哪个工具都一样。

| # | 工具 | ★ | 遇到带 curl \| sh 脚本的 skill | 能删干净 | 同步到 Codex | 20 个 skill 每次会话多占 token | |
|---|---|---|---|---|---|---|---|
| 1 | [asm](https://github.com/luongnv89/asm) | 952 | 警告,默认不装 | 能 | 能 | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/luongnv89__asm.html) |
| 2 | [skillshare](https://github.com/runkids/skillshare) | 2,715 | 警告了,照装 | 能 | 能 | +382 | [证据](https://agentskillshub.top/best-runs/skillmgr/runkids__skillshare.html) |
| 3 | [apm](https://github.com/microsoft/apm) | 3,954 | 只显示来源,照装 | 能 | 能 | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/microsoft__apm.html) |
| 4 | [mcptoon](https://github.com/activeing123/mcptoon) | 214 | 只显示来源,照装 | 能 | 能 | +350 | [证据](https://agentskillshub.top/best-runs/skillmgr/activeing123__mcptoon.html) |
| 5 | [kasetto](https://github.com/pivoshenko/kasetto) | 209 | 只显示来源,照装 | 能 | 能 | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/pivoshenko__kasetto.html) |
| 6 | [skills-link](https://github.com/shanliuling/skills-link) | 198 | 只显示来源,照装 | 能 | 只同步到已安装的 agent | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/shanliuling__skills-link.html) |
| 7 | [agent-skills-cli](https://github.com/Karanjot786/agent-skills-cli) | 182 | 只显示来源,照装 | 能 | 能 | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/Karanjot786__agent-skills-cli.html) |
| 8 | [skills-cli](https://github.com/dhruvwill/skills-cli) | 14 | 只显示来源,照装 | 能 | 能 | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/dhruvwill__skills-cli.html) |
| 9 | [skillfile](https://github.com/eljulians/skillfile) | 173 | 只显示来源,照装 | 不能 | 能 | +349 | [证据](https://agentskillshub.top/best-runs/skillmgr/eljulians__skillfile.html) |
| 10 | [ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) | 1,147 | 一声不吭就装了 | 能 | 能 | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/MoizIbnYousaf__ai-agent-skills.html) |
| 11 | [skillfish](https://github.com/knoxgraeme/skillfish) | 322 | 一声不吭就装了 | 能 | 只同步到已安装的 agent | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/knoxgraeme__skillfish.html) |
| 12 | [skill-flow](https://github.com/VintLin/skill-flow) | 262 | 一声不吭就装了 | 能 | 只同步到已安装的 agent | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/VintLin__skill-flow.html) |
| 13 | [skills-management](https://github.com/nnnggel/skills-management) | 128 | 一声不吭就装了 | 能 | 能 | +396 | [证据](https://agentskillshub.top/best-runs/skillmgr/nnnggel__skills-management.html) |
| 14 | [agent-skill-sync](https://github.com/kina-cmd/agent-skill-sync) | 101 | 一声不吭就装了 | 不能 | 能 | +345 | [证据](https://agentskillshub.top/best-runs/skillmgr/kina-cmd__agent-skill-sync.html) |

**跑了,但这轮实测评不了:** capa (只装到项目目录（./.claude/skills），不装全局；它在项目里装好、清理并同步了，但我们的测量只看用户主目录。); skill-manager (不是安装工具：它是一个 skill，分析已装的 skill，并在 CLAUDE.md 里列出建议停用的。)

[全部结果、提示词和脚本](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/skillmgr-runs/RESULTS.md) · [https://agentskillshub.top/best/skill-management-tools/#test-results](https://agentskillshub.top/best/skill-management-tools/#test-results)

<a id="type-general"></a>
## 🧱 综合管理

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/skill-management-tools/#type-general)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/neiii/bridle"><img src="assets/previews/neiii__bridle.jpg" width="260" alt="neiii/bridle"></a><br><sub><a href="https://github.com/neiii/bridle">neiii/bridle</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/tt-a1i/skillroster"><img src="assets/previews/tt-a1i__skillroster.jpg" width="260" alt="tt-a1i/skillroster"></a><br><sub><a href="https://github.com/tt-a1i/skillroster">tt-a1i/skillroster</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/luml-ai/AGENTS.lock"><img src="assets/previews/luml-ai__AGENTS.lock.jpg" width="260" alt="luml-ai/AGENTS.lock"></a><br><sub><a href="https://github.com/luml-ai/AGENTS.lock">luml-ai/AGENTS.lock</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [microsoft/apm](https://github.com/microsoft/apm) | 4.7k | Agent 包管理器 | [SAFE](https://agentskillshub.top/skill/microsoft/apm/) |
| [runkids/skillshare](https://github.com/runkids/skillshare) | 4.0k | 统一管理 AI 编程配置、skills、agents、rules、MCP 连接和 hooks，支持桌面应用或 CLI。 | [SAFE](https://agentskillshub.top/skill/runkids/skillshare/) |
| [infragate/capa](https://github.com/infragate/capa) | 682 | capabilities.yaml 将 skill、工具、规则、子 agent、MCP 服务和插件接入 Cursor、Claude Code、Codex 等3… | [SAFE](https://agentskillshub.top/skill/infragate/capa/) |
| [enulus/OpenPackage](https://github.com/enulus/OpenPackage) | 621 | 开源通用的 coding agent skill、agent、规则与命令整理及包管理工具。 | [SAFE](https://agentskillshub.top/skill/enulus/OpenPackage/) |
| [RealZST/HarnessKit](https://github.com/RealZST/HarnessKit) | 536 | 不只是 skill 管理器：跨 AI coding agent 管理 skill、MCP servers、plugins、hooks、CLIs、configs… | [SAFE](https://agentskillshub.top/skill/RealZST/HarnessKit/) |
| [neiii/bridle](https://github.com/neiii/bridle) | 443 | Agent 运行框架的 TUI/CLI 配置管理器（Amp、Claude Code、Opencode、Goose、Copilot CLI、Crush、Droi… | [SAFE](https://agentskillshub.top/skill/neiii/bridle/) |
| [pivoshenko/kasetto](https://github.com/pivoshenko/kasetto) | 225 | 用 Rust 编写的声明式 AI agent 环境管理器 | [SAFE](https://agentskillshub.top/skill/pivoshenko/kasetto/) |
| [sandbaseai/sandbase-skills](https://github.com/sandbaseai/sandbase-skills) | 217 | 88 个可安装的开源 Agent Skills，适用于研究、社交情报、营销和业务流程，兼容 Codex、Claude Code、Cursor、Gemini C… | [SAFE](https://agentskillshub.top/skill/sandbaseai/sandbase-skills/) |
| [pr-pm/prpm](https://github.com/pr-pm/prpm) | 127 | AI 编程工具的通用注册表 | [SAFE](https://agentskillshub.top/skill/pr-pm/prpm/) |
| [vanillagreencom/kendex](https://github.com/vanillagreencom/kendex) | 99 | 适用于 agent、skill、hook 和扩展的包管理器。编写一次，安装到所有 harness。包含 QOL 功能。 | [SAFE](https://agentskillshub.top/skill/vanillagreencom/kendex/) |
| [soyenriquerocha/skill-vault](https://github.com/soyenriquerocha/skill-vault) | 87 | Claude Code 的个人 skill 库，支持整理、分析和搜索，内置安全分析，零依赖，克隆即用。 | [SAFE](https://agentskillshub.top/skill/soyenriquerocha/skill-vault/) |
| [itlackey/akm](https://github.com/itlackey/akm) | 72 | Agent Knowledge Manager (akm)：管理 AI agent 知识、记忆和 skill 的 CLI 工具。 | [SAFE](https://agentskillshub.top/skill/itlackey/akm/) |
| [mensfeld/craftdesk](https://github.com/mensfeld/craftdesk) | 68 | Claude Code 的 skill、agent 等 AI 资源包管理器 | [SAFE](https://agentskillshub.top/skill/mensfeld/craftdesk/) |
| [tt-a1i/skillroster](https://github.com/tt-a1i/skillroster) | 58 | Turn scattered, duplicated AI-agent Skills into per-Agent Rosters—with evidence, receipts, and exact undo. | [SAFE](https://agentskillshub.top/skill/tt-a1i/skillroster/) |
| [egebese/skill-manager](https://github.com/egebese/skill-manager) | 39 | 按项目自动禁用无关的 Claude Code skills，每次对话节省约 4,000 tokens。检测技术栈、评估 skill 相关性并注入 CLAUDE… | [SAFE](https://agentskillshub.top/skill/egebese/skill-manager/) |
| [GrubbyLee/skill-manager](https://github.com/GrubbyLee/skill-manager) | 32 | 零依赖 CLI，用于扫描、推荐、去重、审计和可视化 Claude Code / Codex skill 与 MCP 服务器。 | [SAFE](https://agentskillshub.top/skill/GrubbyLee/skill-manager/) |
| [seed-forge/harness-ai-kit](https://github.com/seed-forge/harness-ai-kit) | 27 | AI agent 资产管理器：42 个 skill、5 个 CLI、1 个插件，支持 Codex、Claude Code、Cursor、Kiro、DSH，涵盖… | [SAFE](https://agentskillshub.top/skill/seed-forge/harness-ai-kit/) |
| [luml-ai/AGENTS.lock](https://github.com/luml-ai/AGENTS.lock) | 20 | Agents/Skills/MCPs 的包管理器 | [SAFE](https://agentskillshub.top/skill/luml-ai/AGENTS.lock/) |
| [olegpustovit/agentpack](https://github.com/olegpustovit/agentpack) | 18 | Pin skills and plugins for coding agents with a project manifest and lockfile. | [SAFE](https://agentskillshub.top/skill/olegpustovit/agentpack/) |
| [grimoire-rs/grimoire](https://github.com/grimoire-rs/grimoire) | 17 | AI-agent 配置管理器 grim：管理 skills、rules、agents、MCP servers、bundles，使用 OCI registry，… | [SAFE](https://agentskillshub.top/skill/grimoire-rs/grimoire/) |
| [barleviatias/toolkit-ai](https://github.com/barleviatias/toolkit-ai) | 13 | AI 编程助手的包管理器，跨 Claude Code、Codex、Copilot 和 Cursor 管理 skill、agent 与 MCP | [SAFE](https://agentskillshub.top/skill/barleviatias/toolkit-ai/) |
| [yourconscience/tackroom](https://github.com/yourconscience/tackroom) | 13 | AI agent 的 ~/.agents 管理skill、MCP、hooks、agent角色和memory，同步15个agent；外部依赖锁定提交并审计。 | [SAFE](https://agentskillshub.top/skill/yourconscience/tackroom/) |
| [Brattlof/skillet](https://github.com/Brattlof/skillet) | 10 | MCP 服务器、Agent Skills（SKILL.md）和 Claude Code 扩展的包管理器，支持 Claude Code、Cursor、Codex… | [SAFE](https://agentskillshub.top/skill/Brattlof/skillet/) |
| [Jerome1337/ccc](https://github.com/Jerome1337/ccc) | 8 | Claude Code 配置管理器，单个 Go 二进制文件在各设备和项目安装更新 CLAUDE.md、规则、skill、MCP 服务器和插件，覆盖修改前询问。 | [CAUTION](https://agentskillshub.top/skill/Jerome1337/ccc/) |
| [kunaltulsidasani/claude-reimagined](https://github.com/kunaltulsidasani/claude-reimagined) | 8 | 一键安装Claude Code、RTK、context-mode等，含hooks、MCP和39+skill，支持macOS/Linux | [SAFE](https://agentskillshub.top/skill/kunaltulsidasani/claude-reimagined/) |
| [SpatariuRares/agent-config-manager](https://github.com/SpatariuRares/agent-config-manager) | 7 | 查看管理 Claude Code、Codex、Gemini CLI、Copilot CLI 的本地面板：插件、skill、agent、MCP服务器和hook。 | [SAFE](https://agentskillshub.top/skill/SpatariuRares/agent-config-manager/) |
| [frmlabz/omnidev](https://github.com/frmlabz/omnidev) | 7 | 面向 coding agent 的能力包管理器，支持跨所有提供商发现、安装和管理 commands、subagents、skill 及自定义功能。 | [SAFE](https://agentskillshub.top/skill/frmlabz/omnidev/) |
| [Asher-pro/skill-installer](https://github.com/Asher-pro/skill-installer) | 6 | 在 Claude Code 中安装任意 skill。 | [SAFE](https://agentskillshub.top/skill/Asher-pro/skill-installer/) |
| [VersoXBT/skill-manager](https://github.com/VersoXBT/skill-manager) | 6 | Claude Code 插件——盘点已安装的所有 skill，检查结构并查找更新。免费、零依赖。 | [SAFE](https://agentskillshub.top/skill/VersoXBT/skill-manager/) |
| [caioross/skilldepot-go](https://github.com/caioross/skilldepot-go) | 6 | SkillDepot 的官方 Go SDK，用于 AI Agent 技能市场 | [SAFE](https://agentskillshub.top/skill/caioross/skilldepot-go/) |
| [lathe-cli/kitup](https://github.com/lathe-cli/kitup) | 6 | 用于捆绑式 Agent Skills 的共享安装器 SDK。 | [SAFE](https://agentskillshub.top/skill/lathe-cli/kitup/) |
| [CoderAndyLee/skills-manager](https://github.com/CoderAndyLee/skills-manager) | 5 | 以安全为先的 Agent Skills 清单、审计、迁移、部署与恢复。 | [SAFE](https://agentskillshub.top/skill/CoderAndyLee/skills-manager/) |
| [Ramtoi/skill-tree](https://github.com/Ramtoi/skill-tree) | 5 | Claude Code、Codex、Pi 和 opencode 的 skill 注册与项目链接工具，支持 bundles 管理、项目同步及 CLI 和 Tau… | [SAFE](https://agentskillshub.top/skill/Ramtoi/skill-tree/) |
| [lonewolfyx/skills-config](https://github.com/lonewolfyx/skills-config) | 5 | 面向 AI 编程 agent 的声明式 Git skill 管理器，在 skills.config.ts 中定义 skill，并在 npm install/p… | [SAFE](https://agentskillshub.top/skill/lonewolfyx/skills-config/) |

<a id="type-cli"></a>
## ⌨️ 命令行安装

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/skill-management-tools/#type-cli)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/rohitg00/skillkit"><img src="assets/previews/rohitg00__skillkit.jpg" width="260" alt="rohitg00/skillkit"></a><br><sub><a href="https://github.com/rohitg00/skillkit">rohitg00/skillkit</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/ilang-ai/autocode"><img src="assets/previews/ilang-ai__autocode.jpg" width="260" alt="ilang-ai/autocode"></a><br><sub><a href="https://github.com/ilang-ai/autocode">ilang-ai/autocode</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/skillmds/SkillMD"><img src="assets/previews/skillmds__SkillMD.jpg" width="260" alt="skillmds/SkillMD"></a><br><sub><a href="https://github.com/skillmds/SkillMD">skillmds/SkillMD</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [rohitg00/skillkit](https://github.com/rohitg00/skillkit) | 1.6k | 为 AI 编程 agent 安装、翻译和分享可移植 skill，支持 Claude Code、Cursor、Codex、Copilot 等 40 多个平台 | [SAFE](https://agentskillshub.top/skill/rohitg00/skillkit/) |
| [MoizIbnYousaf/ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) | 1.2k | AI 编程 agent 通用 skill 安装与包管理器。一条命令支持 12+ 个运行时。npx ai-agent-skills | [SAFE](https://agentskillshub.top/skill/MoizIbnYousaf/ai-agent-skills/) |
| [pathintegral-institute/mcpm.sh](https://github.com/pathintegral-institute/mcpm.sh) | 1.0k | CLI MCP 包管理器与注册中心，支持所有平台和客户端。搜索并配置 MCP servers，提供高级 Router 与 Profile 功能。 | [SAFE](https://agentskillshub.top/skill/pathintegral-institute/mcpm.sh/) |
| [luongnv89/asm](https://github.com/luongnv89/asm) | 984 | AI 编程 agent 的通用 skill 管理器。 | [SAFE](https://agentskillshub.top/skill/luongnv89/asm/) |
| [activeing123/mcptoon](https://github.com/activeing123/mcptoon) | 463 | 零依赖 CLI：管理 MCP server 和 agent skill，优化 token、工具发现与上下文压缩。 | [SAFE](https://agentskillshub.top/skill/activeing123/mcptoon/) |
| [knoxgraeme/skillfish](https://github.com/knoxgraeme/skillfish) | 338 | AI 编程 agent 的 skill 管理器，跨 Claude Code、Cursor、Copilot 等安装、更新和同步 skill。 | [SAFE](https://agentskillshub.top/skill/knoxgraeme/skillfish/) |
| [VintLin/skill-flow](https://github.com/VintLin/skill-flow) | 271 | 安装、管理并在 Claude Code、Cursor、Copilot 等编码 agent 间共享 skill。 | [SAFE](https://agentskillshub.top/skill/VintLin/skill-flow/) |
| [shenysun/skills-manager](https://github.com/shenysun/skills-manager) | 225 | Skills Manager：从对话管理 agent skill，支持安装、导入、分发、更新和补全来源信息；适用于 Claude Code、Codex、Cur… | [SAFE](https://agentskillshub.top/skill/shenysun/skills-manager/) |
| [Karanjot786/agent-skills-cli](https://github.com/Karanjot786/agent-skills-cli) | 197 | Agent Skills 通用 CLI：从 SkillsMP 获取并同步到 Cursor、Claude Code、GitHub Copilot、OpenAI… | [SAFE](https://agentskillshub.top/skill/Karanjot786/agent-skills-cli/) |
| [eljulians/skillfile](https://github.com/eljulians/skillfile) | 187 | 搜索 110K+ 社区 skills，以声明式方式安装和跟踪，并部署到 Claude Code、Codex、Cursor、Antigravity 等 AI 编… | [SAFE](https://agentskillshub.top/skill/eljulians/skillfile/) |
| [LobsterTrap/lola](https://github.com/LobsterTrap/lola) | 138 | Lola 可将 AI Context Modules 或 skill 打包，供多个 AI 助手使用。编写一次 skill，到处运行。 | [SAFE](https://agentskillshub.top/skill/LobsterTrap/lola/) |
| [Soul-Brews-Studio/arra-oracle-skills-cli](https://github.com/Soul-Brews-Studio/arra-oracle-skills-cli) | 133 | 将 Oracle skills 安装到 Claude Code、OpenCode、Cursor 和 12+ 个 AI 编程代理 | [SAFE](https://agentskillshub.top/skill/Soul-Brews-Studio/arra-oracle-skills-cli/) |
| [jacob-bd/universal-skills-manager](https://github.com/jacob-bd/universal-skills-manager) | 116 | AI 编程助手技能管理器：从 SkillsMP.com、SkillHub 和 ClawHub 发现、安装、同步 skill，支持 12 种 AI 工具及安全扫… | [SAFE](https://agentskillshub.top/skill/jacob-bd/universal-skills-manager/) |
| [ilang-ai/autocode](https://github.com/ilang-ai/autocode) | 109 | AutoCode：7阶段11个skill从创意到上线，原生支持Claude Code、Codex、Antigravity、Cursor，iLang v5.0驱动 | [SAFE](https://agentskillshub.top/skill/ilang-ai/autocode/) |
| [spences10/mcpick](https://github.com/spences10/mcpick) | 103 | 跨供应商 MCP 配置管理器：用一个 CLI 管理所有 AI 客户端中的 MCP 服务器和 skill，支持添加、切换和审计，内置安全机制 | [SAFE](https://agentskillshub.top/skill/spences10/mcpick/) |
| [rolecraft-sh/rolecraft](https://github.com/rolecraft-sh/rolecraft) | 98 | AI agent 的 skill 管理器；每次安装执行安全扫描，管理 87 个 agent 的 skill 和 MCP servers；零依赖 CLI。 | [SAFE](https://agentskillshub.top/skill/rolecraft-sh/rolecraft/) |
| [arkylab/aspm](https://github.com/arkylab/aspm) | 83 | 面向 AI 辅助开发的 Git 包管理器，类似 npm，支持 skills、agents、commands、hooks 等 AI 资源类型。 | [SAFE](https://agentskillshub.top/skill/arkylab/aspm/) |
| [reorx/skm](https://github.com/reorx/skm) | 78 | 更好的 skill 管理器 | [SAFE](https://agentskillshub.top/skill/reorx/skm/) |
| [stakpak/paks](https://github.com/stakpak/paks) | 70 | AgentSkills 标准的包管理器。用 Claude Code、Codex、Gemini CLI、OpenCode 等发现、使用和创建 AgentSkil… | [CAUTION](https://agentskillshub.top/skill/stakpak/paks/) |
| [Autoloops/upskill](https://github.com/Autoloops/upskill) | 69 | Autoloops upskill 注册表的 CLI 和 skill，在终端搜索、检查、报告和发布 agent skill | [SAFE](https://agentskillshub.top/skill/Autoloops/upskill/) |
| [kcchien/skills-cli](https://github.com/kcchien/skills-cli) | 68 | 用于管理 Claude Code 和 Claude Desktop skill 的跨平台 CLI | [SAFE](https://agentskillshub.top/skill/kcchien/skills-cli/) |
| [javimosch/supercli](https://github.com/javimosch/supercli) | 64 | 面向 AI agent 和开发者的统一 CLI 插件管理器：发现、安装并编排数千种命令行工具 | [SAFE](https://agentskillshub.top/skill/javimosch/supercli/) |
| [with-logic/crew](https://github.com/with-logic/crew) | 49 | agent skill 包管理器 | [SAFE](https://agentskillshub.top/skill/with-logic/crew/) |
| [nattergabriel/reseed](https://github.com/nattergabriel/reseed) | 47 | 用于在项目间管理和分发 agent skills 的 CLI 工具 | [SAFE](https://agentskillshub.top/skill/nattergabriel/reseed/) |
| [skillmds/SkillMD](https://github.com/skillmds/SkillMD) | 47 | 搜索、安装和审计 Agent Skills (SKILL.md)：CLI + MCP server + Engine | [SAFE](https://agentskillshub.top/skill/skillmds/SkillMD/) |
| [Z-Bra0/Ski](https://github.com/Z-Bra0/Ski) | 29 | 通过 manifest、lockfile 和共享存储，从 Git 安装 AI agent skills 到 Claude、Codex、Cursor 和 Ope… | [SAFE](https://agentskillshub.top/skill/Z-Bra0/Ski/) |
| [yeasy/ask](https://github.com/yeasy/ask) | 28 | Agent skill 包管理器：支持搜索、查询、安装和卸载。 | [SAFE](https://agentskillshub.top/skill/yeasy/ask/) |
| [777genius/universal-agent-plugins](https://github.com/777genius/universal-agent-plugins) | 27 | 多平台 Agent Plugins 1.0/Agent Skills 管理 CLI；1500+ 插件及通用插件 SDK | [SAFE](https://agentskillshub.top/skill/777genius/universal-agent-plugins/) |
| [try-agora/qvr](https://github.com/try-agora/qvr) | 26 | quiver (qvr)：开源、Git 原生的 agent skill 包管理器，锁文件优先、兼容任意 registry，支持可复现的 agent 工作流。 | [CAUTION](https://agentskillshub.top/skill/try-agora/qvr/) |
| [tiandee/awesome-skills-hub](https://github.com/tiandee/awesome-skills-hub) | 18 | AI IDE 的 skill 和规则包管理器，集中管理提示词并同步至 Antigravity、Cursor、Windsurf 和 Claude。 | [SAFE](https://agentskillshub.top/skill/tiandee/awesome-skills-hub/) |
| [onur-aslan/sdd](https://github.com/onur-aslan/sdd) | 17 | 面向 Claude Code、Codex、Cursor 和 OpenCode 的规范驱动开发（SDD）流程与 AI 编码 agent 技能，规划、实现并验证功… | [SAFE](https://agentskillshub.top/skill/onur-aslan/sdd/) |
| [avibe-bot/askill](https://github.com/avibe-bot/askill) | 15 | AI agent skill 包管理器 | [SAFE](https://agentskillshub.top/skill/avibe-bot/askill/) |
| [sbroenne/skillpm](https://github.com/sbroenne/skillpm) | 15 | 基于 npm 的 Agent Skills 包管理器。 | [SAFE](https://agentskillshub.top/skill/sbroenne/skillpm/) |
| [avalonreset/cto-legends](https://github.com/avalonreset/cto-legends) | 14 | Agent skills router that lets you speak in plain english across a curated open-source stack for Claude Code, Codex, Gemini, Cursor, and coding agents. | [SAFE](https://agentskillshub.top/skill/avalonreset/cto-legends/) |
| [jtianling/skills-manager](https://github.com/jtianling/skills-manager) | 13 | AI 编程工具的统一 skill 管理器，可部署到多个 AI 工具。 | [SAFE](https://agentskillshub.top/skill/jtianling/skills-manager/) |
| [taito-project/taito](https://github.com/taito-project/taito) | 13 | taito 是本地 AI SKILL/AGENT 捆绑包的包管理器 | [SAFE](https://agentskillshub.top/skill/taito-project/taito/) |
| [alexastrum/skl](https://github.com/alexastrum/skl) | 11 | 用 Go 编写的单二进制 Agent Skills CLI 管理器 | [SAFE](https://agentskillshub.top/skill/alexastrum/skl/) |
| [chrisvoncsefalvay/skillman](https://github.com/chrisvoncsefalvay/skillman) | 11 | Claude 技能管理器 | [SAFE](https://agentskillshub.top/skill/chrisvoncsefalvay/skillman/) |
| [dafage10086/agent-skill-manager](https://github.com/dafage10086/agent-skill-manager) | 11 | 涵盖渗透、逆向、注入、破解和游戏辅助脚本技能。 | [SAFE](https://agentskillshub.top/skill/dafage10086/agent-skill-manager/) |
| [ariasbruno/skillbase](https://github.com/ariasbruno/skillbase) | 10 | 本地 AI skill 管理器。按工作区仅链接必要内容，避免上下文过载。 | [SAFE](https://agentskillshub.top/skill/ariasbruno/skillbase/) |
| [joabgonzalez/ai-agents-skills](https://github.com/joabgonzalez/ai-agents-skills) | 10 | 用于在多个编码助手间分发 50+ 个 AI agent skill 的模块化 CLI | [SAFE](https://agentskillshub.top/skill/joabgonzalez/ai-agents-skills/) |
| [phillarmonic/repertoire-ai](https://github.com/phillarmonic/repertoire-ai) | 10 | agent skill 的锁文件。支持命名目录、按目标摘要和可提交清单的包管理器。支持 30 多个 agent，无遥测。 | [SAFE](https://agentskillshub.top/skill/phillarmonic/repertoire-ai/) |
| [singhharsh1708/kitbash](https://github.com/singhharsh1708/kitbash) | 10 | AI agent skills 的包管理器和编译器——编写一次，可在 Claude Code、Cursor、Codex、Copilot、Gemini CLI… | [SAFE](https://agentskillshub.top/skill/singhharsh1708/kitbash/) |
| [DevanshSharmaT-T/AI-Skill-Manager](https://github.com/DevanshSharmaT-T/AI-Skill-Manager) | 9 | AI agent skill包管理器：为Claude Code、Cursor、GitHub Copilot、Gemini CLI、Codex、Zed安装分享发布 | [CAUTION](https://agentskillshub.top/skill/DevanshSharmaT-T/AI-Skill-Manager/) |
| [ashutoshsrivastava17/skill-library](https://github.com/ashutoshsrivastava17/skill-library) | 9 | 418个AI agent skills，覆盖31领域54角色；开源skill库支持多种LLM API。 | [SAFE](https://agentskillshub.top/skill/ashutoshsrivastava17/skill-library/) |
| [itaywol/adeptability](https://github.com/itaywol/adeptability) | 9 | skill CLI：同步 agent skill 至 Claude Code、Cursor、Copilot、Codex、OpenCode，含扫描和哈希检测。 | [SAFE](https://agentskillshub.top/skill/itaywol/adeptability/) |
| [EYH0602/skillshub](https://github.com/EYH0602/skillshub) | 8 | 面向 agent skill 的统一包管理器，支持版本控制。 | [SAFE](https://agentskillshub.top/skill/EYH0602/skillshub/) |
| [akshayaggarwal99/agentskills](https://github.com/akshayaggarwal99/agentskills) | 8 | 用于浏览和安装 anthropics/skills 中 skill 的 CLI | [SAFE](https://agentskillshub.top/skill/akshayaggarwal99/agentskills/) |
| [dcodesdev/clawd](https://github.com/dcodesdev/clawd) | 8 | 开源 Claude skill 集合。用于发现、搜索和安装扩展 Claude 能力的 Rust CLI 工具。 | [SAFE](https://agentskillshub.top/skill/dcodesdev/clawd/) |
| [osolmaz/skillflag](https://github.com/osolmaz/skillflag) | 8 | 用于列出和安装 agent skill 的 CLI 标志约定。随包发布工具的 skill，无需注册中心！ | [SAFE](https://agentskillshub.top/skill/osolmaz/skillflag/) |
| [xu-xiang/oneskill](https://github.com/xu-xiang/oneskill) | 8 | AI Agent 应用商店，发现并安装适用于 Claude Code、Cursor、Windsurf、Aider、Codex 和 Gemini 的 Skills | [SAFE](https://agentskillshub.top/skill/xu-xiang/oneskill/) |
| [devrimcavusoglu/skern](https://github.com/devrimcavusoglu/skern) | 7 | 面向 AI 驱动开发 Agent 的批量 skill 管理器 | [SAFE](https://agentskillshub.top/skill/devrimcavusoglu/skern/) |
| [soulsteads/soulsteads-agent-skillstore](https://github.com/soulsteads/soulsteads-agent-skillstore) | 7 | 审查、版本管理、分发和回滚 AI agent skills。可使用自托管 registry，或在无 registry 时保存私有本地快照。 | [SAFE](https://agentskillshub.top/skill/soulsteads/soulsteads-agent-skillstore/) |
| [VictorTomaili/skill-cli](https://github.com/VictorTomaili/skill-cli) | 6 | 跨 agent skill 管理器——统一全局存储，保持 agent 文件夹整洁，通过 skill.config 激活。支持 Claude Code、Code… | [SAFE](https://agentskillshub.top/skill/VictorTomaili/skill-cli/) |
| [anyt-io/pspm-cli](https://github.com/anyt-io/pspm-cli) | 6 | 用于 agent skills 的 NPM：支持 skill 版本控制、私有 skills、lock files 等 | [SAFE](https://agentskillshub.top/skill/anyt-io/pspm-cli/) |
| [arynull/skillden](https://github.com/arynull/skillden) | 6 | agent skill 包管理器，一键发现、审查并安装 skill 到任意编程 agent | [SAFE](https://agentskillshub.top/skill/arynull/skillden/) |
| [fagom/agentkit](https://github.com/fagom/agentkit) | 6 | 用于 Claude AI agent skills 的 CLI 包管理器 | [SAFE](https://agentskillshub.top/skill/fagom/agentkit/) |
| [glapsfun/gskill](https://github.com/glapsfun/gskill) | 6 | Gskill 是用于智能体 AI skill 的可复现包管理器 | [SAFE](https://agentskillshub.top/skill/glapsfun/gskill/) |
| [hairyf/skills-manifest](https://github.com/hairyf/skills-manifest) | 6 | 轻量级 skill 清单管理器，支持项目级 skill 同步和协作配置。 | [SAFE](https://agentskillshub.top/skill/hairyf/skills-manifest/) |
| [osulivan/skill4agent-cli](https://github.com/osulivan/skill4agent-cli) | 6 | skill4agent.com 提供的安装 Agent Skills 的命令行工具 | [SAFE](https://agentskillshub.top/skill/osulivan/skill4agent-cli/) |
| [AruneshSingh/konstruct](https://github.com/AruneshSingh/konstruct) | 5 | AI agent skill 包管理器。 | [SAFE](https://agentskillshub.top/skill/AruneshSingh/konstruct/) |
| [Bind/skillz.sh](https://github.com/Bind/skillz.sh) | 5 | agent 技能管理器 | [SAFE](https://agentskillshub.top/skill/Bind/skillz.sh/) |
| [Pandemonium-Research/Skilldex](https://github.com/Pandemonium-Research/Skilldex) | 5 | skill 包管理器与注册表：通过 MCP 集成 Code Harness，安装、验证、评分和发布 .skill 包 | [CAUTION](https://agentskillshub.top/skill/Pandemonium-Research/Skilldex/) |
| [SoonIter/skills-package-manager](https://github.com/SoonIter/skills-package-manager) | 5 | 用于 agent skill 的包管理器，可管理、安装和链接 skill (`npx skills-package-manager`) | [SAFE](https://agentskillshub.top/skill/SoonIter/skills-package-manager/) |
| [Xaviw/skills-manager](https://github.com/Xaviw/skills-manager) | 5 | agent skill 管理器：集中维护、按需安装并自动同步。 | [SAFE](https://agentskillshub.top/skill/Xaviw/skills-manager/) |
| [sunix/diderot](https://github.com/sunix/diderot) | 5 | AI agent skill 包管理器，采用基于 git 和 OCI registry 源的 Helm 风格清单与锁文件 | [SAFE](https://agentskillshub.top/skill/sunix/diderot/) |
| [tsvelovskiysv/claude-skill-router](https://github.com/tsvelovskiysv/claude-skill-router) | 5 | Claude Code Agent Skills 的语义路由器，从 65k 目录中查找并安装项目所需技能。 | [SAFE](https://agentskillshub.top/skill/tsvelovskiysv/claude-skill-router/) |
| [yxdwind/skillshuttle](https://github.com/yxdwind/skillshuttle) | 5 | Skillshuttle (askill)：面向 14 款国内 AI agent 产品的跨平台 skill 管理器，单一中心仓库，随处链接。 | [SAFE](https://agentskillshub.top/skill/yxdwind/skillshuttle/) |
| [EfanWang/skills-manager](https://github.com/EfanWang/skills-manager) | 0 | 管理、安装、更新和追踪 agent skills（Claude Code、Cursor、Codex CLI） | [SAFE](https://agentskillshub.top/skill/EfanWang/skills-manager/) |

<a id="type-sync"></a>
## 🔄 多 Agent 同步

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/skill-management-tools/#type-sync)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [activeloopai/hivemind](https://github.com/activeloopai/hivemind) | 1.7k | Hivemind 将 traces 转化为可供多个 agent 复用的 skill | [SAFE](https://agentskillshub.top/skill/activeloopai/hivemind/) |
| [shanliuling/skills-link](https://github.com/shanliuling/skills-link) | 185 | 用一条命令在 41+ 个 AI coding agent 间同步本地 skill。 | [SAFE](https://agentskillshub.top/skill/shanliuling/skills-link/) |
| [nnnggel/skills-management](https://github.com/nnnggel/skills-management) | 127 | 管理和同步 AI coding agent skills 的 CLI 工具 | [SAFE](https://agentskillshub.top/skill/nnnggel/skills-management/) |
| [luna-prompts/skillnote](https://github.com/luna-prompts/skillnote) | 114 | 面向 AI 编程 agent 的开源 skill 注册中心，跨 Openclaw、Claude Code、Cursor、Codex、OpenHands、Ant… | [SAFE](https://agentskillshub.top/skill/luna-prompts/skillnote/) |
| [kina-cmd/agent-skill-sync](https://github.com/kina-cmd/agent-skill-sync) | 97 | 扫描、分类（A/B/C/D）并同步 Codex、Claude Code、WorkBuddy 的 AI-agent SKILL.md 文件。零依赖 Python… | [SAFE](https://agentskillshub.top/skill/kina-cmd/agent-skill-sync/) |
| [huangrichao2020/pretty-skills](https://github.com/huangrichao2020/pretty-skills) | 53 | 跨 agent 的 skill 管理与推广工具，支持管理 skill、创建附带 PDF 或 PPT 讲解的 skill，支持各种 Agent。 | [SAFE](https://agentskillshub.top/skill/huangrichao2020/pretty-skills/) |
| [dhruvwill/skills-cli](https://github.com/dhruvwill/skills-cli) | 14 | 用一条命令在所有 agent 工具间同步 AI agent skill | [SAFE](https://agentskillshub.top/skill/dhruvwill/skills-cli/) |
| [tc9011/skills-manager](https://github.com/tc9011/skills-manager) | 12 | vercel-labs/skills 的 CLI 工具：同步 ~/.agents/ 到远程仓库，并自动链接 skills 到所有 agent。 | [SAFE](https://agentskillshub.top/skill/tc9011/skills-manager/) |
| [AdamBartkiewicz/praxl-oss](https://github.com/AdamBartkiewicz/praxl-oss) | 9 | 开源 AI skill 管理器，在 Claude Code、Cursor、Codex、Copilot、Windsurf、Gemini 等工具间同步 SKILL… | [SAFE](https://agentskillshub.top/skill/AdamBartkiewicz/praxl-oss/) |
| [kheif/quiver](https://github.com/kheif/quiver) | 7 | AI编程助手skill管理器：通过MCP将单一agent skill库分层提供给Claude Code、Codex、Cursor等，支持每次会话常驻skill。 | [SAFE](https://agentskillshub.top/skill/kheif/quiver/) |
| [Naoray/scribe](https://github.com/Naoray/scribe) | 6 | 面向 AI 编程 agent 的本地 skill 管理器。一个 SKILL.md，适配 Claude Code、Cursor、Codex、Gemini。锁文件… | [CAUTION](https://agentskillshub.top/skill/Naoray/scribe/) |

<a id="type-app"></a>
## 🖥 桌面与界面

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/skill-management-tools/#type-app)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Dimillian/CodexSkillManager"><img src="assets/previews/Dimillian__CodexSkillManager.jpg" width="260" alt="Dimillian/CodexSkillManager"></a><br><sub><a href="https://github.com/Dimillian/CodexSkillManager">Dimillian/CodexSkillManager</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/klubinskak/skilldex"><img src="assets/previews/klubinskak__skilldex.jpg" width="260" alt="klubinskak/skilldex"></a><br><sub><a href="https://github.com/klubinskak/skilldex">klubinskak/skilldex</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/LLJ99999/jack-codex"><img src="assets/previews/LLJ99999__jack-codex.jpg" width="260" alt="LLJ99999/jack-codex"></a><br><sub><a href="https://github.com/LLJ99999/jack-codex">LLJ99999/jack-codex</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) | 8.4k | 轻量桌面应用，用于管理、同步和整理 Claude Code、Codex、Cursor、Copilot、Gemini CLI 等 50 多种编程工具中的 AI… | [SAFE](https://agentskillshub.top/skill/xingkongliang/skills-manager/) |
| [HKUDS/AgentPilot](https://github.com/HKUDS/AgentPilot) | 8.2k | OpenSpace：AI agent 的 skill 管理层 | [SAFE](https://agentskillshub.top/skill/HKUDS/AgentPilot/) |
| [Shpigford/chops](https://github.com/Shpigford/chops) | 2.1k | macOS 应用，用于浏览、编辑和管理 Claude Code、Cursor、Codex、Windsurf 和 Amp 的 skill。 | [SAFE](https://agentskillshub.top/skill/Shpigford/chops/) |
| [qufei1993/skills-hub](https://github.com/qufei1993/skills-hub) | 1.9k | 跨平台桌面应用，集中管理 Agent Skills，并同步到多个 AI 编程工具的全局 skills 目录 | [SAFE](https://agentskillshub.top/skill/qufei1993/skills-hub/) |
| [skillsgate/skillsgate](https://github.com/skillsgate/skillsgate) | 1.5k | macOS≤0.7.0请手动更新：升级器可能无法重启且架构错误。0.7.2下载对应DMG：Apple Silicon选arm64，Intel选.dmg，将Sk… | [SAFE](https://agentskillshub.top/skill/skillsgate/skillsgate/) |
| [Dimillian/CodexSkillManager](https://github.com/Dimillian/CodexSkillManager) | 1.4k | 用于管理 Codex skills 的 macOS 应用 | [SAFE](https://agentskillshub.top/skill/Dimillian/CodexSkillManager/) |
| [MichengAI/dsh-skills-manager](https://github.com/MichengAI/dsh-skills-manager) | 719 | DSH Skills Manager：在 DeepSeek Harness 中加载并安全管理本机 Agent Skills | [SAFE](https://agentskillshub.top/skill/MichengAI/dsh-skills-manager/) |
| [skillhub-club/skillhub-desktop](https://github.com/skillhub-club/skillhub-desktop) | 601 | One desktop to manage your agent skills | [SAFE](https://agentskillshub.top/skill/skillhub-club/skillhub-desktop/) |
| [buzhangsan/skills-manager-client](https://github.com/buzhangsan/skills-manager-client) | 500 | Skill Manager：管理 Claude Code Skills 的桌面应用，支持浏览、安装、导入和安全扫描。 | [SAFE](https://agentskillshub.top/skill/buzhangsan/skills-manager-client/) |
| [yibie/skills-manager](https://github.com/yibie/skills-manager) | 480 | 用于在 Claude Code、Cursor、Copilot CLI、Codex、Gemini CLI 等编程 agent 间管理 skill 的原生 mac… | [SAFE](https://agentskillshub.top/skill/yibie/skills-manager/) |
| [bruc3van/agent-skills-guard](https://github.com/bruc3van/agent-skills-guard) | 391 | 用于 Agent Skills 安全扫描和可视化管理的桌面应用 | [SAFE](https://agentskillshub.top/skill/bruc3van/agent-skills-guard/) |
| [alvinunreal/lazyskills](https://github.com/alvinunreal/lazyskills) | 346 | agent 技能任务控制中心 | [SAFE](https://agentskillshub.top/skill/alvinunreal/lazyskills/) |
| [what1f/kitter](https://github.com/what1f/kitter) | 318 | 用 Rust 构建的轻量 Skill 管理器。一个库，仅包含各项目所需的 Skills。 | [SAFE](https://agentskillshub.top/skill/what1f/kitter/) |
| [chrlsio/agent-skills](https://github.com/chrlsio/agent-skills) | 294 | 跨平台桌面应用，用于浏览、同步和管理 Claude Code、Cursor、Gemini CLI、Copilot 等平台的 AI agent skill。 | [SAFE](https://agentskillshub.top/skill/chrlsio/agent-skills/) |
| [tddworks/SkillsManager](https://github.com/tddworks/SkillsManager) | 209 | 用于发现、浏览和安装 AI 编程助手 skill 的 macOS 应用，管理 Claude Code 和 Codex 的 skill。 | [SAFE](https://agentskillshub.top/skill/tddworks/SkillsManager/) |
| [scottcwy/skill-kits](https://github.com/scottcwy/skill-kits) | 203 | Skill-kits 是适用于任意 LLM 和多智能体工作流的单二进制 AI Agent Skills 管理工具。 | [SAFE](https://agentskillshub.top/skill/scottcwy/skill-kits/) |
| [Rito-w/skills-manager](https://github.com/Rito-w/skills-manager) | 197 | 面向 AI IDE 的跨平台 skill 管理器。搜索 marketplace、本地下载并一键安装到 Claude、Cursor、Windsurf 等。 | [SAFE](https://agentskillshub.top/skill/Rito-w/skills-manager/) |
| [khendzel/skills-janitor](https://github.com/khendzel/skills-janitor) | 169 | 清理 Claude Code 的 skill、subagent、MCP：移除浪费上下文内容、检测提示注入、显示 token 成本并修复删除。支持 Codex。 | [SAFE](https://agentskillshub.top/skill/khendzel/skills-janitor/) |
| [luochang212/skill-zoo](https://github.com/luochang212/skill-zoo) | 139 | 桌面 Agent Skills 工具，集中存放所有 skill。 | [SAFE](https://agentskillshub.top/skill/luochang212/skill-zoo/) |
| [liuxingqitd/skills-hub](https://github.com/liuxingqitd/skills-hub) | 82 | 本地仪表盘，用于在 OpenClaw、Cursor、Claude Code 等工具间同步、安装和整理 AI 编程 agent skill | [SAFE](https://agentskillshub.top/skill/liuxingqitd/skills-hub/) |
| [klubinskak/skilldex](https://github.com/klubinskak/skilldex) | 81 | Skilldex is a local-first desktop dashboard for developers to discover, organize, and favourite their agent skills across global, project, and repo s… | [SAFE](https://agentskillshub.top/skill/klubinskak/skilldex/) |
| [zunalabs/skills-manager](https://github.com/zunalabs/skills-manager) | 76 | 用于管理各主流 coding agent 的 AI agent skill 的桌面应用。 | [SAFE](https://agentskillshub.top/skill/zunalabs/skills-manager/) |
| [youzaiAGI/agent-skills-hub](https://github.com/youzaiAGI/agent-skills-hub) | 71 | 技能包管理 | [SAFE](https://agentskillshub.top/skill/youzaiAGI/agent-skills-hub/) |
| [cchao123/skills-manager](https://github.com/cchao123/skills-manager) | 68 | AI agent skill 的包管理器，支持跨 agent 共享、同步和部署。 | [SAFE](https://agentskillshub.top/skill/cchao123/skills-manager/) |
| [robotbird/skillkit](https://github.com/robotbird/skillkit) | 66 | AI agent 技能管理器 | [CAUTION](https://agentskillshub.top/skill/robotbird/skillkit/) |
| [Milktang0128/myskills](https://github.com/Milktang0128/myskills) | 62 | AI Skill Hub——桌面应用，用于发现、去重、整理和同步 Claude Code、Codex 的 skill 与共享库；提供 MCP server，支… | [SAFE](https://agentskillshub.top/skill/Milktang0128/myskills/) |
| [ryderme/skill-manager](https://github.com/ryderme/skill-manager) | 55 | Skill Manager：通过符号链接管理 Claude Code、Codex、Cursor、OpenClaw 等工具的 skill。 | [SAFE](https://agentskillshub.top/skill/ryderme/skill-manager/) |
| [mcp360/mTarsier](https://github.com/mcp360/mTarsier) | 53 | mTarsier：用于 Claude、Cursor、VS Code 及其他 AI 客户端的 MCP 和 skill 管理器。 | [SAFE](https://agentskillshub.top/skill/mcp360/mTarsier/) |
| [asteroid-belt/skulto](https://github.com/asteroid-belt/skulto) | 51 | 离线且以安全为先的 agent skill 同步与管理工具 | [SAFE](https://agentskillshub.top/skill/asteroid-belt/skulto/) |
| [ssssssanjiu/skill_manager](https://github.com/ssssssanjiu/skill_manager) | 50 | 本地 Web 面板管理 Claude Code skill：粘贴 GitHub URL 安装，符号链接托管、零复制；每日获取新发布 skill。零依赖。 | [SAFE](https://agentskillshub.top/skill/ssssssanjiu/skill_manager/) |
| [umutbozdag/agent-skills-manager](https://github.com/umutbozdag/agent-skills-manager) | 45 | 在一个仪表盘中管理 Cursor、Claude 和 Agents 的所有 AI agent skill | [SAFE](https://agentskillshub.top/skill/umutbozdag/agent-skills-manager/) |
| [razbakov/skill-mix](https://github.com/razbakov/skill-mix) | 36 | AI agent skill 管理层：在 Cursor、Codex 和 Claude Code 中发现、安装、限定范围、评分和更新 skill。 | [SAFE](https://agentskillshub.top/skill/razbakov/skill-mix/) |
| [TheHubOfGit/AllSkills](https://github.com/TheHubOfGit/AllSkills) | 26 | 用于在 Claude、Codex、Cursor 等平台间同步 AI 编程技能的桌面应用 | [SAFE](https://agentskillshub.top/skill/TheHubOfGit/AllSkills/) |
| [24KaratAu/openhub](https://github.com/24KaratAu/openhub) | 23 | AI 编程工具、MCP 服务器和 agent skill 的终端发现中心与包管理器，使用 Python 和 Textual 构建 | [SAFE](https://agentskillshub.top/skill/24KaratAu/openhub/) |
| [DBAAZzz/skill-stow](https://github.com/DBAAZzz/skill-stow) | 17 | 管理各 AI agent 的 skill 的 Mac 应用：安装前安全检查、按 agent 启停、更新差异、使用统计。免费、离线、无遥测。 | [SAFE](https://agentskillshub.top/skill/DBAAZzz/skill-stow/) |
| [ivanpham86/Claude-code-skill-manager](https://github.com/ivanpham86/Claude-code-skill-manager) | 16 | 桌面应用，可添加 GitHub 仓库为 skill 源，浏览并安装到 ~/.claude/skills/供 Claude Code 使用 | [SAFE](https://agentskillshub.top/skill/ivanpham86/Claude-code-skill-manager/) |
| [sulfide2085/dsh-skill-manager](https://github.com/sulfide2085/dsh-skill-manager) | 13 | 在 DeepSeek Harness 设置页管理 DSH、Codex、Claude 技能：启停、GitHub 安装、本地 ZIP 导入（dsh-plugin… | [SAFE](https://agentskillshub.top/skill/sulfide2085/dsh-skill-manager/) |
| [mars2003/cherry-studio-skill-manager](https://github.com/mars2003/cherry-studio-skill-manager) | 12 | 跨平台的 Cherry Studio Skill 安装与管理工具 | [SAFE](https://agentskillshub.top/skill/mars2003/cherry-studio-skill-manager/) |
| [yiwen65/SkillDock](https://github.com/yiwen65/SkillDock) | 12 | 面向 Claude Code、Codex 和自定义 agent 的本地优先 Git 工作区与 skill 符号链接安装器。 | [SAFE](https://agentskillshub.top/skill/yiwen65/SkillDock/) |
| [alswl/skm](https://github.com/alswl/skm) | 11 | 一个轻量、本地优先的 AI skill 管理器 | [SAFE](https://agentskillshub.top/skill/alswl/skm/) |
| [oliwier-xiao/agent-skills-manager](https://github.com/oliwier-xiao/agent-skills-manager) | 11 | Omarchy 栏上的可搜索列表，汇总 Claude Code、OpenCode 和 Codex 加载的 skill、插件与 MCP server，显示每轮… | [SAFE](https://agentskillshub.top/skill/oliwier-xiao/agent-skills-manager/) |
| [wzf1997/skills-manager](https://github.com/wzf1997/skills-manager) | 10 | 跨平台 AI Skills 管理工具 | [SAFE](https://agentskillshub.top/skill/wzf1997/skills-manager/) |
| [LLJ99999/jack-codex](https://github.com/LLJ99999/jack-codex) | 8 | Jack：仅支持 Codex 的 Windows 桌面安装器和 Skills 管理器 | [SAFE](https://agentskillshub.top/skill/LLJ99999/jack-codex/) |
| [eatmoreduck/SkillManager](https://github.com/eatmoreduck/SkillManager) | 6 | SkillManager 是跨平台桌面应用，用于发现、整理、编辑和发布 Claude、Codex 及其他本地 agent 生态中的 AI agent skil… | [SAFE](https://agentskillshub.top/skill/eatmoreduck/SkillManager/) |
| [GuiKang0424/skills-manager-ui](https://github.com/GuiKang0424/skills-manager-ui) | 5 | Skills Manager集中管理skill，可一键安装到Cursor、Claude Code、Codex，支持扫描、搜索、安装和卸载。 | [SAFE](https://agentskillshub.top/skill/GuiKang0424/skills-manager-ui/) |
| [nameczz/skill-sync](https://github.com/nameczz/skill-sync) | 5 | 用于通过 Git 同步 Codex skills 的本地 Web 和 CLI 管理器 | [SAFE](https://agentskillshub.top/skill/nameczz/skill-sync/) |
| [victor-software-house/pi-skills-manager](https://github.com/victor-software-house/pi-skills-manager) | 5 | Pi 的交互式 skill 管理器，通过 pi-config 风格界面启用或禁用 skill | [SAFE](https://agentskillshub.top/skill/victor-software-house/pi-skills-manager/) |
| [zhuyansen/skills-manager](https://github.com/zhuyansen/skills-manager) | 0 | 跨平台 AI Agent Skill 管理桌面应用。原项目 iamzhihuix/skills-manage 已从 GitHub 删除,这是保留下来的副本。 | [*待评级*](https://agentskillshub.top/skill/zhuyansen/skills-manager/) |

<a id="type-registry"></a>
## 🔎 市场与目录

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/skill-management-tools/#type-registry)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | 29.2k | PM Skills Marketplace：涵盖探索、战略、执行、发布和增长的 agent skill、命令与插件。 | [SAFE](https://agentskillshub.top/skill/phuryn/pm-skills/) |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | 7.3k | 面向 AI 编程 agent 的 skill 注册表，支持 Antigravity、Claude Code、Cursor、Copilot 等扩展。 | [SAFE](https://agentskillshub.top/skill/tech-leads-club/agent-skills/) |
| [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) | 3.9k | 查找Claude Code、Claude Desktop、Agent SDK、OpenClaw的Skills等扩展资源 | [SAFE](https://agentskillshub.top/skill/davepoon/buildwithclaude/) |
| [jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace) | 3.0k | 模型无关的 agent-skills 平台，提供无 harness 的规范层、经验证的适配器和 ccpi 包管理器。 | [SAFE](https://agentskillshub.top/skill/jeremylongshore/tons-of-skills-marketplace/) |
| [daymade/claude-code-skills](https://github.com/daymade/claude-code-skills) | 1.6k | Claude Code skills 市场，提供开发流程所需的 skills。 | [SAFE](https://agentskillshub.top/skill/daymade/claude-code-skills/) |
| [binance/binance-skills-hub](https://github.com/binance/binance-skills-hub) | 1.3k | Binance Skills Hub 是技能市场，为 AI agent 提供原生加密货币访问能力 | [SAFE](https://agentskillshub.top/skill/binance/binance-skills-hub/) |
| [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) | 708 | Claude Code 的软件工程工作流 skill：Git 自动化、测试和代码审查 | [SAFE](https://agentskillshub.top/skill/mhattingpete/claude-skills-marketplace/) |
| [zhuyansen/agent-skills-hub](https://github.com/zhuyansen/agent-skills-hub) | 544 | 发现并比较开源 Agent Skills、工具和 MCP 服务器，提供质量评分、趋势分析和自动 GitHub 同步 | [SAFE](https://agentskillshub.top/skill/zhuyansen/agent-skills-hub/) |
| [Leon-Drq/openagentskill](https://github.com/Leon-Drq/openagentskill) | 379 | AI agent 的 skill 层：AI Agent Skills 的 npm。 | [SAFE](https://agentskillshub.top/skill/Leon-Drq/openagentskill/) |
| [modu-ai/cowork-plugins](https://github.com/modu-ai/cowork-plugins) | 323 | MoAI：Claude Cowork、Claude Code 的韩国实务 AI harness/插件市场，含 skill、agent、工作流及 AI-slop… | [SAFE](https://agentskillshub.top/skill/modu-ai/cowork-plugins/) |
| [buzhangsan/skill-manager](https://github.com/buzhangsan/skill-manager) | 321 | Skill Manager：从 GitHub 搜索、浏览并安装社区 skill，供 AI agent 使用 | [SAFE](https://agentskillshub.top/skill/buzhangsan/skill-manager/) |
| [PramodDutta/qaskills](https://github.com/PramodDutta/qaskills) | 263 | QA Skills 目录：面向 AI 编程 agent 的测试专用 skill（Claude Code、Cursor、Copilot 等）。 | [SAFE](https://agentskillshub.top/skill/PramodDutta/qaskills/) |
| [nextlevelbuilder/skillx](https://github.com/nextlevelbuilder/skillx) | 215 | SkillX.sh — AI agent skill 市场，支持语义搜索、排行榜、评分和 CLI。 | [SAFE](https://agentskillshub.top/skill/nextlevelbuilder/skillx/) |
| [ahmedasmar/devops-claude-skills](https://github.com/ahmedasmar/devops-claude-skills) | 211 | 面向 DevOps 工作流的 Claude Code skill 市场 | [SAFE](https://agentskillshub.top/skill/ahmedasmar/devops-claude-skills/) |
| [ARPAHLS/skillware](https://github.com/ARPAHLS/skillware) | 205 | 用于机器的模块化、自包含 skill 管理 Python 框架。 | [SAFE](https://agentskillshub.top/skill/ARPAHLS/skillware/) |
| [AElfProject/aelf-skills](https://github.com/AElfProject/aelf-skills) | 182 | 统一的 aelf skills 中心，用于 OpenClaw、Codex、Cursor 和 Claude Code 的发现、路由、引导和健康检查。 | [SAFE](https://agentskillshub.top/skill/AElfProject/aelf-skills/) |
| [agent-skills-hub/agent-skills-hub](https://github.com/agent-skills-hub/agent-skills-hub) | 157 | AI agent 技能库，适用于 OpenClaw、Claude Code、Gemini、Cursor、Antigravity 等平台。 | [SAFE](https://agentskillshub.top/skill/agent-skills-hub/agent-skills-hub/) |
| [obie/skills](https://github.com/obie/skills) | 101 | Claude Code skill 市场：用于开发工作流的 skill | [SAFE](https://agentskillshub.top/skill/obie/skills/) |
| [existential-birds/beagle](https://github.com/existential-birds/beagle) | 94 | Agent Skills：多语言/框架代码审查、文档、测试计划、AI写作检测、架构分析、Git工作流，支持 Claude Code、Codex 等 agent | [SAFE](https://agentskillshub.top/skill/existential-birds/beagle/) |
| [zeroclaw-labs/zeroclaw-skills](https://github.com/zeroclaw-labs/zeroclaw-skills) | 72 | ZeroClaw 官方 skill 注册库：社区贡献的 AI agent skill、工具和工作流 | [SAFE](https://agentskillshub.top/skill/zeroclaw-labs/zeroclaw-skills/) |
| [ComeOnOliver/skillshub](https://github.com/ComeOnOliver/skillshub) | 68 | 一次 API 调用解析 skill。AI agent skill 注册表，节省 token，收录来自 500+ 个仓库的 5,000+ 个 skill。 | [SAFE](https://agentskillshub.top/skill/ComeOnOliver/skillshub/) |
| [modelstudioai/skills](https://github.com/modelstudioai/skills) | 66 | ModelStudio 驱动的精选、经验证的 Agent Skills。 | [SAFE](https://agentskillshub.top/skill/modelstudioai/skills/) |
| [c-kick/hnl-agent-skills](https://github.com/c-kick/hnl-agent-skills) | 58 | 适用于 Claude Code 和 Codex 的可复用 agent skill 注册库 | [SAFE](https://agentskillshub.top/skill/c-kick/hnl-agent-skills/) |
| [Qsnh/skillsgist](https://github.com/Qsnh/skillsgist) | 56 | 可在 Cloudflare 上自行托管的私有 Agent Skills 注册中心。 | [SAFE](https://agentskillshub.top/skill/Qsnh/skillsgist/) |
| [AmadeusITGroup/ai-primitives-hub](https://github.com/AmadeusITGroup/ai-primitives-hub) | 54 | 管理、分享、安装 GitHub Copilot 等 AI 助手的 Agents、Skills、Prompts、Instructions、MCP 集合的 VS… | [SAFE](https://agentskillshub.top/skill/AmadeusITGroup/ai-primitives-hub/) |
| [skilluse/skilluse](https://github.com/skilluse/skilluse) | 54 | Agent skill 注册表与 CLI | [SAFE](https://agentskillshub.top/skill/skilluse/skilluse/) |
| [codebygarv/Ai-skills](https://github.com/codebygarv/Ai-skills) | 28 | 社区AI agent skill目录：Claude Code、Antigravity、Cursor Ai、kimi、deepseek、Mimo；npx安装。 | [SAFE](https://agentskillshub.top/skill/codebygarv/Ai-skills/) |
| [nikships/skills-registry](https://github.com/nikships/skills-registry) | 25 | 你的 AI Agent Skills GitHub 注册表。一个仓库，适用于每个 agent 和设备，按需加载。 | [SAFE](https://agentskillshub.top/skill/nikships/skills-registry/) |
| [kevinnft/ai-agent-skills](https://github.com/kevinnft/ai-agent-skills) | 15 | 191 个面向 Hermes Agent、Claude Code、Cursor 的署名优先 skill：一个安装器、28 个分类、可搜索目录。上游署名见 NO… | [SAFE](https://agentskillshub.top/skill/kevinnft/ai-agent-skills/) |
| [broomva/skills](https://github.com/broomva/skills) | 10 | 遵循agentskills.io规范的skills仓库，支持Claude Code/Codex/Cursor/Gemini CLI/Goose/Copilot | [SAFE](https://agentskillshub.top/skill/broomva/skills/) |
| [cobibean/shared-skills-registry-mcp](https://github.com/cobibean/shared-skills-registry-mcp) | 10 | 用于可复用 AI-agent skill 的自托管注册表、仪表板和 MCP 接口。 | [SAFE](https://agentskillshub.top/skill/cobibean/shared-skills-registry-mcp/) |
| [gavinyao/skill-registry-manager](https://github.com/gavinyao/skill-registry-manager) | 10 | Claude Code skill 注册表管理工具，支持 YAML、远程/本地订阅、递归加载及 npx、git、本地复制安装。 | [SAFE](https://agentskillshub.top/skill/gavinyao/skill-registry-manager/) |
| [nodemode-dev/formskills](https://github.com/nodemode-dev/formskills) | 10 | 汇集FormAI应用的agent skill，可查看、下载、编辑并安装到Claude Code、Codex或Cursor，本地运行免账号，GPL-3.0开源。 | [SAFE](https://agentskillshub.top/skill/nodemode-dev/formskills/) |
| [hgflima/harness-lab](https://github.com/hgflima/harness-lab) | 9 | Claude Code 的 AI agent harness 公共精选注册表，支持浏览、安装和管理 skill、command、agent、hook。 | [SAFE](https://agentskillshub.top/skill/hgflima/harness-lab/) |
| [nirholas/x402-skill-registry](https://github.com/nirholas/x402-skill-registry) | 8 | 可搜索的 x402 付费 agent skill 注册表：用签名条目注册，agent 按查询搜索。每个条目支持 Base 和 Solana 上的 USDC。 | [SAFE](https://agentskillshub.top/skill/nirholas/x402-skill-registry/) |
| [Bilal140202/the-lord-of-the-skills](https://github.com/Bilal140202/the-lord-of-the-skills) | 6 | AI agent skills 安装器：pip install lotr-skills，支持 Claude Code、Cursor、Codex | [SAFE](https://agentskillshub.top/skill/Bilal140202/the-lord-of-the-skills/) |
| [latestaiagents/agent-skills](https://github.com/latestaiagents/agent-skills) | 6 | AI agent skill 和插件市场，涵盖开发、生产力、运营、营销等领域 | [SAFE](https://agentskillshub.top/skill/latestaiagents/agent-skills/) |
| [terrylica/cc-skills](https://github.com/terrylica/cc-skills) | 0 | Claude Code Skills Marketplace：ADR 驱动开发、DevOps 自动化、ClickHouse 管理、语义化版本和效率工作流插件与… | [SAFE](https://agentskillshub.top/skill/terrylica/cc-skills/) |

<a id="type-team"></a>
## 👥 团队管理

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/skill-management-tools/#type-team)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [iflytek/skillhub](https://github.com/iflytek/skillhub) | 5.6k | 面向企业的自托管开源 agent skill 注册中心，发布并管理 skill 包版本，通过 RBAC 和审计日志治理，支持 Docker 或 Kuberne… | [SAFE](https://agentskillshub.top/skill/iflytek/skillhub/) |
| [FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform) | 2.4k | 构建经测试的 agent skill，通过用户自定义市场管理其生命周期：证据、发现、更新、回滚、隔离及向17个平台分发 | [SAFE](https://agentskillshub.top/skill/FrancyJGLisboa/agent-skills-platform/) |
| [ginuim/skill-base](https://github.com/ginuim/skill-base) | 122 | AI coding agent 私有 skill 分发平台：通过轻量服务端和 skb CLI，在 Cursor、Claude Code、Codex、OpenC… | [SAFE](https://agentskillshub.top/skill/ginuim/skill-base/) |
| [stacklok/toolhive-registry-server](https://github.com/stacklok/toolhive-registry-server) | 32 | 发现、管理和控制组织内 MCP 服务器及 agent skill 的访问权限 | [SAFE](https://agentskillshub.top/skill/stacklok/toolhive-registry-server/) |
| [a14a-org/claudeskill-manager](https://github.com/a14a-org/claudeskill-manager) | 11 | 跨设备同步 Claude Code skills，采用零知识加密 | [SAFE](https://agentskillshub.top/skill/a14a-org/claudeskill-manager/) |

**安全评级**是 AgentSkillsHub 对仓库 README 和安装步骤的评级。*待评级*表示目录还没评到它。

预览图是各项目 README 里图片的缩小副本,只收录采用宽松许可证的项目,版权归原作者所有。来源和许可证见 [assets/previews/NOTICE.md](assets/previews/NOTICE.md)。如需移除请提 issue。

## 相关合集

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) —— 同样做法的合集。

## 推荐仓库

提一个 issue 附上 GitHub 链接。它会走和每个条目一样的评审;决定上不上榜的是上面的规则,不是星数。

---

机器可读版本:[`data/skills.json`](data/skills.json)。生成于 2027-01-02。
