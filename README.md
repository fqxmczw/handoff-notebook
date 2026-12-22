# 交接本 · handoff-notebook

一个轻量 Skill：把多步骤任务的计划与执行进度写入项目目录的「计划书.md」和「进度.md」。长对话时保存交接状态，新对话只凭这两份文件就能继续任务，不必重新交代背景。

交接文件只记录项目事实，不依赖某个代理的会话记录，所以可以在 Claude Code、Codex、Antigravity 等不同代理之间接力：一个代理做到一半，换另一个代理发送「按交接本接着干」即可继续。

## 功能

- 开始多步骤任务时，先把目标、约束、步骤和验收写入「计划书.md」。
- 执行时按步骤更新「进度.md」，记录已完成的步骤、实际产物、验证结果和下一步。
- 对话超过 30 轮或上下文用掉一半时，先保存进度，再提醒你新开对话。
- 新对话中发送「按交接本接着干」，Skill 会读取两份交接文件并从断点继续。
- 记录每次更新的代理，交接文件不写入凭证，多个对话不同时写入。

## 安装

### 通过 Magpie 安装（推荐，所有代理共用）

[Magpie](https://usemagpie.ai) 的 Library 可以把一个 Skill 同时交给 Claude Code、Codex、Antigravity、Copilot 等多个代理，开启技能路由后由 `magpie-skills` 统一列出。

1. 打开 Magpie 应用，进入 **资源库 › 技能 › 资源库中**（不要点「发现」，那里只搜 skills.sh）。
2. 在列表上方的输入框填写 `fqxmczw/handoff-notebook`，点击 **查找技能**。
3. 勾选 `handoff-notebook`，选择要使用它的代理，点击 **安装 1 个技能**。
4. 开启「技能自动更新」后，本仓库更新会自动同步到各代理；也可以手动运行 `magpie library skill update handoff-notebook`。

命令行可调整已安装 Skill 的代理范围，例如：

```sh
magpie library skill agents handoff-notebook claude,codex,antigravity
```

### 只给 Codex 安装

在 Codex 中发送：

```text
请从 https://github.com/fqxmczw/handoff-notebook 安装 skills/handoff-notebook。
```

也可以使用 Codex 自带的 skill-installer：

**Windows PowerShell**

```powershell
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
python (Join-Path $codexRoot 'skills/.system/skill-installer/scripts/install-skill-from-github.py') --repo fqxmczw/handoff-notebook --path skills/handoff-notebook
```

**macOS / Linux**

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" --repo fqxmczw/handoff-notebook --path skills/handoff-notebook
```

安装器遇到同名 Skill 会停止，避免覆盖已有修改。

## 使用

开始多步骤任务：

```text
用交接本，帮我完成……
```

长对话接近上下文上限时，Skill 会把当前进度写入 `进度.md`，并提醒：

```text
交接已保存。在同一项目目录新开对话，发送「按交接本接着干」。
```

新对话进入同一个项目目录后：

```text
按交接本接着干
```

Skill 会先读 `计划书.md` 和 `进度.md`，核对实际产物状态，然后从第一个未完成的步骤继续。

## 生成的文件

交接文件保存在目标项目目录，不保存在 Skill 目录：

- `计划书.md`：任务目标、约束、验收、带编号的步骤。
- `进度.md`：当前状态、已完成步骤及验证证据、下一步、待验证与阻塞、交接备注。

## 目录结构

```text
skills/handoff-notebook/
├── SKILL.md
└── agents/openai.yaml
```

## 适用范围

适用于任何支持 `SKILL.md` 的代理（Claude Code、Codex、Antigravity 等）。`agents/openai.yaml` 只是 Codex 界面的显示名称，其他代理会忽略它。核心规则用 Markdown 编写，也可以手动复制到其他代理使用。

## 许可证

MIT License，详见 [LICENSE](LICENSE)。
