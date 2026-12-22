# 交接本 · handoff-notebook

一个适用于 Codex 的轻量 Skill：把多步骤任务的计划与执行进度写入项目目录的「计划书.md」和「进度.md」。长对话时保存交接状态，新对话只凭这两份文件就能继续任务，不必重新交代背景。

## 功能

- 开始多步骤任务时，先把目标、约束、步骤和验收写入「计划书.md」。
- 执行时按步骤更新「进度.md」，记录已完成的步骤、实际产物、验证结果和下一步。
- 对话超过 30 轮或上下文用掉一半时，先保存进度，再提醒你新开对话。
- 新对话中发送「按交接本接着干」，Skill 会读取两份交接文件并从断点继续。

## 安装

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

## 可选：自动会话接力

如果环境中安装了配套的 `auto-handoff` 技能，用户要求无人值守长任务或上下文将满时自动换会话续跑时，会按其说明启动接力；本 Skill 仍负责维护两份交接文件。

## 适用范围

适用于支持 `SKILL.md` 的 Codex 环境；核心规则以 Markdown 编写，也可手动复制到其他支持 Skill 的代理使用。

## 许可证

MIT License，详见 [LICENSE](LICENSE)。
