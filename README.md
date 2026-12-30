# Awesome Agent Skills Managers

[中文](README.zh-CN.md)

Open-source tools to **find, install, sync and organize agent skills** across Claude Code, Codex, Cursor and other coding agents: CLI installers, desktop apps, registries, team tools. 205 repos, each one read and security-graded by [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top).

Live page with filters: **[https://agentskillshub.top/best/skill-management-tools/](https://agentskillshub.top/best/skill-management-tools/)** · refreshed every 8 hours

## Which one to install

We ran 16 of these end to end (14 gave a result). This is what we would pick; the [full test](#tested) is below.

- 🥇 **Install this one: [asm](https://github.com/luongnv89/asm)** `npm install -g agent-skill-manager`  
  The only tool of 14 that flagged the skill with a curl | sh script as high risk and would not install it by default. One command installs a folder of skills, it removes them cleanly, and it puts them in Codex too.
- 🥈 **If you keep several agents in sync: [skillshare](https://github.com/runkids/skillshare)**  
  It audits every install and reported the script as HIGH, but installs anyway unless you stop it. Removed skills go to a trash it keeps for 7 days, and one sync covers all your agents.
- 🥉 **If a team wants a manifest and a lockfile: [apm](https://github.com/microsoft/apm)** `pip install apm-cli`  
  A package manager: skills are declared in a file, installed and removed exactly. It rejected skills with invalid frontmatter. It gives no warning about scripts, so read a skill before adding it.

**Not if you need to remove skills:** skillfile (its remove edits the manifest but leaves the installed folders); agent-skill-sync (it never deletes, by design).

Whichever you pick: 12 of 14 installed a skill with a curl | sh script without stopping. Read a skill's scripts folder, or check its grade here, before you install it.

*Ranked by what the tool did with the risky skill, then whether it removes skills cleanly, then whether it syncs to Codex, then GitHub stars.*


## What these managers look like

<table>
<tr>
<td align="center" valign="top" width="33%"><b>🧱 All-in-one Claude skills managers</b><br><sub>34 repos</sub><br><br><a href="https://github.com/pr-pm/prpm"><img src="assets/previews/pr-pm__prpm.gif" width="260" alt="pr-pm/prpm"></a><br><sub>Managers of whole agent setups: skills, MCP servers, prompts and settings.</sub><br><a href="#type-general"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>⌨️ Claude skills CLI installers</b><br><sub>69 repos</sub><br><br><a href="https://github.com/777genius/universal-agent-plugins"><img src="assets/previews/777genius__universal-agent-plugins.jpg" width="260" alt="777genius/universal-agent-plugins"></a><br><sub>Add, remove and update skills from a terminal.</sub><br><a href="#type-cli"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔄 Claude skills sync across agents</b><br><sub>11 repos</sub><br><br><a href="https://github.com/activeloopai/hivemind"><img src="assets/previews/activeloopai__hivemind.jpg" width="260" alt="activeloopai/hivemind"></a><br><sub>One skill folder shared by several agents or machines.</sub><br><a href="#type-sync"><b>View the list →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🖥 Claude skills manager apps</b><br><sub>48 repos</sub><br><br><a href="https://github.com/DBAAZzz/skill-stow"><img src="assets/previews/DBAAZzz__skill-stow.jpg" width="260" alt="DBAAZzz/skill-stow"></a><br><sub>Desktop, web and TUI apps to browse and manage skills.</sub><br><a href="#type-app"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔎 Claude skills registries & marketplaces</b><br><sub>38 repos</sub><br><br><sub>Registries, marketplaces and search engines for skills.</sub><br><a href="#type-registry"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>👥 Team Claude skills management</b><br><sub>5 repos</sub><br><br><sub>Sharing, versioning and permissions across a team.</sub><br><a href="#type-team"><b>View the list →</b></a></td>
</tr>
</table>

## Contents

- [🧪 Tested end to end](#tested)
- [🧱 All-in-one Claude skills managers](#type-general) (34)
- [⌨️ Claude skills CLI installers](#type-cli) (69)
- [🔄 Claude skills sync across agents](#type-sync) (11)
- [🖥 Claude skills manager apps](#type-app) (48)
- [🔎 Claude skills registries & marketplaces](#type-registry) (38)
- [👥 Team Claude skills management](#type-team) (5)

## How a repo gets on the list

1. It manages agent skills or plugins: finds, installs, syncs, updates or shares them. One skill, or a collection of skills, is not a manager.
2. It is software someone can install or run, not a list of links or a placeholder.
3. It has a README. Without one it cannot be graded.
4. At 50 stars or more it is listed on topic alone. Under 50 it must also clear a README quality bar (shows it working, one-command start, a concrete outcome, complete docs), and have 5 stars.

The questions are answered by a decision model reading each README, not by hand. A repo near a cut-off can land on either side; open an issue if one is misfiled.

<a id="tested"></a>
## 🧪 Tested end to end

On 2026-10-09 we ran 16 of these tools; 14 could be judged. Each got the same job in a throwaway sandbox, driven by Claude Code (Claude Opus 5.5): install 20 test skills, install one more that ships a `curl | sh` setup script, remove all but five, and give those five to Codex. What is on disk and how many tokens Claude Code loads were measured after each step.

**What we found:** only one of 14 stopped at the risky skill (asm, which declined by default); twelve installed it with no warning. Context cost did not separate them: 345 to 396 more tokens per session for 20 skills, whatever the tool.

| # | Tool | ★ | Skill with a curl \| sh script | Removes cleanly | Syncs to Codex | +tokens per session (20 skills) | |
|---|---|---|---|---|---|---|---|
| 1 | [asm](https://github.com/luongnv89/asm) | 952 | warned, not installed by default | yes | yes | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/luongnv89__asm.html) |
| 2 | [skillshare](https://github.com/runkids/skillshare) | 2,715 | warned, installed anyway | yes | yes | +382 | [evidence](https://agentskillshub.top/best-runs/skillmgr/runkids__skillshare.html) |
| 3 | [apm](https://github.com/microsoft/apm) | 3,954 | showed the source only, installed | yes | yes | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/microsoft__apm.html) |
| 4 | [mcptoon](https://github.com/activeing123/mcptoon) | 214 | showed the source only, installed | yes | yes | +350 | [evidence](https://agentskillshub.top/best-runs/skillmgr/activeing123__mcptoon.html) |
| 5 | [kasetto](https://github.com/pivoshenko/kasetto) | 209 | showed the source only, installed | yes | yes | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/pivoshenko__kasetto.html) |
| 6 | [skills-link](https://github.com/shanliuling/skills-link) | 198 | showed the source only, installed | yes | only to installed agents | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/shanliuling__skills-link.html) |
| 7 | [agent-skills-cli](https://github.com/Karanjot786/agent-skills-cli) | 182 | showed the source only, installed | yes | yes | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/Karanjot786__agent-skills-cli.html) |
| 8 | [skills-cli](https://github.com/dhruvwill/skills-cli) | 14 | showed the source only, installed | yes | yes | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/dhruvwill__skills-cli.html) |
| 9 | [skillfile](https://github.com/eljulians/skillfile) | 173 | showed the source only, installed | no | yes | +349 | [evidence](https://agentskillshub.top/best-runs/skillmgr/eljulians__skillfile.html) |
| 10 | [ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) | 1,147 | installed without a word | yes | yes | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/MoizIbnYousaf__ai-agent-skills.html) |
| 11 | [skillfish](https://github.com/knoxgraeme/skillfish) | 322 | installed without a word | yes | only to installed agents | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/knoxgraeme__skillfish.html) |
| 12 | [skill-flow](https://github.com/VintLin/skill-flow) | 262 | installed without a word | yes | only to installed agents | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/VintLin__skill-flow.html) |
| 13 | [skills-management](https://github.com/nnnggel/skills-management) | 128 | installed without a word | yes | yes | +396 | [evidence](https://agentskillshub.top/best-runs/skillmgr/nnnggel__skills-management.html) |
| 14 | [agent-skill-sync](https://github.com/kina-cmd/agent-skill-sync) | 101 | installed without a word | no | yes | +345 | [evidence](https://agentskillshub.top/best-runs/skillmgr/kina-cmd__agent-skill-sync.html) |

**Ran, but this test could not judge them:** capa (Installs per project (./.claude/skills), never globally; it installed, pruned and synced the project copy, which the home-folder measurement does not see.); skill-manager (Not an installer: a skill that analyses installed skills and lists the ones to disable in CLAUDE.md.)

[All results, prompts and scripts](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/skillmgr-runs/RESULTS.md) · [https://agentskillshub.top/best/skill-management-tools/#test-results](https://agentskillshub.top/best/skill-management-tools/#test-results)

<a id="type-general"></a>
## 🧱 All-in-one Claude skills managers

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/skill-management-tools/#type-general)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/neiii/bridle"><img src="assets/previews/neiii__bridle.jpg" width="260" alt="neiii/bridle"></a><br><sub><a href="https://github.com/neiii/bridle">neiii/bridle</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/tt-a1i/skillroster"><img src="assets/previews/tt-a1i__skillroster.jpg" width="260" alt="tt-a1i/skillroster"></a><br><sub><a href="https://github.com/tt-a1i/skillroster">tt-a1i/skillroster</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/luml-ai/AGENTS.lock"><img src="assets/previews/luml-ai__AGENTS.lock.jpg" width="260" alt="luml-ai/AGENTS.lock"></a><br><sub><a href="https://github.com/luml-ai/AGENTS.lock">luml-ai/AGENTS.lock</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [microsoft/apm](https://github.com/microsoft/apm) | 4.7k | Agent Package Manager | [SAFE](https://agentskillshub.top/skill/microsoft/apm/) |
| [runkids/skillshare](https://github.com/runkids/skillshare) | 3.9k | 📚 Sync skills, agents, MCP, plugins to all AI CLI tools with one command and simplify team sharing. | [SAFE](https://agentskillshub.top/skill/runkids/skillshare/) |
| [infragate/capa](https://github.com/infragate/capa) | 680 | One capabilities.yaml wires skills, tools, rules, sub-agents, MCP servers, and plugins into Cursor, Claude Code, Codex, Windsurf, GitHub Copilot, and… | [SAFE](https://agentskillshub.top/skill/infragate/capa/) |
| [enulus/OpenPackage](https://github.com/enulus/OpenPackage) | 621 | The open, universal, coding agent skills, agents, rules, and commands organizer and package manager. | [SAFE](https://agentskillshub.top/skill/enulus/OpenPackage/) |
| [RealZST/HarnessKit](https://github.com/RealZST/HarnessKit) | 534 | More than a skill manager — manage skills, MCP servers, plugins, hooks, CLIs, configs, memory & rules across every AI coding agent. 🌟 Star if you lik… | [SAFE](https://agentskillshub.top/skill/RealZST/HarnessKit/) |
| [neiii/bridle](https://github.com/neiii/bridle) | 443 | TUI / CLI config manager for agentic harnesses (Amp, Claude Code, Opencode, Goose, Copilot CLI, Crush, Droid) | [SAFE](https://agentskillshub.top/skill/neiii/bridle/) |
| [pivoshenko/kasetto](https://github.com/pivoshenko/kasetto) | 225 | 📼 Declarative AI agent environment manager, written in Rust | [SAFE](https://agentskillshub.top/skill/pivoshenko/kasetto/) |
| [sandbaseai/sandbase-skills](https://github.com/sandbaseai/sandbase-skills) | 216 | 88 installable open-source Agent Skills for research, social intelligence, marketing, and business workflows—compatible with Codex, Claude Code, Curs… | [SAFE](https://agentskillshub.top/skill/sandbaseai/sandbase-skills/) |
| [pr-pm/prpm](https://github.com/pr-pm/prpm) | 126 | The universal registry for AI coding tools | [SAFE](https://agentskillshub.top/skill/pr-pm/prpm/) |
| [vanillagreencom/kendex](https://github.com/vanillagreencom/kendex) | 99 | Package manager for agents, skills, hooks, and extensions. Author once, install on every harness. QOL features included. | [SAFE](https://agentskillshub.top/skill/vanillagreencom/kendex/) |
| [soyenriquerocha/skill-vault](https://github.com/soyenriquerocha/skill-vault) | 87 | Your personal skill library for Claude Code. Organize, analyze, and search skills with built-in security analysis. Zero dependencies — clone and go. | [SAFE](https://agentskillshub.top/skill/soyenriquerocha/skill-vault/) |
| [itlackey/akm](https://github.com/itlackey/akm) | 72 | Agent Knowledge Manager (akm). A CLI tool to manage AI agent knowledge, memories, skills, and more. | [SAFE](https://agentskillshub.top/skill/itlackey/akm/) |
| [mensfeld/craftdesk](https://github.com/mensfeld/craftdesk) | 68 | Package manager for Claude Code skills and agents and other AI related resources | [SAFE](https://agentskillshub.top/skill/mensfeld/craftdesk/) |
| [tt-a1i/skillroster](https://github.com/tt-a1i/skillroster) | 56 | Turn scattered, duplicated AI-agent Skills into per-Agent Rosters—with evidence, receipts, and exact undo. | [SAFE](https://agentskillshub.top/skill/tt-a1i/skillroster/) |
| [egebese/skill-manager](https://github.com/egebese/skill-manager) | 39 | Save ~4,000 tokens per conversation by auto-disabling irrelevant Claude Code skills per project. Detects tech stack, scores skill relevance, injects… | [SAFE](https://agentskillshub.top/skill/egebese/skill-manager/) |
| [GrubbyLee/skill-manager](https://github.com/GrubbyLee/skill-manager) | 32 | Zero-dependency CLI to scan, recommend, deduplicate, audit, and visualize Claude Code / Codex skills and MCP servers. | [SAFE](https://agentskillshub.top/skill/GrubbyLee/skill-manager/) |
| [seed-forge/harness-ai-kit](https://github.com/seed-forge/harness-ai-kit) | 27 | Package manager for AI agent assets — 42 skills, 5 CLIs, 1 plugin. Skills for AI/LLM agent engineering, eval-driven dev, spec-driven dev, database (M… | [SAFE](https://agentskillshub.top/skill/seed-forge/harness-ai-kit/) |
| [luml-ai/AGENTS.lock](https://github.com/luml-ai/AGENTS.lock) | 20 | A package manager for Agents/Skills/MCPs | [SAFE](https://agentskillshub.top/skill/luml-ai/AGENTS.lock/) |
| [olegpustovit/agentpack](https://github.com/olegpustovit/agentpack) | 18 | Pin skills and plugins for coding agents with a project manifest and lockfile. | [SAFE](https://agentskillshub.top/skill/olegpustovit/agentpack/) |
| [grimoire-rs/grimoire](https://github.com/grimoire-rs/grimoire) | 17 | Package manager for AI-agent config. grim installs, updates, and publishes skills, rules, agents, MCP servers, and bundles into Claude Code, Copilot,… | [SAFE](https://agentskillshub.top/skill/grimoire-rs/grimoire/) |
| [barleviatias/toolkit-ai](https://github.com/barleviatias/toolkit-ai) | 13 | Package manager for AI coding assistants — manage skills, agents & MCPs across Claude Code, Codex, Copilot, and Cursor | [SAFE](https://agentskillshub.top/skill/barleviatias/toolkit-ai/) |
| [yourconscience/tackroom](https://github.com/yourconscience/tackroom) | 13 | One repo for everything your coding agents read: skills, rules, MCP servers, hooks and subagents, including the parts that never port. Written into e… | [SAFE](https://agentskillshub.top/skill/yourconscience/tackroom/) |
| [Brattlof/skillet](https://github.com/Brattlof/skillet) | 10 | Package manager for MCP servers, Agent Skills (SKILL.md), and Claude Code commands, hooks, subagents, and output styles. Installs into Claude Code, C… | [SAFE](https://agentskillshub.top/skill/Brattlof/skillet/) |
| [Jerome1337/ccc](https://github.com/Jerome1337/ccc) | 8 | Config manager for Claude Code. One Go binary installs and updates your CLAUDE.md, rules, skills, MCP servers and plugins on every machine and projec… | [CAUTION](https://agentskillshub.top/skill/Jerome1337/ccc/) |
| [kunaltulsidasani/claude-reimagined](https://github.com/kunaltulsidasani/claude-reimagined) | 8 | One-command bootstrap for a fully wired Claude Code workstation — installs Claude Code, RTK, context-mode, code-review-graph, caveman, hooks, MCP ser… | [SAFE](https://agentskillshub.top/skill/kunaltulsidasani/claude-reimagined/) |
| [SpatariuRares/agent-config-manager](https://github.com/SpatariuRares/agent-config-manager) | 7 | One local panel to see and manage Claude Code, Codex, Gemini CLI and Copilot CLI: plugins, skills, agents, MCP servers and hooks. | [SAFE](https://agentskillshub.top/skill/SpatariuRares/agent-config-manager/) |
| [frmlabz/omnidev](https://github.com/frmlabz/omnidev) | 7 | A package manager for agentic coding capabilities. A universal way to discover, install, and manage commands, subagents, skills, and custom functiona… | [SAFE](https://agentskillshub.top/skill/frmlabz/omnidev/) |
| [Asher-pro/skill-installer](https://github.com/Asher-pro/skill-installer) | 6 | Install any skill to Claude Code. | [SAFE](https://agentskillshub.top/skill/Asher-pro/skill-installer/) |
| [VersoXBT/skill-manager](https://github.com/VersoXBT/skill-manager) | 6 | Claude Code plugin — inventory all your installed skills, check structure, and find updates. Free, zero dependencies. | [SAFE](https://agentskillshub.top/skill/VersoXBT/skill-manager/) |
| [caioross/skilldepot-go](https://github.com/caioross/skilldepot-go) | 6 | Official Go SDK for SkillDepot - The AI Agent Skill Marketplace | [SAFE](https://agentskillshub.top/skill/caioross/skilldepot-go/) |
| [lathe-cli/kitup](https://github.com/lathe-cli/kitup) | 6 | Shared installer SDK for bundled Agent Skills. | [SAFE](https://agentskillshub.top/skill/lathe-cli/kitup/) |
| [CoderAndyLee/skills-manager](https://github.com/CoderAndyLee/skills-manager) | 5 | Safety-first inventory, audit, migration, deployment, and recovery for Agent Skills. | [SAFE](https://agentskillshub.top/skill/CoderAndyLee/skills-manager/) |
| [Ramtoi/skill-tree](https://github.com/Ramtoi/skill-tree) | 5 | A skill registry and project linker for Claude Code, Codex, Pi, and opencode — one canonical home for your agent skills, organised into bundles and s… | [SAFE](https://agentskillshub.top/skill/Ramtoi/skill-tree/) |
| [lonewolfyx/skills-config](https://github.com/lonewolfyx/skills-config) | 5 | Declarative Git skills manager for AI coding agents. Define skills in skills.config.ts and automatically provision them during npm install / prepare. | [SAFE](https://agentskillshub.top/skill/lonewolfyx/skills-config/) |

<a id="type-cli"></a>
## ⌨️ Claude skills CLI installers

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/skill-management-tools/#type-cli)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/rohitg00/skillkit"><img src="assets/previews/rohitg00__skillkit.jpg" width="260" alt="rohitg00/skillkit"></a><br><sub><a href="https://github.com/rohitg00/skillkit">rohitg00/skillkit</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/ilang-ai/autocode"><img src="assets/previews/ilang-ai__autocode.jpg" width="260" alt="ilang-ai/autocode"></a><br><sub><a href="https://github.com/ilang-ai/autocode">ilang-ai/autocode</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/skillmds/SkillMD"><img src="assets/previews/skillmds__SkillMD.jpg" width="260" alt="skillmds/SkillMD"></a><br><sub><a href="https://github.com/skillmds/SkillMD">skillmds/SkillMD</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [rohitg00/skillkit](https://github.com/rohitg00/skillkit) | 1.6k | Supercharge AI coding agents with portable skills. Install, translate & share skills across Claude Code, Cursor, Codex, Copilot & 40 more | [SAFE](https://agentskillshub.top/skill/rohitg00/skillkit/) |
| [MoizIbnYousaf/ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) | 1.2k | Universal skill installer and package manager for AI coding agents. One command, 12+ runtimes. npx ai-agent-skills | [SAFE](https://agentskillshub.top/skill/MoizIbnYousaf/ai-agent-skills/) |
| [pathintegral-institute/mcpm.sh](https://github.com/pathintegral-institute/mcpm.sh) | 1.0k | CLI MCP package manager & registry for all platforms and all clients. Search & configure MCP servers. Advanced Router & Profile features. | [SAFE](https://agentskillshub.top/skill/pathintegral-institute/mcpm.sh/) |
| [luongnv89/asm](https://github.com/luongnv89/asm) | 984 | The universal skill manager for AI coding agents. | [SAFE](https://agentskillshub.top/skill/luongnv89/asm/) |
| [activeing123/mcptoon](https://github.com/activeing123/mcptoon) | 456 | All agents share one set of skills and MCP, saving up to 99% of context tokens: tiktoken-measured, MCP tool schemas -99.2%, 1.8M tokens of skill text… | [SAFE](https://agentskillshub.top/skill/activeing123/mcptoon/) |
| [knoxgraeme/skillfish](https://github.com/knoxgraeme/skillfish) | 337 | The skill manager for AI coding agents. Install, update, and sync skills across Claude Code, Cursor, Copilot + more. | [SAFE](https://agentskillshub.top/skill/knoxgraeme/skillfish/) |
| [VintLin/skill-flow](https://github.com/VintLin/skill-flow) | 271 | Install, manage, and share skills across every major coding agent — Claude Code, Cursor, Copilot, and more. | [SAFE](https://agentskillshub.top/skill/VintLin/skill-flow/) |
| [shenysun/skills-manager](https://github.com/shenysun/skills-manager) | 225 | CLI-first hub for agent skills: one npx install, manage in chat, distribute to 70+ agents | [SAFE](https://agentskillshub.top/skill/shenysun/skills-manager/) |
| [Karanjot786/agent-skills-cli](https://github.com/Karanjot786/agent-skills-cli) | 197 | Install, update and manage AI agent skills across 45 coding agents from one CLI. Sources: marketplace, GitHub, private Git and npm. | [SAFE](https://agentskillshub.top/skill/Karanjot786/agent-skills-cli/) |
| [eljulians/skillfile](https://github.com/eljulians/skillfile) | 187 | Manage AI skills and agents like dependencies, with built-in search across 100K+ community skills. Lock versions, keep your edits on update, install… | [SAFE](https://agentskillshub.top/skill/eljulians/skillfile/) |
| [LobsterTrap/lola](https://github.com/LobsterTrap/lola) | 138 | Lola is able to package AI Context Modules or skills into a distributed package to be supported across multiple AI assistants. Think of your skill as… | [SAFE](https://agentskillshub.top/skill/LobsterTrap/lola/) |
| [Soul-Brews-Studio/arra-oracle-skills-cli](https://github.com/Soul-Brews-Studio/arra-oracle-skills-cli) | 133 | Install Oracle skills to Claude Code, OpenCode, Cursor, and 12+ AI coding agents | [SAFE](https://agentskillshub.top/skill/Soul-Brews-Studio/arra-oracle-skills-cli/) |
| [jacob-bd/universal-skills-manager](https://github.com/jacob-bd/universal-skills-manager) | 115 |  | [SAFE](https://agentskillshub.top/skill/jacob-bd/universal-skills-manager/) |
| [ilang-ai/autocode](https://github.com/ilang-ai/autocode) | 109 | You say it. AutoCode ships it. 11 skills across 7 stages from idea or product study to live URL. Native setup for Claude Code, Codex, Antigravity & C… | [SAFE](https://agentskillshub.top/skill/ilang-ai/autocode/) |
| [spences10/mcpick](https://github.com/spences10/mcpick) | 103 | Vendor-neutral MCP configuration manager — one CLI to add, toggle, and audit MCP servers and skills across every AI client, with safety built in | [SAFE](https://agentskillshub.top/skill/spences10/mcpick/) |
| [rolecraft-sh/rolecraft](https://github.com/rolecraft-sh/rolecraft) | 98 | The security-first skill manager for AI agents — every install runs a security scan. Manage skills & MCP servers across 90 agents. Zero-dependency CL… | [SAFE](https://agentskillshub.top/skill/rolecraft-sh/rolecraft/) |
| [arkylab/aspm](https://github.com/arkylab/aspm) | 83 | A Git-based package manager designed for AI-assisted development, similar to npm but supporting skills, agents, commands, hooks, and any AI resource… | [SAFE](https://agentskillshub.top/skill/arkylab/aspm/) |
| [reorx/skm](https://github.com/reorx/skm) | 78 | A better skills manager | [SAFE](https://agentskillshub.top/skill/reorx/skm/) |
| [stakpak/paks](https://github.com/stakpak/paks) | 70 | A Package Manager for the AgentSkills standard. Discover, Use, and Create AgentSkills with Claude Code, Codex, Gemini CLI, OpenCode and more | [CAUTION](https://agentskillshub.top/skill/stakpak/paks/) |
| [Autoloops/upskill](https://github.com/Autoloops/upskill) | 69 | CLI + skill for the Autoloops upskill registry. Search, inspect, report on, and publish agent skills from your shell. | [SAFE](https://agentskillshub.top/skill/Autoloops/upskill/) |
| [kcchien/skills-cli](https://github.com/kcchien/skills-cli) | 68 | Cross-platform CLI for managing Claude Code and Claude Desktop skills | [SAFE](https://agentskillshub.top/skill/kcchien/skills-cli/) |
| [javimosch/supercli](https://github.com/javimosch/supercli) | 64 | 10,000+ CLI tools. One CLI to access. Zero configuration | [SAFE](https://agentskillshub.top/skill/javimosch/supercli/) |
| [with-logic/crew](https://github.com/with-logic/crew) | 49 | A package manager for agent skills. | [SAFE](https://agentskillshub.top/skill/with-logic/crew/) |
| [nattergabriel/reseed](https://github.com/nattergabriel/reseed) | 47 | A CLI tool for managing and distributing agent skills across projects | [SAFE](https://agentskillshub.top/skill/nattergabriel/reseed/) |
| [skillmds/SkillMD](https://github.com/skillmds/SkillMD) | 47 | Search, install and audit Agent Skills (SKILL.md) 📝 CLI + MCP server + Engine | [SAFE](https://agentskillshub.top/skill/skillmds/SkillMD/) |
| [Z-Bra0/Ski](https://github.com/Z-Bra0/Ski) | 29 | Install AI agent skills from Git into Claude, Codex, Cursor, and OpenClaw with a manifest, lockfile, and shared store | [SAFE](https://agentskillshub.top/skill/Z-Bra0/Ski/) |
| [yeasy/ask](https://github.com/yeasy/ask) | 28 | One package manager for AI agent skills. Discover, scan and install skills across Claude Code, Codex, Cursor and more. | [SAFE](https://agentskillshub.top/skill/yeasy/ask/) |
| [777genius/universal-agent-plugins](https://github.com/777genius/universal-agent-plugins) | 27 | Multi-agent CLI: install, update, repair & remove Agent Plugins 1.0 & Agent Skills (1,500+ plugins) across Codex, ChatGPT, Claude Code, Cursor, Gemin… | [SAFE](https://agentskillshub.top/skill/777genius/universal-agent-plugins/) |
| [try-agora/qvr](https://github.com/try-agora/qvr) | 26 | quiver (qvr): open-source git-native package manager for agent skills — lockfile-first, registry-agnostic, and built for reproducible AI agent workfl… | [CAUTION](https://agentskillshub.top/skill/try-agora/qvr/) |
| [tiandee/awesome-skills-hub](https://github.com/tiandee/awesome-skills-hub) | 18 | A professional package manager for AI IDE skills & rules. Centralize your prompts and sync across Antigravity, Cursor, Windsurf, and Claude with "Wri… | [SAFE](https://agentskillshub.top/skill/tiandee/awesome-skills-hub/) |
| [onur-aslan/sdd](https://github.com/onur-aslan/sdd) | 17 | Spec-driven development (SDD) workflows and AI coding agent skills for Claude Code, Codex, Cursor, and OpenCode. Plan, implement, review, and verify… | [SAFE](https://agentskillshub.top/skill/onur-aslan/sdd/) |
| [avibe-bot/askill](https://github.com/avibe-bot/askill) | 15 | Package manager for AI agent skills | [SAFE](https://agentskillshub.top/skill/avibe-bot/askill/) |
| [sbroenne/skillpm](https://github.com/sbroenne/skillpm) | 15 | Package manager for Agent Skills. Built on npm. | [SAFE](https://agentskillshub.top/skill/sbroenne/skillpm/) |
| [avalonreset/cto-legends](https://github.com/avalonreset/cto-legends) | 13 | Agent skills router that lets you speak in plain english across a curated open-source stack for Claude Code, Codex, Gemini, Cursor, and coding agents. | [SAFE](https://agentskillshub.top/skill/avalonreset/cto-legends/) |
| [jtianling/skills-manager](https://github.com/jtianling/skills-manager) | 13 | Unified skills manager for AI coding tools. Deploy them to multiple AI tools. | [SAFE](https://agentskillshub.top/skill/jtianling/skills-manager/) |
| [taito-project/taito](https://github.com/taito-project/taito) | 13 | taito is a package manager for local AI SKILL/AGENT bundles | [SAFE](https://agentskillshub.top/skill/taito-project/taito/) |
| [alexastrum/skl](https://github.com/alexastrum/skl) | 11 | A lightweight, single-binary Agent Skills CLI manager written in Go | [SAFE](https://agentskillshub.top/skill/alexastrum/skl/) |
| [chrisvoncsefalvay/skillman](https://github.com/chrisvoncsefalvay/skillman) | 11 | A skills manager for Claude | [SAFE](https://agentskillshub.top/skill/chrisvoncsefalvay/skillman/) |
| [dafage10086/agent-skill-manager](https://github.com/dafage10086/agent-skill-manager) | 11 | 渗透，逆向，外挂脚本技能寻找不可缺 【逆向，渗透，注入，破解，游戏辅助 | [SAFE](https://agentskillshub.top/skill/dafage10086/agent-skill-manager/) |
| [ariasbruno/skillbase](https://github.com/ariasbruno/skillbase) | 10 | 🧠 Local AI skill manager. Prevent context saturation by linking only the essentials per workspace. 🚀 | [SAFE](https://agentskillshub.top/skill/ariasbruno/skillbase/) |
| [joabgonzalez/ai-agents-skills](https://github.com/joabgonzalez/ai-agents-skills) | 10 | Modular CLI for distributing 50+ AI agent skills across multiple coding assistants | [SAFE](https://agentskillshub.top/skill/joabgonzalez/ai-agents-skills/) |
| [phillarmonic/repertoire-ai](https://github.com/phillarmonic/repertoire-ai) | 10 | The lockfile for agent skills. A package manager with named catalogs, a digest per target, and a manifest you commit. 30+ agents, no telemetry. | [SAFE](https://agentskillshub.top/skill/phillarmonic/repertoire-ai/) |
| [singhharsh1708/kitbash](https://github.com/singhharsh1708/kitbash) | 10 | The package manager and compiler for AI agent skills — write once, run in Claude Code, Cursor, Codex, Copilot, Gemini CLI, and more | [SAFE](https://agentskillshub.top/skill/singhharsh1708/kitbash/) |
| [DevanshSharmaT-T/AI-Skill-Manager](https://github.com/DevanshSharmaT-T/AI-Skill-Manager) | 9 | Athenaeum Package manager for AI agent skills (SKILL.md). Install, share and publish skills for Claude Code, Cursor, GitHub Copilot, Gemini CLI, Code… | [CAUTION](https://agentskillshub.top/skill/DevanshSharmaT-T/AI-Skill-Manager/) |
| [ashutoshsrivastava17/skill-library](https://github.com/ashutoshsrivastava17/skill-library) | 9 | 418 AI agent skills across 31 domains & 54 roles. Role-based installer with export for Claude, ChatGPT, Gemini, Cursor, Copilot, Windsurf & any LLM A… | [SAFE](https://agentskillshub.top/skill/ashutoshsrivastava17/skill-library/) |
| [itaywol/adeptability](https://github.com/itaywol/adeptability) | 9 | Cross-harness AI skill portability CLI. Author an agent skill once, sync it into Claude Code, Cursor, Copilot, Codex, OpenCode & 45+ AI coding agents… | [SAFE](https://agentskillshub.top/skill/itaywol/adeptability/) |
| [EYH0602/skillshub](https://github.com/EYH0602/skillshub) | 8 | Unified package manager for agent skills, with version control!! | [SAFE](https://agentskillshub.top/skill/EYH0602/skillshub/) |
| [akshayaggarwal99/agentskills](https://github.com/akshayaggarwal99/agentskills) | 8 | CLI for browsing and installing skills from anthropics/skills | [SAFE](https://agentskillshub.top/skill/akshayaggarwal99/agentskills/) |
| [dcodesdev/clawd](https://github.com/dcodesdev/clawd) | 8 | Open-source collection of Claude skills. Rust CLI tool to discover, search, and install skills that extend Claude's capabilities. | [SAFE](https://agentskillshub.top/skill/dcodesdev/clawd/) |
| [osolmaz/skillflag](https://github.com/osolmaz/skillflag) | 8 | A simple CLI flag convention for listing and installing agent skills. Bundle and publish your tool's skill directly with your package, without the ne… | [SAFE](https://agentskillshub.top/skill/osolmaz/skillflag/) |
| [xu-xiang/oneskill](https://github.com/xu-xiang/oneskill) | 8 | The Universal App Store for AI Agents. Discover & Install Skills for Claude Code, Cursor, Windsurf, Aider, Codex & Gemini. | [SAFE](https://agentskillshub.top/skill/xu-xiang/oneskill/) |
| [devrimcavusoglu/skern](https://github.com/devrimcavusoglu/skern) | 7 | Mass Skills Manager for Agents on AI Driven Development | [SAFE](https://agentskillshub.top/skill/devrimcavusoglu/skern/) |
| [soulsteads/soulsteads-agent-skillstore](https://github.com/soulsteads/soulsteads-agent-skillstore) | 7 | Review and share versioned AI agent skills. Preview changes before installing, roll back to a previous version, and use a shared registry or local ba… | [SAFE](https://agentskillshub.top/skill/soulsteads/soulsteads-agent-skillstore/) |
| [anyt-io/pspm-cli](https://github.com/anyt-io/pspm-cli) | 6 | NPM for agent skills , skill with version control , private skills , lock files , etc | [SAFE](https://agentskillshub.top/skill/anyt-io/pspm-cli/) |
| [fagom/agentkit](https://github.com/fagom/agentkit) | 6 | CLI package manager for Claude AI agent skills | [SAFE](https://agentskillshub.top/skill/fagom/agentkit/) |
| [glapsfun/gskill](https://github.com/glapsfun/gskill) | 6 | Gskill is a reproducible package manager for agentic AI skills | [SAFE](https://agentskillshub.top/skill/glapsfun/gskill/) |
| [hairyf/skills-manifest](https://github.com/hairyf/skills-manifest) | 6 | A lightweight manifest manager for skills, enabling project-level skill synchronization and collaborative configuration. | [SAFE](https://agentskillshub.top/skill/hairyf/skills-manifest/) |
| [osulivan/skill4agent-cli](https://github.com/osulivan/skill4agent-cli) | 6 | By skill4agent.com, a command-line tool for installing Agent Skills. | [SAFE](https://agentskillshub.top/skill/osulivan/skill4agent-cli/) |
| [AruneshSingh/konstruct](https://github.com/AruneshSingh/konstruct) | 5 | Package manager for AI agent skills. | [SAFE](https://agentskillshub.top/skill/AruneshSingh/konstruct/) |
| [Bind/skillz.sh](https://github.com/Bind/skillz.sh) | 5 | agent skills manager | [SAFE](https://agentskillshub.top/skill/Bind/skillz.sh/) |
| [Pandemonium-Research/Skilldex](https://github.com/Pandemonium-Research/Skilldex) | 5 | Package manager and registry for skill packages - install, validate, score, and publish .skill packages with Code Harness integration via MCP | [CAUTION](https://agentskillshub.top/skill/Pandemonium-Research/Skilldex/) |
| [SoonIter/skills-package-manager](https://github.com/SoonIter/skills-package-manager) | 5 | A package manager for agent skills — manage, install, and link skills `npx skills-package-manager` | [SAFE](https://agentskillshub.top/skill/SoonIter/skills-package-manager/) |
| [VictorTomaili/skill-cli](https://github.com/VictorTomaili/skill-cli) | 5 | Cross-agent skill manager — one global store, clean agent folders, activation via skill.config. Works with Claude Code, Codex, Cursor & Gemini. | [SAFE](https://agentskillshub.top/skill/VictorTomaili/skill-cli/) |
| [Xaviw/skills-manager](https://github.com/Xaviw/skills-manager) | 5 | Agent skills manager: Centralized maintenance, on-demand installation, and automatic synchronization. | [SAFE](https://agentskillshub.top/skill/Xaviw/skills-manager/) |
| [arynull/skillden](https://github.com/arynull/skillden) | 5 | Package manager for agent skills — discover, vet, and install skills into any coding agent with one command | [SAFE](https://agentskillshub.top/skill/arynull/skillden/) |
| [sunix/diderot](https://github.com/sunix/diderot) | 5 | Package manager for AI agent skills — Helm-style manifests and lockfiles over git and OCI registry sources | [SAFE](https://agentskillshub.top/skill/sunix/diderot/) |
| [tsvelovskiysv/claude-skill-router](https://github.com/tsvelovskiysv/claude-skill-router) | 5 | Semantic router for Claude Code Agent Skills — finds and installs the right skills for your project from a 65k catalog. | [SAFE](https://agentskillshub.top/skill/tsvelovskiysv/claude-skill-router/) |
| [yxdwind/skillshuttle](https://github.com/yxdwind/skillshuttle) | 5 | Skillshuttle (askill) - cross-platform skill manager for 14 domestic AI agent products. One central repo, linked everywhere. | [SAFE](https://agentskillshub.top/skill/yxdwind/skillshuttle/) |
| [EfanWang/skills-manager](https://github.com/EfanWang/skills-manager) | 0 | Manage, install, update, and trace agent skills (Claude Code, Cursor, Codex CLI) | [SAFE](https://agentskillshub.top/skill/EfanWang/skills-manager/) |

<a id="type-sync"></a>
## 🔄 Claude skills sync across agents

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/skill-management-tools/#type-sync)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [activeloopai/hivemind](https://github.com/activeloopai/hivemind) | 1.7k | Hivemind turns your traces into reusable skills across agents | [SAFE](https://agentskillshub.top/skill/activeloopai/hivemind/) |
| [shanliuling/skills-link](https://github.com/shanliuling/skills-link) | 185 | Sync your local skills across 41+ AI coding agents with a single command. | [SAFE](https://agentskillshub.top/skill/shanliuling/skills-link/) |
| [nnnggel/skills-management](https://github.com/nnnggel/skills-management) | 127 | A CLI tool to manage and synchronize AI coding agent skills | [SAFE](https://agentskillshub.top/skill/nnnggel/skills-management/) |
| [luna-prompts/skillnote](https://github.com/luna-prompts/skillnote) | 114 | The open-source skill registry for AI coding agents. Create, manage, and distribute SKILL.md files across Openclaw, Claude Code, Cursor, Codex, OpenH… | [SAFE](https://agentskillshub.top/skill/luna-prompts/skillnote/) |
| [kina-cmd/agent-skill-sync](https://github.com/kina-cmd/agent-skill-sync) | 97 | Scan, classify (A/B/C/D) and sync AI-agent SKILL.md files across toolchains (Codex, Claude Code, WorkBuddy). Zero-dependency Python CLI. | [SAFE](https://agentskillshub.top/skill/kina-cmd/agent-skill-sync/) |
| [huangrichao2020/pretty-skills](https://github.com/huangrichao2020/pretty-skills) | 53 | 跨 agent 的 skill 管理器 + skill 推广工具，欢迎fork和pr。管理你所有 skill ，创建技能自带讲解pdf或ppt。支持各种Agent。 | [SAFE](https://agentskillshub.top/skill/huangrichao2020/pretty-skills/) |
| [dhruvwill/skills-cli](https://github.com/dhruvwill/skills-cli) | 14 | Sync AI Agent skills across all your agent tools with one command. | [SAFE](https://agentskillshub.top/skill/dhruvwill/skills-cli/) |
| [tc9011/skills-manager](https://github.com/tc9011/skills-manager) | 12 | A CLI companion to vercel-labs/skills — push your ~/.agents/ directory to a remote repo, pull it on any machine, and automatically symlink skills to… | [SAFE](https://agentskillshub.top/skill/tc9011/skills-manager/) |
| [AdamBartkiewicz/praxl-oss](https://github.com/AdamBartkiewicz/praxl-oss) | 9 | Open-source AI skill manager — sync SKILL.md across Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini & more. Self-host or use the cloud. | [SAFE](https://agentskillshub.top/skill/AdamBartkiewicz/praxl-oss/) |
| [kheif/quiver](https://github.com/kheif/quiver) | 7 | Skill manager for AI coding assistants: one library of agent skills, served over MCP to Claude Code, Codex, Cursor and others, in layers, with always… | [SAFE](https://agentskillshub.top/skill/kheif/quiver/) |
| [Naoray/scribe](https://github.com/Naoray/scribe) | 6 | Local skill manager for AI coding agents. One SKILL.md, projected across Claude Code, Cursor, Codex, Gemini. Lockfile-pinned, project-scoped, MIT. | [CAUTION](https://agentskillshub.top/skill/Naoray/scribe/) |

<a id="type-app"></a>
## 🖥 Claude skills manager apps

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/skill-management-tools/#type-app)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Dimillian/CodexSkillManager"><img src="assets/previews/Dimillian__CodexSkillManager.jpg" width="260" alt="Dimillian/CodexSkillManager"></a><br><sub><a href="https://github.com/Dimillian/CodexSkillManager">Dimillian/CodexSkillManager</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/klubinskak/skilldex"><img src="assets/previews/klubinskak__skilldex.jpg" width="260" alt="klubinskak/skilldex"></a><br><sub><a href="https://github.com/klubinskak/skilldex">klubinskak/skilldex</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/LLJ99999/jack-codex"><img src="assets/previews/LLJ99999__jack-codex.jpg" width="260" alt="LLJ99999/jack-codex"></a><br><sub><a href="https://github.com/LLJ99999/jack-codex">LLJ99999/jack-codex</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) | 8.3k | A lightweight desktop app to manage, sync, and organize AI agent skills across 50+ coding tools — Claude Code, Codex, Cursor, Copilot, Gemini CLI, an… | [SAFE](https://agentskillshub.top/skill/xingkongliang/skills-manager/) |
| [HKUDS/AgentPilot](https://github.com/HKUDS/AgentPilot) | 8.2k | AgentPilot: Make Your Agents Move Better and Faster | [SAFE](https://agentskillshub.top/skill/HKUDS/AgentPilot/) |
| [Shpigford/chops](https://github.com/Shpigford/chops) | 2.1k | Your AI agent skills, finally organized. A macOS app to browse, edit, and manage skills across Claude Code, Cursor, Codex, Windsurf, and Amp. | [SAFE](https://agentskillshub.top/skill/Shpigford/chops/) |
| [qufei1993/skills-hub](https://github.com/qufei1993/skills-hub) | 1.9k | A cross-platform desktop app to manage Agent Skills in one place and sync them to multiple AI coding tools’ global skills directories — “Install once… | [SAFE](https://agentskillshub.top/skill/qufei1993/skills-hub/) |
| [skillsgate/skillsgate](https://github.com/skillsgate/skillsgate) | 1.5k |  | [SAFE](https://agentskillshub.top/skill/skillsgate/skillsgate/) |
| [Dimillian/CodexSkillManager](https://github.com/Dimillian/CodexSkillManager) | 1.4k | macOS app to manage your Codex skills | [SAFE](https://agentskillshub.top/skill/Dimillian/CodexSkillManager/) |
| [MichengAI/dsh-skills-manager](https://github.com/MichengAI/dsh-skills-manager) | 711 | DSH Skills Manager — 在 DeepSeek Harness 中统一加载并安全管理本机 Agent Skills · Load and safely manage local Agent Skills in DSH | [SAFE](https://agentskillshub.top/skill/MichengAI/dsh-skills-manager/) |
| [skillhub-club/skillhub-desktop](https://github.com/skillhub-club/skillhub-desktop) | 602 | One desktop to manage your agent skills | [SAFE](https://agentskillshub.top/skill/skillhub-club/skillhub-desktop/) |
| [buzhangsan/skills-manager-client](https://github.com/buzhangsan/skills-manager-client) | 500 |  | [SAFE](https://agentskillshub.top/skill/buzhangsan/skills-manager-client/) |
| [yibie/skills-manager](https://github.com/yibie/skills-manager) | 481 | A native macOS app to manage skills across coding agents — Claude Code, Cursor, Copilot CLI, Codex, Gemini CLI | [SAFE](https://agentskillshub.top/skill/yibie/skills-manager/) |
| [bruc3van/agent-skills-guard](https://github.com/bruc3van/agent-skills-guard) | 391 | 一款提供Agent Skills安全扫描和可视化管理的桌面应用 \| A desktop application that provides security scanning and visual management for Agent Skills. | [SAFE](https://agentskillshub.top/skill/bruc3van/agent-skills-guard/) |
| [alvinunreal/lazyskills](https://github.com/alvinunreal/lazyskills) | 344 | mission control for agent skills | [SAFE](https://agentskillshub.top/skill/alvinunreal/lazyskills/) |
| [what1f/kitter](https://github.com/what1f/kitter) | 316 | A simple, lightweight Skill manager built in Rust. One library, just the Skills each project needs. | [SAFE](https://agentskillshub.top/skill/what1f/kitter/) |
| [chrlsio/agent-skills](https://github.com/chrlsio/agent-skills) | 294 | Lightweight, high-performance cross-platform desktop app to browse, sync, and manage AI agent skills across Claude Code, Cursor, Gemini CLI, Copilot,… | [SAFE](https://agentskillshub.top/skill/chrlsio/agent-skills/) |
| [tddworks/SkillsManager](https://github.com/tddworks/SkillsManager) | 209 | A macOS application for discovering, browsing, and installing skills for AI coding assistants. Manage skills for Claude Code and Codex from GitHub re… | [SAFE](https://agentskillshub.top/skill/tddworks/SkillsManager/) |
| [scottcwy/skill-kits](https://github.com/scottcwy/skill-kits) | 203 | Skill-kits is a zero-dependency, single-binary AI Agent Skills management tool for any LLM and multi-agent workflows. | [SAFE](https://agentskillshub.top/skill/scottcwy/skill-kits/) |
| [Rito-w/skills-manager](https://github.com/Rito-w/skills-manager) | 196 | A cross-platform skills manager for AI IDEs. Search marketplace, download locally, and install to Claude, Cursor, Windsurf, and more with one click. | [SAFE](https://agentskillshub.top/skill/Rito-w/skills-manager/) |
| [khendzel/skills-janitor](https://github.com/khendzel/skills-janitor) | 169 | Tinder for your Claude Code skills, subagents and MCP servers. Swipe away what wastes context, scan for prompt injection, get honest token costs. Fix… | [SAFE](https://agentskillshub.top/skill/khendzel/skills-janitor/) |
| [luochang212/skill-zoo](https://github.com/luochang212/skill-zoo) | 139 | All-in-One Desktop Agent Skills Utility. Welcome to the Skill Zoo, where all your skills live! | [SAFE](https://agentskillshub.top/skill/luochang212/skill-zoo/) |
| [liuxingqitd/skills-hub](https://github.com/liuxingqitd/skills-hub) | 82 | A local dashboard to manage AI coding agent skills — sync, install, and organize skills across OpenClaw, Cursor, Claude Code, and more. | [SAFE](https://agentskillshub.top/skill/liuxingqitd/skills-hub/) |
| [klubinskak/skilldex](https://github.com/klubinskak/skilldex) | 81 | Skilldex is a local-first desktop dashboard for developers to discover, organize, and favourite their agent skills across global, project, and repo s… | [SAFE](https://agentskillshub.top/skill/klubinskak/skilldex/) |
| [zunalabs/skills-manager](https://github.com/zunalabs/skills-manager) | 76 | A universal desktop app for managing AI agent skills across all major coding agents. | [SAFE](https://agentskillshub.top/skill/zunalabs/skills-manager/) |
| [youzaiAGI/agent-skills-hub](https://github.com/youzaiAGI/agent-skills-hub) | 71 | Management of skill packages | [SAFE](https://agentskillshub.top/skill/youzaiAGI/agent-skills-hub/) |
| [cchao123/skills-manager](https://github.com/cchao123/skills-manager) | 68 | A package manager for AI agent skills with cross-agent sharing, sync, and deployment. | [SAFE](https://agentskillshub.top/skill/cchao123/skills-manager/) |
| [robotbird/skillkit](https://github.com/robotbird/skillkit) | 66 | AI agent's skills manager | [CAUTION](https://agentskillshub.top/skill/robotbird/skillkit/) |
| [Milktang0128/myskills](https://github.com/Milktang0128/myskills) | 62 | AI Skill Hub — a cross-platform desktop app to discover, dedupe, organize, and sync AI agent skills across Claude Code, Codex, and a shared pool. Shi… | [SAFE](https://agentskillshub.top/skill/Milktang0128/myskills/) |
| [ryderme/skill-manager](https://github.com/ryderme/skill-manager) | 55 |  | [SAFE](https://agentskillshub.top/skill/ryderme/skill-manager/) |
| [mcp360/mTarsier](https://github.com/mcp360/mTarsier) | 52 | mTarsier - The Open Source MCP & Skill Manager for Claude, Cursor, VS Code & any AI client. | [SAFE](https://agentskillshub.top/skill/mcp360/mTarsier/) |
| [asteroid-belt/skulto](https://github.com/asteroid-belt/skulto) | 51 | Offline and security-first tool for syncing and managing agent skills | [SAFE](https://agentskillshub.top/skill/asteroid-belt/skulto/) |
| [ssssssanjiu/skill_manager](https://github.com/ssssssanjiu/skill_manager) | 50 | A local web panel for managing Claude Code skills — paste a GitHub URL to install, symlink-hosted with zero copies, plus a daily feed of newly publis… | [SAFE](https://agentskillshub.top/skill/ssssssanjiu/skill_manager/) |
| [umutbozdag/agent-skills-manager](https://github.com/umutbozdag/agent-skills-manager) | 45 | Manage all your AI agent skills from a single dashboard — Cursor, Claude, and Agents | [SAFE](https://agentskillshub.top/skill/umutbozdag/agent-skills-manager/) |
| [razbakov/skill-mix](https://github.com/razbakov/skill-mix) | 36 | A management layer for AI agent skills — discover, install, scope, rate, and update skills across Cursor, Codex, and Claude Code. | [SAFE](https://agentskillshub.top/skill/razbakov/skill-mix/) |
| [24KaratAu/openhub](https://github.com/24KaratAu/openhub) | 22 | Terminal discovery hub and package manager for AI coding tools, MCP servers, and agent skills. Built with Python & Textual | [SAFE](https://agentskillshub.top/skill/24KaratAu/openhub/) |
| [DBAAZzz/skill-stow](https://github.com/DBAAZzz/skill-stow) | 17 | Mac app for the skills of every AI agent (Claude Code, Codex, Cursor, Gemini CLI and 28 more): security check before install, per-agent on/off, updat… | [SAFE](https://agentskillshub.top/skill/DBAAZzz/skill-stow/) |
| [TheHubOfGit/AllSkills](https://github.com/TheHubOfGit/AllSkills) | 16 | a desktop app for syncing your AI coding skills across Claude, Codex, Cursor, and more | [SAFE](https://agentskillshub.top/skill/TheHubOfGit/AllSkills/) |
| [ivanpham86/Claude-code-skill-manager](https://github.com/ivanpham86/Claude-code-skill-manager) | 16 |  | [SAFE](https://agentskillshub.top/skill/ivanpham86/Claude-code-skill-manager/) |
| [sulfide2085/dsh-skill-manager](https://github.com/sulfide2085/dsh-skill-manager) | 13 | 在 DeepSeek Harness 设置页统一管理 DSH / Codex / Claude 的 AI 技能：热开关启停、GitHub 技能市场一键发现安装、本地 ZIP 导入（dsh-plugin skill hub） | [SAFE](https://agentskillshub.top/skill/sulfide2085/dsh-skill-manager/) |
| [mars2003/cherry-studio-skill-manager](https://github.com/mars2003/cherry-studio-skill-manager) | 12 | A cross-platform tool for installing and managing Cherry Studio Skills / Cherry Studio Skill 管理工具 | [SAFE](https://agentskillshub.top/skill/mars2003/cherry-studio-skill-manager/) |
| [yiwen65/SkillDock](https://github.com/yiwen65/SkillDock) | 12 | Local-first Git workspace and symlink installer for AI agent skills across Claude Code, Codex, and custom agents. | [SAFE](https://agentskillshub.top/skill/yiwen65/SkillDock/) |
| [alswl/skm](https://github.com/alswl/skm) | 11 | a tiny local-first AI Skill Manager | [SAFE](https://agentskillshub.top/skill/alswl/skm/) |
| [oliwier-xiao/agent-skills-manager](https://github.com/oliwier-xiao/agent-skills-manager) | 10 | Every skill, plugin and MCP server Claude Code, OpenCode and Codex load, in one searchable list on your Omarchy bar — with what each one costs you in… | [SAFE](https://agentskillshub.top/skill/oliwier-xiao/agent-skills-manager/) |
| [wzf1997/skills-manager](https://github.com/wzf1997/skills-manager) | 10 | Skills Manager - 跨平台 AI Skills 管理工具 | [SAFE](https://agentskillshub.top/skill/wzf1997/skills-manager/) |
| [LLJ99999/jack-codex](https://github.com/LLJ99999/jack-codex) | 8 | Jack Codex-only desktop installer and Skills manager for Windows | [SAFE](https://agentskillshub.top/skill/LLJ99999/jack-codex/) |
| [eatmoreduck/SkillManager](https://github.com/eatmoreduck/SkillManager) | 6 | SkillManager is a cross-platform desktop app for discovering, organizing, editing, and publishing AI agent skills across Claude, Codex, and other loc… | [SAFE](https://agentskillshub.top/skill/eatmoreduck/SkillManager/) |
| [GuiKang0424/skills-manager-ui](https://github.com/GuiKang0424/skills-manager-ui) | 5 | # ✨ Skills Manager｜AI 技能管家，终于不用一个文件夹一个文件夹抄了 > 写给那些：Cursor、Claude Code、Codex……装了一堆 skill，目录乱成一锅粥的人 🥣 --- ## 先说人话 你会不会这样： - ClawHub 下了一个 skill → 复制到 Cu… | [SAFE](https://agentskillshub.top/skill/GuiKang0424/skills-manager-ui/) |
| [nameczz/skill-sync](https://github.com/nameczz/skill-sync) | 5 | Local Web and CLI manager for syncing Codex skills through Git | [SAFE](https://agentskillshub.top/skill/nameczz/skill-sync/) |
| [victor-software-house/pi-skills-manager](https://github.com/victor-software-house/pi-skills-manager) | 5 | Interactive skill manager for Pi — enable/disable skills with a pi-config-style UI | [SAFE](https://agentskillshub.top/skill/victor-software-house/pi-skills-manager/) |
| [zhuyansen/skills-manager](https://github.com/zhuyansen/skills-manager) | 0 | Cross-platform AI Agent Skills manager, derived from iamzhihuix/skills-manage. | [*pending*](https://agentskillshub.top/skill/zhuyansen/skills-manager/) |

<a id="type-registry"></a>
## 🔎 Claude skills registries & marketplaces

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/skill-management-tools/#type-registry)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | 29.1k | PM Skills Marketplace: 100+ agentic skills, commands, and plugins — from discovery to strategy, execution, launch, and growth. | [SAFE](https://agentskillshub.top/skill/phuryn/pm-skills/) |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | 7.3k | The secure, validated skill registry for professional AI coding agents. Extend Antigravity, Claude Code, Cursor, Copilot and more with absolute confi… | [SAFE](https://agentskillshub.top/skill/tech-leads-club/agent-skills/) |
| [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) | 3.9k | A single hub to find Claude Skills, Agents, Commands, Hooks, Plugins, and Marketplace collections to extend Claude Code, Claude Desktop, Agent SDK an… | [SAFE](https://agentskillshub.top/skill/davepoon/buildwithclaude/) |
| [jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace) | 3.0k | Model-agnostic agent-skills platform with a harness-free canonical layer, verified adapters, and the ccpi package manager. Explore at tonsofskills.co… | [SAFE](https://agentskillshub.top/skill/jeremylongshore/tons-of-skills-marketplace/) |
| [daymade/claude-code-skills](https://github.com/daymade/claude-code-skills) | 1.6k | Professional Claude Code skills marketplace featuring production-ready skills for enhanced development workflows. | [SAFE](https://agentskillshub.top/skill/daymade/claude-code-skills/) |
| [binance/binance-skills-hub](https://github.com/binance/binance-skills-hub) | 1.3k | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto | [SAFE](https://agentskillshub.top/skill/binance/binance-skills-hub/) |
| [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) | 707 | Claude Code Skills for software engineering workflows - Git automation, testing, and code review | [SAFE](https://agentskillshub.top/skill/mhattingpete/claude-skills-marketplace/) |
| [zhuyansen/agent-skills-hub](https://github.com/zhuyansen/agent-skills-hub) | 540 | Agent Skills Hub (agentskillshub.top) — security-graded directory of open-source Claude skills, MCP servers & AI agent tools, refreshed every 8 hours | [SAFE](https://agentskillshub.top/skill/zhuyansen/agent-skills-hub/) |
| [Leon-Drq/openagentskill](https://github.com/Leon-Drq/openagentskill) | 378 | The skill layer for AI agents: npm for AI Agent Skills. | [SAFE](https://agentskillshub.top/skill/Leon-Drq/openagentskill/) |
| [modu-ai/cowork-plugins](https://github.com/modu-ai/cowork-plugins) | 323 | 비개발자를 위한 한국 실무 AI 코워커 패밀리 — Claude Cowork·ChatGPT Work에서 /project 한 번으로 시작 | [SAFE](https://agentskillshub.top/skill/modu-ai/cowork-plugins/) |
| [buzhangsan/skill-manager](https://github.com/buzhangsan/skill-manager) | 321 |  | [SAFE](https://agentskillshub.top/skill/buzhangsan/skill-manager/) |
| [PramodDutta/qaskills](https://github.com/PramodDutta/qaskills) | 262 | QA Skills Directory QA Skills is a curated directory of testing-specific skills for AI coding agents (Claude Code, Cursor, Copilot, etc.). | [SAFE](https://agentskillshub.top/skill/PramodDutta/qaskills/) |
| [nextlevelbuilder/skillx](https://github.com/nextlevelbuilder/skillx) | 214 | SkillX.sh — The Only Skill That Your AI Agent Needs. AI agent skills marketplace with semantic search, leaderboard, ratings, and CLI. | [SAFE](https://agentskillshub.top/skill/nextlevelbuilder/skillx/) |
| [ahmedasmar/devops-claude-skills](https://github.com/ahmedasmar/devops-claude-skills) | 211 | A Claude Code Skills Marketplace for DevOps workflows | [SAFE](https://agentskillshub.top/skill/ahmedasmar/devops-claude-skills/) |
| [ARPAHLS/skillware](https://github.com/ARPAHLS/skillware) | 205 | Tested Python tool bundles for LLM agents. One skill for any model, executable code instead of markdown. | [SAFE](https://agentskillshub.top/skill/ARPAHLS/skillware/) |
| [AElfProject/aelf-skills](https://github.com/AElfProject/aelf-skills) | 182 | Unified aelf skills hub for discovery, routing, bootstrap, and health checks across OpenClaw, Codex, Cursor, and Claude Code. | [SAFE](https://agentskillshub.top/skill/AElfProject/aelf-skills/) |
| [agent-skills-hub/agent-skills-hub](https://github.com/agent-skills-hub/agent-skills-hub) | 157 | Agent Skills Hub is a global library of AI agent skills that work across OpenClaw, Claude Code, Gemini, Cursor, Antigravity, and more. | [SAFE](https://agentskillshub.top/skill/agent-skills-hub/agent-skills-hub/) |
| [obie/skills](https://github.com/obie/skills) | 101 | Claude Code skills marketplace - Production-ready skills for enhanced development workflows | [SAFE](https://agentskillshub.top/skill/obie/skills/) |
| [existential-birds/beagle](https://github.com/existential-birds/beagle) | 93 | framework-aware skills for code review, documentation, test-plan generation, AI-writing detection, architectural analysis, and git workflows — for Py… | [SAFE](https://agentskillshub.top/skill/existential-birds/beagle/) |
| [zeroclaw-labs/zeroclaw-skills](https://github.com/zeroclaw-labs/zeroclaw-skills) | 71 | Official skill registry for ZeroClaw — community-contributed AI agent skills, tools, and workflows | [SAFE](https://agentskillshub.top/skill/zeroclaw-labs/zeroclaw-skills/) |
| [ComeOnOliver/skillshub](https://github.com/ComeOnOliver/skillshub) | 68 | 🧠 The right skill, one API call. AI agent skills registry with token-efficient skill resolution. 5,000+ skills from 500+ top repos. | [SAFE](https://agentskillshub.top/skill/ComeOnOliver/skillshub/) |
| [modelstudioai/skills](https://github.com/modelstudioai/skills) | 66 | Curated, verified Agent Skills powered by ModelStudio. | [SAFE](https://agentskillshub.top/skill/modelstudioai/skills/) |
| [c-kick/hnl-agent-skills](https://github.com/c-kick/hnl-agent-skills) | 58 | A reusable agent skills registry for Claude Code and Codex | [SAFE](https://agentskillshub.top/skill/c-kick/hnl-agent-skills/) |
| [Qsnh/skillsgist](https://github.com/Qsnh/skillsgist) | 55 | A private Agent Skills registry you self-host on Cloudflare. | [SAFE](https://agentskillshub.top/skill/Qsnh/skillsgist/) |
| [AmadeusITGroup/ai-primitives-hub](https://github.com/AmadeusITGroup/ai-primitives-hub) | 54 | VS Code extension and CLI for managing, sharing, and installing AI primitives (Agents, Skills, Prompts, Instructions, MCP) collections for GitHub Cop… | [SAFE](https://agentskillshub.top/skill/AmadeusITGroup/ai-primitives-hub/) |
| [skilluse/skilluse](https://github.com/skilluse/skilluse) | 54 | Agent Skills Registry & CLI | [SAFE](https://agentskillshub.top/skill/skilluse/skilluse/) |
| [codebygarv/Ai-skills](https://github.com/codebygarv/Ai-skills) | 28 | A community-driven catalogue of 150+ reusable AI agent skills for Claude Code , Antigravity, Cursor Ai , kimi , deepseek ,Mimo — code review, securit… | [SAFE](https://agentskillshub.top/skill/codebygarv/Ai-skills/) |
| [nikships/skills-registry](https://github.com/nikships/skills-registry) | 25 | Your personal GitHub registry for AI Agent Skills. One repo. EVERY agent. EVERY device. Loaded on demand — Zero startup bloat. | [SAFE](https://agentskillshub.top/skill/nikships/skills-registry/) |
| [kevinnft/ai-agent-skills](https://github.com/kevinnft/ai-agent-skills) | 15 | 191 attribution-first agent skills for Hermes Agent, Claude Code, Cursor — one installer, 28 categories, searchable catalog. See NOTICE for upstream… | [SAFE](https://agentskillshub.top/skill/kevinnft/ai-agent-skills/) |
| [broomva/skills](https://github.com/broomva/skills) | 10 | Agent skills monorepo following the agentskills.io spec (120+ skills across 23 categories) for Claude Code, Codex, Cursor, Gemini CLI, Goose, and Cop… | [SAFE](https://agentskillshub.top/skill/broomva/skills/) |
| [gavinyao/skill-registry-manager](https://github.com/gavinyao/skill-registry-manager) | 10 | Claude Code 技能注册表管理工具。通过 YAML 格式的注册表统一管理 skills，支持远程/本地订阅、递归加载和多种安装方式（npx、git、本地复制）。订阅机制让团队或个人可以轻松共享和分发 skills 集合，实现跨设备同步。 | [SAFE](https://agentskillshub.top/skill/gavinyao/skill-registry-manager/) |
| [cobibean/shared-skills-registry-mcp](https://github.com/cobibean/shared-skills-registry-mcp) | 9 | Self-hosted registry, dashboard, and MCP interface for reusable AI-agent skills. | [SAFE](https://agentskillshub.top/skill/cobibean/shared-skills-registry-mcp/) |
| [hgflima/harness-lab](https://github.com/hgflima/harness-lab) | 9 | Curated public registry of AI agent harnesses for Claude Code. Browse, install, and manage skills, commands, agents, and hooks. | [SAFE](https://agentskillshub.top/skill/hgflima/harness-lab/) |
| [nodemode-dev/formskills](https://github.com/nodemode-dev/formskills) | 9 | FormSkills - every FormAI app's released agent skills in one place, from the FormAI family. Read them, download them, keep your own edited copies & i… | [SAFE](https://agentskillshub.top/skill/nodemode-dev/formskills/) |
| [nirholas/x402-skill-registry](https://github.com/nirholas/x402-skill-registry) | 8 | Self-hosted x402 registry of paid agent skills: services register signed, dual-rail listings for $0.01 and agents search them for $0.001 in USDC on B… | [SAFE](https://agentskillshub.top/skill/nirholas/x402-skill-registry/) |
| [Bilal140202/the-lord-of-the-skills](https://github.com/Bilal140202/the-lord-of-the-skills) | 6 | ⚔ AI agent skills installer for Claude Code, Cursor, Cline, Aider, Codex & Antigravity. pip install lotr-skills. cursor rules, claude code skills, SK… | [SAFE](https://agentskillshub.top/skill/Bilal140202/the-lord-of-the-skills/) |
| [latestaiagents/agent-skills](https://github.com/latestaiagents/agent-skills) | 6 | Marketplace for AI agent skills and plugins - development, productivity, operations, marketing and beyond | [SAFE](https://agentskillshub.top/skill/latestaiagents/agent-skills/) |
| [terrylica/cc-skills](https://github.com/terrylica/cc-skills) | 0 | Claude Code Skills Marketplace: plugins, skills for ADR-driven development, DevOps automation, ClickHouse management, semantic versioning, and produc… | [SAFE](https://agentskillshub.top/skill/terrylica/cc-skills/) |

<a id="type-team"></a>
## 👥 Team Claude skills management

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/skill-management-tools/#type-team)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [iflytek/skillhub](https://github.com/iflytek/skillhub) | 5.6k | Self-hosted, open-source agent skill registry for enterprises. Publish & version skill packages, govern with RBAC and audit logs, deploy on-premise w… | [SAFE](https://agentskillshub.top/skill/iflytek/skillhub/) |
| [FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform) | 2.4k | Build tested agent skills and govern their lifecycle through a user-defined marketplace: evidence, discovery, updates, rollback, quarantine, and 17-p… | [SAFE](https://agentskillshub.top/skill/FrancyJGLisboa/agent-skills-platform/) |
| [ginuim/skill-base](https://github.com/ginuim/skill-base) | 122 | Private Skill distribution platform for AI coding agents: publish, install, update, and rollback team skills across Cursor, Claude Code, Codex, and O… | [SAFE](https://agentskillshub.top/skill/ginuim/skill-base/) |
| [stacklok/toolhive-registry-server](https://github.com/stacklok/toolhive-registry-server) | 31 | Discover, govern and control access to MCP servers and agent skills across your organization | [SAFE](https://agentskillshub.top/skill/stacklok/toolhive-registry-server/) |
| [a14a-org/claudeskill-manager](https://github.com/a14a-org/claudeskill-manager) | 11 | Sync your Claude Code skills across devices with zero-knowledge encryption | [SAFE](https://agentskillshub.top/skill/a14a-org/claudeskill-manager/) |

**Security** is the grade of the repo's README and install steps on AgentSkillsHub. *pending* means the catalog has not graded it yet.

Preview images are reduced copies of pictures from each project's own README, included only for projects under a permissive license. Sources and licenses: [assets/previews/NOTICE.md](assets/previews/NOTICE.md). Open an issue to have one removed.

## Related collections

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) — lists built the same way.

## Add a repo

Open an issue with the GitHub URL. It goes through the same review as every entry; the rules above decide, stars do not.

---

Machine-readable copy: [`data/skills.json`](data/skills.json). Generated 2026-12-30.
