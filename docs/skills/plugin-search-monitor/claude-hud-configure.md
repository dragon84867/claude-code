# claude-hud:configure - 配置 HUD 显示选项

> 通过交互式引导流程配置 claude-hud 的布局、预设和显示元素，同时保留高级手动配置。

## 概述

`claude-hud:configure` 提供一个结构化的交互式配置流程，让用户根据自己的偏好调整 HUD 状态栏的显示内容和布局方式。技能会根据当前是否已有配置文件自动选择不同的引导流程：新用户走「布局 -> 预设 -> 开关」流程，老用户走「开关 -> Git 样式 -> 布局/重置」流程。

核心机制是读取并合并 `~/.claude/plugins/claude-hud/config.json` 配置文件，同时保留用户手动设置的高级选项（如颜色、路径层级、阈值等）不被覆盖。

## 所属插件

**claude-hud** -- Claude Code 状态栏插件，在输入框下方实时显示模型、上下文、Git 状态等会话信息。

## 使用场景

- 首次配置 HUD 后想要调整显示元素（例如开启 Token 明细显示）
- 切换 HUD 布局样式（展开模式、紧凑模式、带分隔符的紧凑模式）
- 选择不同的预设方案（Full / Essential / Minimal）
- 调整 Git 状态显示的详细程度
- 设置或修改自定义显示文本
- 临时关闭某些 HUD 元素以减少视觉干扰

## 用法

调用方式：`/claude-hud:configure`

无需传递参数。技能会自动检测配置状态并启动对应流程。

### 流程 A：新用户（无现有配置）

依次回答 5 个问题：

1. **布局选择** -- Expanded（推荐，多行语义分组）、Compact（单行）、Compact + Separators（单行带分隔符）
2. **预设选择** -- Full（全部开启）、Essential（活动 + Git）、Minimal（仅核心）
3. **关闭项** -- 从预设已开启的项中选择要关闭的
4. **开启项** -- 从预设未开启的项中选择要开启的
5. **自定义文本** -- 可选添加一句自定义显示文本（最多 80 字符）

### 流程 B：现有用户（已有配置）

依次回答最多 5 个问题：

1. **关闭项** -- 从当前已开启的项中选择要关闭的
2. **开启项** -- 从当前未关闭的项中选择要开启的
3. **Git 样式** -- 仅分支名 / 分支 + 脏标记 / 完整详情 / 文件统计
4. **布局/重置** -- 保持当前 / 切换布局 / 重置为预设
5. **自定义文本** -- 修改、添加或移除自定义文本

## 示例

### 示例 1: 新用户完整配置

```
/claude-hud:configure
```

交互流程：
```
Q1: Choose your HUD layout:
  > Expanded (Recommended)

Q2: Choose a starting configuration:
  > Full

Q3: Disable any of these? (enabled by your preset)
  > Token breakdown, Output speed

Q4: Enable any of these? (disabled by your preset)
  > (Full 预设已全部开启，此步跳过)

Q5: Add a custom phrase to display in the HUD?
  > Skip
```

配置完成后显示预览：
```
[Opus | Pro] | my-project git:(main*)
Context ████░░░░░ 45% | Usage ██░░░░░░░░ 25% (1h 30m / 5h)
◐ Edit: file.ts | ✓ Read x3
▸ Fix auth bug (2/5)
```

### 示例 2: 调整现有配置

```
/claude-hud:configure
```

交互流程：
```
Q1: What do you want to DISABLE? (currently enabled)
  > Agents status

Q2: What do you want to ENABLE? (currently disabled)
  > Config counts, Session duration

Q3: How much git info to show?
  > Full details -- git:(main* ↑2 ↓1)

Q4: Change layout or reset to preset?
  > Keep current

Q5: Update your custom phrase?
  > Enter custom text -> "Build fast, ship faster"
```

### 示例 3: 快速重置为最小化配置

```
/claude-hud:configure
```

在流程 B 的第 4 步选择「Reset to Essential」，即可一键重置为活动 + Git 的精简配置。

## 注意事项

- **始终显示的元素**：模型名称（如 `[Opus]`）和上下文进度条（如 `████░░░░░░ 45%`）始终显示，不可关闭
- **高级配置保留**：`colors.*`、`pathLevels`、`display.usageThreshold`、`display.environmentThreshold` 等高级手动配置在保存时会被保留，不会被此引导流程覆盖
- **布局映射关系**：
  - Expanded 对应 `lineLayout: "expanded", showSeparators: false`
  - Compact 对应 `lineLayout: "compact", showSeparators: false`
  - Compact + Separators 对应 `lineLayout: "compact", showSeparators: true`
- **预设差异**：
  - Full -- 所有功能开启
  - Essential -- 工具活动 + Agent + Todo + Git + 会话时长
  - Minimal -- 仅 Git（默认预设）
- **保存前预览**：配置变更会在保存前显示差异摘要和 HUD 预览效果，用户确认后才写入
- **取消操作**：如果用户在任意步骤按 Esc 取消，配置不会被修改
- **无变更检测**：如果配置没有实质变化，技能会提示「No changes needed」而非写入相同内容
- **即时生效**：与 `setup` 不同，`configure` 写入的显示选项配置更改会立即反映在 HUD 上
- **旧配置迁移**：`layout: "default"` 或 `layout: "separators"` 的旧格式配置会在加载时自动迁移为新的 `lineLayout` + `showSeparators` 格式
- **与 `claude-hud:setup` 的关系**：`setup` 负责安装和 statusLine 命令配置，`configure` 负责 HUD 显示内容的个性化调整，两者配合使用
