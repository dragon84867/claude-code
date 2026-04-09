# 完成开发分支

> 在开发工作完成后，引导选择合并、创建 PR、保留或丢弃分支，并处理 worktree 清理。

## 概述

当功能开发、bug 修复或计划执行完成后，需要决定如何处理当前的开发分支。该技能提供了一个结构化的流程：先验证测试通过，然后提供四个明确的选项供用户选择，最后执行相应的操作并清理 worktree。

这解决了以下问题：
- 开发完成后不知道下一步该做什么
- 忘记验证测试就合并代码
- 忘记清理 worktree 导致磁盘空间浪费
- 意外删除有价值的工作

核心原则：**验证测试 -> 提供选项 -> 执行选择 -> 清理资源。**

## 使用场景

- 所有实现任务完成后
- 测试全部通过，准备集成工作成果
- 在子代理驱动开发的最后阶段
- 在计划执行完成后

## 用法

调用方式：`/superpowers:finishing-a-development-branch`

当实现工作完成且测试通过时调用此技能。技能会自动宣告："I'm using the finishing-a-development-branch skill to complete this work."

流程分为 5 步：验证测试 -> 确定基础分支 -> 提供选项 -> 执行选择 -> 清理 worktree。

## 示例

### 示例 1: 基本用法 -- 本地合并

```
[步骤 1: 验证测试]
npm test
# 47 tests passing, 0 failures

[步骤 2: 确定基础分支]
git merge-base HEAD main  # 确认从 main 分支分出

[步骤 3: 提供选项]
Implementation complete. What would you like to do?

1. Merge back to main locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?

[用户选择 1]

[步骤 4: 执行合并]
git checkout main
git pull
git merge feature/auth
npm test  # 验证合并后测试通过
git branch -d feature/auth

[步骤 5: 清理 worktree]
git worktree remove .worktrees/auth
```

### 示例 2: 高级用法 -- 推送并创建 PR

```
[测试验证通过后，用户选择选项 2]

git push -u origin feature/payment

gh pr create --title "Add payment processing" --body "$(cat <<'EOF'
## Summary
- Implemented Stripe payment integration
- Added webhook handling for payment events
- Added comprehensive test coverage

## Test Plan
- [ ] Verify payment flow in staging
- [ ] Test webhook retry logic
EOF
)"

# 报告 PR URL
# worktree 保留（用户可能还需要根据 PR 反馈修改）
```

### 示例 3: 实际场景 -- 丢弃工作（带安全确认）

```
[用户选择选项 4: 丢弃工作]

This will permanently delete:
- Branch feature/experiment
- All commits: a1b2c3d, e4f5g6h, i7j8k9l
- Worktree at /Users/user/myproject/.worktrees/experiment

Type 'discard' to confirm.

[用户输入 'discard']

git checkout main
git branch -D feature/experiment
git worktree remove .worktrees/experiment
```

## 注意事项

### 四个选项的行为对照

| 选项 | 合并 | 推送 | 保留 Worktree | 清理分支 |
|------|------|------|--------------|----------|
| 1. 本地合并 | 是 | 否 | 否 | 是（正常删除） |
| 2. 创建 PR | 否 | 是 | 是 | 否 |
| 3. 保持现状 | 否 | 否 | 是 | 否 |
| 4. 丢弃工作 | 否 | 否 | 否 | 是（强制删除） |

### 关键规则

- **测试失败时绝不提供选项** -- 必须先修复测试才能继续
- **合并后必须再次验证测试** -- 确保合并结果也能通过
- **丢弃操作需要用户输入 'discard' 确认** -- 防止意外删除
- **只在选项 1 和 4 时清理 worktree** -- 选项 2 和 3 需要保留工作区

### 常见错误

| 错误做法 | 正确做法 |
|----------|----------|
| 跳过测试验证 | 始终在提供选项前验证测试通过 |
| 开放式提问 "What should I do next?" | 提供精确的 4 个结构化选项 |
| 自动清理所有 worktree | 仅在选项 1 和 4 时清理 |
| 不确认就删除工作 | 选项 4 必须要求输入 'discard' 确认 |
| 未经请求就 force-push | 绝不在没有明确请求的情况下 force-push |

### 与其他 superpowers 技能的关系

- **被调用方**：`superpowers:subagent-driven-development`（所有任务完成后）和 `superpowers:executing-plans`（所有批次完成后）
- **配对使用**：与 `superpowers:using-git-worktrees` 配对 -- 后者创建 worktree，本技能负责清理
