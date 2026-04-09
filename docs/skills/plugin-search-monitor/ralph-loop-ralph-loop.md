# ralph-loop:ralph-loop - 在当前会话启动 Ralph Loop

> 在当前 Claude Code 会话中启动一个 Ralph Loop 迭代循环，反复执行相同 prompt 直到任务完成。

## 概述

`ralph-loop:ralph-loop` 是 Ralph Loop 插件的核心技能，用于在当前会话中启动一个自动化迭代循环。启动后，Claude 会根据给定的 prompt 进行工作，当尝试退出时 Stop hook 会拦截并重新注入相同的 prompt，Claude 在每次新迭代中都能看到之前的文件修改，从而实现增量式的自动化开发。

循环的终止条件有两种：达到最大迭代次数（`--max-iterations`），或者 Claude 在输出中使用 `<promise>` 标签发出完成信号（`--completion-promise`）。如果两者都未设置，循环将无限运行直到手动取消。

## 所属插件

**ralph-loop** -- 实现 Ralph Wiggum 迭代开发技术的 Claude Code 插件。该技术由 Geoffrey Huntley 首创，核心思想是通过反复给 AI 相同的 prompt，利用文件系统中的持久化状态实现自我迭代改进。

## 使用场景

- 有明确成功标准的重构任务（如「所有测试通过」）
- 需要多次迭代才能完善的代码生成任务
- 绿地项目的初始搭建和迭代优化
- 自动化的测试修复循环（写代码 -> 运行测试 -> 看失败 -> 修复 -> 重复）
- 代码质量持续改善（lint 修复、类型错误修复等）

## 用法

调用方式：`/ralph-loop <PROMPT> [OPTIONS]`

### 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| `PROMPT` | 是 | 任务描述，每次迭代都会接收相同的 prompt |
| `--max-iterations <n>` | 否 | 最大迭代次数，达到后自动停止 |
| `--completion-promise <text>` | 否 | 完成信号文本，Claude 输出包含该文本的 `<promise>` 标签时停止 |

### 工作流程

1. 创建 `.claude/.ralph-loop.local.md` 状态文件
2. Claude 根据 prompt 开始工作，修改文件
3. Claude 尝试退出
4. Stop hook 拦截退出，重新注入相同 prompt
5. Claude 看到之前的工作成果，继续改进
6. 重复步骤 2-5，直到检测到完成信号或达到最大迭代次数

## 示例

### 示例 1: 带完成信号的迭代修复

```
/ralph-loop "Fix the token refresh logic in auth.ts. Output <promise>FIXED</promise> when all tests pass." --completion-promise "FIXED" --max-iterations 10
```

Claude 会：
- 分析 auth.ts 中的 token 刷新逻辑
- 尝试修复问题
- 运行测试
- 看到测试失败后继续修复
- 所有测试通过时输出 `<promise>FIXED</promise>`
- 循环自动终止

### 示例 2: 限制迭代次数的重构

```
/ralph-loop "Refactor the cache layer to use Redis instead of in-memory storage" --max-iterations 20
```

最多执行 20 次迭代来完成缓存层的重构，即使未完全完成也会在 20 次后停止。

### 示例 3: 测试驱动的开发循环

```
/ralph-loop "Add comprehensive unit tests for the user service. Target 90% coverage. Output <promise>TESTS COMPLETE</promise> when coverage target is met." --completion-promise "TESTS COMPLETE"
```

Claude 会反复添加测试用例并检查覆盖率，直到达到 90% 的目标。

### 示例 4: 简单任务（无选项）

```
/ralph-loop "Add tests" --max-iterations 5
```

对于简单任务建议设置 `--max-iterations` 作为安全保障，防止不必要的过度迭代。

## 注意事项

- **务必设置终止条件**：强烈建议至少设置 `--max-iterations` 或 `--completion-promise` 中的一个，否则循环将无限运行
- **Completion Promise 格式**：Claude 必须输出 `<promise>完成文本</promise>` 标签才能触发停止，Stop hook 专门检测此标签
- **状态文件**：循环状态保存在 `.claude/.ralph-loop.local.md` 中，记录当前迭代次数和 prompt
- **紧急取消**：使用 `/cancel-ralph` 可以随时终止正在运行的循环
- **文件修改持久化**：每次迭代中 Claude 对文件的修改会保留在文件系统中，取消循环不会回滚这些修改
- **适用任务类型**：最适合有明确、可验证成功标准的任务；不适合需要人工判断、设计决策或成功标准模糊的任务
- **Prompt 设计**：好的 Ralph Loop prompt 应该包含明确的任务描述和可检测的完成条件
- **与其他技能的关系**：
  - `/ralph-loop:help` -- 查看详细帮助文档
  - `/ralph-loop:cancel-ralph` -- 取消活跃循环
- **原始参考**：Ralph Wiggum 技术详见 https://ghuntley.com/ralph/
