# ralph-loop:cancel-ralph - 取消活动的 Ralph Loop

> 检测并取消当前会话中正在运行的 Ralph Loop，清理循环状态文件。

## 概述

`ralph-loop:cancel-ralph` 用于停止一个正在运行的 Ralph Loop 循环。它通过检查 `.claude/ralph-loop.local.md` 状态文件是否存在来判断是否有活跃的循环，如果存在则读取当前迭代次数后删除该文件，从而终止循环。

Ralph Loop 运行时依赖 Stop hook 拦截退出行为并重新注入 prompt，删除状态文件后 Stop hook 不再拦截，循环自然终止。

## 所属插件

**ralph-loop** -- 实现 Ralph Wiggum 迭代开发技术的 Claude Code 插件，支持在当前会话中运行自动化迭代循环。

## 使用场景

- 需要提前终止一个正在运行的 Ralph Loop（例如发现 prompt 有误）
- 循环已运行足够多的迭代，想手动停止
- 循环似乎陷入了无效的重复，需要干预
- 切换到其他任务前需要清理活跃的循环状态

## 用法

调用方式：`/cancel-ralph`

无需传递参数。技能会自动执行以下步骤：

1. 检查 `.claude/ralph-loop.local.md` 文件是否存在
2. 如果不存在，报告「No active Ralph loop found.」
3. 如果存在，读取文件中的 `iteration:` 字段获取当前迭代次数
4. 删除状态文件
5. 报告「Cancelled Ralph loop (was at iteration N)」

## 示例

### 示例 1: 取消活跃的循环

```
/cancel-ralph
```

输出：
```
Cancelled Ralph loop (was at iteration 7)
```

表示循环在第 7 次迭代时被取消，状态文件已清理。

### 示例 2: 没有活跃的循环

```
/cancel-ralph
```

输出：
```
No active Ralph loop found.
```

当前没有正在运行的 Ralph Loop，无需操作。

### 示例 3: 在迭代失控时紧急取消

如果启动了一个没有设置 `--max-iterations` 也没有 `--completion-promise` 的循环：

```
# 之前启动了一个可能无限运行的循环
/ralph-loop "Optimize all database queries"

# 发现循环一直在重复无效操作，紧急取消
/cancel-ralph
```

输出：
```
Cancelled Ralph loop (was at iteration 23)
```

## 注意事项

- **状态文件位置**：状态文件为 `.claude/ralph-loop.local.md`，位于当前工作目录下
- **即时生效**：删除状态文件后，Stop hook 将不再拦截退出，循环在当前迭代完成后自然终止
- **不可恢复**：取消操作是不可逆的，如果需要继续之前的任务，需要重新启动一个新的 Ralph Loop
- **迭代进度保留**：虽然循环被取消，但之前各迭代对文件的修改和 Git 提交仍然保留在文件系统中
- **与 `ralph-loop:ralph-loop` 的关系**：`ralph-loop` 启动循环，`cancel-ralph` 终止循环，两者配合管理循环生命周期
