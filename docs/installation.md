# 安装与更新

安装与更新统一使用 `npx skills@1.9.0`。需要 Node.js ≥22.20.0，从远程仓库安装另需 Git。CLI 版本与本仓库版本独立，Skill 内容取自所选的远程仓库或本地工作树。[CLI 命令参考](https://github.com/vercel-labs/skills/blob/v1.9.0/docs/commands.md)

## 安装和更新前检查

在目标项目根目录用 `npx skills@1.9.0 list --json` 检查已有同名 Skill，并查看实际目录与客户端符号链接。项目副本状态为 `modified`、`untracked`、来源不符，或发现未列出的同名项时，先备份到安装目录之外，或把定制合并进自己的 Skill 来源。若为 `missing`，先确认锁记录与实际路径。用户级安装先用 `npx skills@1.9.0 list --global` 核对名称、来源和实际目录。

`add` 可以替换同名目录，`update` 在上游内容变化时也可能重装。建议在普通终端交互安装，看到 `overwrites` 时先处理同名副本，再继续确认。CLI 检测到 Agent 环境时可能自动跳过确认，因此 Agent 也应先完成上述检查。

## 安装到当前项目

在目标项目根目录运行。以下示例给 Codex 安装方案实施和任务记录两个 Skill。

```bash
npx skills@1.9.0 add wannanbigpig/ai-engineering-collaboration --skill plan-execution --skill aitasks-maintenance --agent codex
npx skills@1.9.0 list --json
```

本地开发时，在目标项目用本仓库的绝对路径作为来源。

```bash
npx skills@1.9.0 add /absolute/path/to/ai-engineering-collaboration --skill plan-execution --skill aitasks-maintenance --agent codex
```

项目安装后核对 `list --json` 中的路径、`source` 和 `status: tracked`，并确认 `skills-lock.json` 中有对应来源和内容哈希。每个包内的 `LICENSE` 随目录一起安装。锁文件写入失败时，已复制的文件可能仍在，重试前先核对实际状态。打开项目新会话可点名调用 Skill，核对实际加载路径。

可用 `add <来源> --list` 查看源仓库提供的名称，用 `--skill '*'` 选择全部 Skill。需要跨项目共享时，在安装命令中加入 `--global` 并核对该客户端的用户级目录。

## 更新或移除

从远程仓库安装后，可先用 `npx skills@1.9.0 check` 查看上游更新和项目本地修改。两者都可能使 `check` 返回 1，按实际输出处理。完成[安装和更新前检查](#安装和更新前检查)后，仅更新已确认可替换的项。

```bash
npx skills@1.9.0 update --project plan-execution aitasks-maintenance
```

本地来源有改动时，完成同样的检查后重新运行本地安装命令。用户级更新使用 `update --global` 并点名。卸载前核对路径和来源，项目卸载示例为 `npx skills@1.9.0 remove plan-execution aitasks-maintenance`，用户级卸载加 `--global`。

## 客户端与项目规则

安装多个客户端时可指定 `--agent codex claude-code`。Codex、Cursor、Gemini CLI 和 OpenCode 的项目安装目录为 `.agents/skills/`，Claude Code 为 `.claude/skills/`，ZCode 为 `.zcode/skills/`。ZCode 可在设置的 Skills 页面刷新并启用。项目目录、用户级目录及实际加载分别核对。[固定版本的客户端路径表](https://github.com/vercel-labs/skills/blob/v1.9.0/docs/agents.md#supported-agents)

CLI 安装 Skill 时不替项目编写 `AGENTS.md` 或配置 `.gitignore`。首次启用任务记录时，个人本地排除写在 Git 的 `info/exclude`，团队明确共享忽略规则时才更新根 `.gitignore`。已有跟踪策略优先。需要常驻工程规则时，直接复制并合并 [README 中的规则正文](../README.md#推荐自定义规则)。

Gemini CLI 默认读取 `GEMINI.md`。如需同时读取项目现有的 `AGENTS.md`，可在 `.gemini/settings.json` 配置两个文件名。[Gemini CLI 项目上下文配置](https://geminicli.com/docs/cli/gemini-md/#customize-the-context-file-name)

```json
{
  "context": {
    "fileName": ["AGENTS.md", "GEMINI.md"]
  }
}
```

### 不同工具放在哪里

以下默认入口按 **2026-11-24 的官方文档**核对。`~` 表示用户主目录，`<project>` 表示当前项目或 Workspace。单项目规则合并到项目文件，跨项目规则合并到该工具支持的个人全局入口，保留已有规则。

| 工具 | 个人全局规则 | 项目规则 | 官方说明 |
| --- | --- | --- | --- |
| Codex（本地） | `~/.codex/AGENTS.md`；自定义 `CODEX_HOME` 时用 `$CODEX_HOME/AGENTS.md` | `<project>/AGENTS.md`，适用子目录可用 `AGENTS.override.md` | [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| Claude Code | `~/.claude/CLAUDE.md` | `<project>/CLAUDE.md` 或 `<project>/.claude/CLAUDE.md` | [Memory](https://code.claude.com/docs/en/memory) |
| Gemini CLI | `~/.gemini/GEMINI.md` | `<project>/GEMINI.md`；文件名可配置 | [Context files](https://geminicli.com/docs/cli/gemini-md/) |
| OpenCode | `~/.config/opencode/AGENTS.md` | `<project>/AGENTS.md` 及适用目录规则 | [V1 固定版本](https://github.com/anomalyco/opencode/blob/v1.19.0/packages/web/src/content/docs/rules.mdx#precedence)、[V2](https://opencode.ai/docs/instructions/) |
| Cursor 编辑器 | 设置中的 **User Rules** | 根目录和适用子目录的 `AGENTS.md` 或 `<project>/.cursor/rules/*.mdc` | [Rules](https://cursor.com/docs/rules) |
| ZCode | `~/.zcode/AGENTS.md` | 当前 Workspace 根目录的 `AGENTS.md` | [项目指令](https://zcode.z.ai/cn/docs/agents) |

`~/.agents/skills/` 是 Skill 目录，不能据此推断 `~/.agents/AGENTS.md` 会被这些工具自动读取。若把后者作为个人共享源，需要显式引用，或连接到各工具支持的原生规则入口；仅把文件放在那里不会建立通用的全局规则。

- **复用项目规则**：Claude Code 可在根 `CLAUDE.md` 中写 `@AGENTS.md`；Gemini 可在根 `GEMINI.md` 中写 `@./AGENTS.md`，或按[客户端与项目规则](#客户端与项目规则)配置 `context.fileName`。选择一种引入方式，避免重复加载。
- **Codex 覆盖优先级**：同目录存在非空 `AGENTS.override.md` 时，优先于 `AGENTS.md`；全局目录取自 `CODEX_HOME`，未设置时才是 `~/.codex`。
- **发现规则有版本差异**。Claude Code v2.1.277+ 在当前目录及祖先没有适用的 `CLAUDE.md` 时，默认可读取项目 `AGENTS.md`，也受项目指令配置影响。OpenCode V1 按文件名沿目录树回退，V2 在每一层判断。ZCode 按全局、当前 Workspace 根目录的顺序拼接。[Claude Code AGENTS.md](https://code.claude.com/docs/en/memory#when-claude-code-reads-agentsmd) · [OpenCode 迁移说明](https://opencode.ai/docs/migrate-v1/#instruction-files)
- **核对生效**。合并规则后刷新或新开会话，核对实际加载来源。客户端升级或发布本仓库时，按对应版本重新核对受影响的路径。规则文件及客户端设置由用户自行合并。

## 已有旧副本

改用 `npx` 前，按[安装和更新前检查](#安装和更新前检查)核对旧目录和链接，保留已定制内容。项目规则与忽略规则按项目需要手工合并。若仍有用户级旧副本，在项目新会话检查实际加载路径后再决定是否移除。
