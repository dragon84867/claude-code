# claude-hud:setup - 配置 claude-hud 状态栏

> 自动检测运行环境并配置 claude-hud 插件作为 Claude Code 的状态栏显示。

## 概述

`claude-hud:setup` 是一个跨平台的自动化安装配置技能，用于将 claude-hud 插件设置为 Claude Code 的状态栏（statusLine）。它能够自动检测操作系统、Shell 环境和 JavaScript 运行时（bun 或 node），生成正确的启动命令，并写入 Claude Code 的 `settings.json` 配置文件。

该技能解决的核心问题是：claude-hud 插件安装后需要手动配置 `statusLine` 才能生效，而配置过程涉及平台差异、运行时检测、路径拼接等繁琐步骤。此技能将整个过程自动化为一条命令。

## 所属插件

**claude-hud** -- 一个 Claude Code 状态栏插件，可在输入框下方实时显示模型名称、上下文使用率、Git 状态、工具活动、Token 用量等信息，帮助用户掌握当前会话状态。

## 使用场景

- 首次安装 claude-hud 插件后，需要完成状态栏配置
- 升级 claude-hud 后需要重新验证配置是否正常
- 从一台机器迁移到另一台机器后重新配置
- 状态栏突然不显示，需要排查和修复
- 在 Windows（PowerShell / Git Bash）、macOS、Linux、WSL 等不同环境中配置

## 用法

调用方式：`/claude-hud:setup`

无需传递参数，技能会自动执行以下步骤：

1. **Ghost 安装检测（Step 0）** -- 检查是否存在不一致的插件状态（缓存残留、注册表孤儿等）
2. **环境检测（Step 1）** -- 识别平台（darwin/linux/win32）、Shell 类型、运行时路径（bun 优先，node 兜底）
3. **命令生成与测试（Step 2）** -- 生成 statusLine 启动命令并验证其能正常输出
4. **写入配置（Step 3）** -- 将生成的命令合并到 `~/.claude/settings.json` 的 `statusLine` 字段
5. **可选功能（Step 4）** -- 询问是否启用工具活动、Agent 状态、会话信息等额外显示元素
6. **验证与完成（Step 5）** -- 确认 HUD 是否正常工作，必要时进行故障排查

## 示例

### 示例 1: 基本安装配置

```
/claude-hud:setup
```

技能将自动检测环境（例如 macOS + zsh + bun），生成如下配置并写入 `settings.json`：

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash -c 'plugin_dir=$(ls -d \"${CLAUDE_CONFIG_DIR:-$HOME/.claude}\"/plugins/cache/claude-hud/claude-hud/*/ 2>/dev/null | awk -F/ '\"'\"'{ print $(NF-1) \"\\t\" $(0) }'\"'\"' | sort -t. -k1,1n -k2,2n -k3,3n -k4,4n | tail -1 | cut -f2-); exec \"/opt/homebrew/bin/bun\" --env-file /dev/null \"${plugin_dir}src/index.ts\"'"
  }
}
```

配置写入后需要重启 Claude Code 才能生效。

### 示例 2: 修复 Ghost 安装

如果之前的安装中断，技能会检测到不一致状态并提供修复选项：

```
/claude-hud:setup
```

输出示例：
```
Cache: YES | Registry: NO | Temp: /Users/you/.claude/plugins/cache/temp_local_abc123
检测到 Ghost 安装 -- 缓存存在但注册表中无记录。是否清理并重新安装？
```

### 示例 3: Windows PowerShell 环境

在 Windows + PowerShell 环境下运行时，技能会生成适合 PowerShell 的命令格式：

```
/claude-hud:setup
```

生成的命令使用 `powershell -Command` 包装，通过 `Get-ChildItem` 动态查找最新版本的插件目录。

### 示例 4: 启用额外功能

配置完成后，技能会询问是否启用可选功能：

```
Enable any optional HUD features? (all hidden by default)
- Tools activity -- 显示运行中/已完成的工具（如 Edit: file.ts | Read x3）
- Agents & Todos -- 显示子 Agent 状态和任务进度
- Session info -- 显示会话时长和配置计数
- Session name -- 显示会话名称
- Custom line -- 显示自定义文本
```

选择后会将配置写入 `~/.claude/plugins/claude-hud/config.json`。

## 注意事项

- **必须先安装插件**：运行此技能前，需要先通过 `/plugin install claude-hud` 安装插件
- **需要 JavaScript 运行时**：系统需要安装 bun 或 Node.js，技能优先使用 bun（性能更好）
- **重启生效**：写入配置后必须完全退出并重新启动 Claude Code
- **动态版本查找**：生成的命令会动态查找最新安装的插件版本，插件更新后无需重新配置
- **跨平台差异**：Windows + Git Bash 使用 bash 格式命令，Windows + PowerShell 使用 PowerShell 格式命令，不可混用
- **Linux EXDEV 问题**：如果 `/tmp` 和用户目录在不同文件系统上，安装可能失败，需要设置 `TMPDIR` 环境变量
- **WSL 环境**：在 WSL 中运行时使用 Linux 指令，确保插件安装在 Linux 环境而非 Windows 侧
- **与 `claude-hud:configure` 的关系**：`setup` 负责初始安装和 statusLine 配置，`configure` 负责后续的 HUD 显示选项调整
