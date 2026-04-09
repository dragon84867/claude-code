# 使用 Git Worktrees 进行隔离开发

> 创建隔离的 Git 工作树，在不切换分支的情况下同时进行多个功能的开发。

## 概述

Git Worktrees 允许在同一个仓库下创建多个隔离的工作区，每个工作区对应不同的分支，互不干扰。这解决了传统开发中频繁切换分支、丢失工作状态、构建缓存失效等问题。

该技能提供了一套系统化的目录选择流程和安全验证机制，确保 worktree 的创建既可靠又符合项目约定。

核心原则：**系统化的目录选择 + 安全验证 = 可靠的隔离开发环境。**

## 使用场景

- 需要在不影响当前工作区的情况下开始新功能的开发
- 执行实现计划前需要创建隔离环境
- 需要同时在多个分支上工作（如修复紧急 bug 的同时继续功能开发）
- 在子代理驱动开发或计划执行流程中，作为前置步骤创建独立工作区

**不适合使用的情况：**

- 简单的单文件修改，无需隔离
- 项目体积极小，切换分支成本可忽略

## 用法

调用方式：`/superpowers:using-git-worktrees`

该技能通常在以下场景中被调用：

- `superpowers:brainstorming` 的第 4 阶段（设计通过后进入实现）
- `superpowers:subagent-driven-development` 执行任务前
- `superpowers:executing-plans` 执行计划前
- 任何需要隔离工作区的场景

调用后，技能会自动宣告："I'm using the using-git-worktrees skill to set up an isolated workspace."

## 示例

### 示例 1: 基本用法 -- 创建功能分支的 worktree

```bash
# 检查是否已有 worktree 目录
ls -d .worktrees 2>/dev/null

# 如果存在，验证该目录已被 git 忽略
git check-ignore -q .worktrees 2>/dev/null

# 创建 worktree 并切换到新分支
git worktree add .worktrees/auth -b feature/auth

# 进入 worktree 目录
cd .worktrees/auth

# 安装依赖（自动检测项目类型）
npm install  # Node.js 项目

# 运行测试验证基线
npm test
```

预期输出：

```
Worktree ready at /Users/user/myproject/.worktrees/auth
Tests passing (47 tests, 0 failures)
Ready to implement auth feature
```

### 示例 2: 高级用法 -- 目录选择优先级

该技能遵循严格的目录选择优先级：

1. **检查已有目录**：优先使用 `.worktrees/`（隐藏目录），其次 `worktrees/`
2. **检查 CLAUDE.md**：查找项目是否指定了 worktree 目录偏好
3. **询问用户**：如果以上都没有，提供两个选项让用户选择

```bash
# 优先级 1: 检查已有目录
ls -d .worktrees 2>/dev/null     # 优先（隐藏）
ls -d worktrees 2>/dev/null      # 备选

# 优先级 2: 检查 CLAUDE.md 中的偏好设置
grep -i "worktree.*director" CLAUDE.md 2>/dev/null

# 优先级 3: 询问用户
# 选项 1: .worktrees/（项目本地，隐藏）
# 选项 2: ~/.config/superpowers/worktrees/<project-name>/（全局位置）
```

### 示例 3: 实际场景 -- 完整工作流

```
[检查 .worktrees/ -- 存在]
[验证已被 git 忽略 -- git check-ignore 确认]
[创建 worktree: git worktree add .worktrees/payment -b feature/payment]
[检测到 package.json, 运行 npm install]
[运行 npm test -- 全部通过]
[报告 worktree 就绪，开始功能开发]
[... 开发完成后 ...]
[使用 superpowers:finishing-a-development-branch 完成分支]
[清理 worktree: git worktree remove .worktrees/payment]
```

## 注意事项

### 安全验证（关键）

对于项目本地的 worktree 目录（`.worktrees` 或 `worktrees`），**必须验证该目录已被 `.gitignore` 忽略**，防止 worktree 内容被意外提交到仓库：

```bash
git check-ignore -q .worktrees 2>/dev/null
```

如果目录未被忽略，技能会自动将其添加到 `.gitignore` 并提交该变更，然后再继续创建 worktree。

对于全局目录（`~/.config/superpowers/worktrees/`），无需此验证，因为它完全在项目之外。

### 基线测试验证

创建 worktree 后必须运行项目测试确保基线通过。如果测试失败：

- 报告失败详情
- 询问用户是否继续或先排查问题
- **不要在测试失败的情况下默默继续**

### 自动检测项目类型

技能会根据项目文件自动检测并运行相应的依赖安装命令：

| 项目文件 | 安装命令 |
|----------|----------|
| `package.json` | `npm install` |
| `Cargo.toml` | `cargo build` |
| `requirements.txt` | `pip install -r requirements.txt` |
| `pyproject.toml` | `poetry install` |
| `go.mod` | `go mod download` |

### 常见错误

| 错误做法 | 正确做法 |
|----------|----------|
| 跳过 gitignore 验证 | 始终使用 `git check-ignore` 检查 |
| 假定目录位置 | 遵循优先级：已有目录 > CLAUDE.md > 询问用户 |
| 测试失败时继续 | 报告失败，获得明确许可后再继续 |
| 硬编码安装命令 | 根据项目文件自动检测 |

### 与其他 superpowers 技能的关系

- **被调用方**：`superpowers:brainstorming`、`superpowers:subagent-driven-development`、`superpowers:executing-plans` 都会在开始工作前调用此技能
- **配对使用**：与 `superpowers:finishing-a-development-branch` 配对 -- 后者负责在工作完成后清理 worktree
