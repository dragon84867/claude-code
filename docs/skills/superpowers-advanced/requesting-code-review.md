# 请求代码审查

> 分派代码审查子代理，在问题扩散之前及时发现和修复代码质量问题。

## 概述

该技能定义了如何以及何时请求代码审查。它通过分派专门的代码审查子代理，对你完成的工作进行独立评估。审查者获得精确构造的上下文信息（而非你的会话历史），从而保持评审的客观性和聚焦度。

核心原则：**早审查，常审查。**

通过在每个任务完成后而非最终才进行审查，可以在问题变得复杂之前就将其捕获并修复。

## 使用场景

**必须请求审查的时机：**

- 在子代理驱动开发中每个任务完成后
- 完成主要功能后
- 合并到 main 分支前

**可选但有价值的时机：**

- 遇到困难时（获取新视角）
- 重构前（建立基线检查）
- 修复复杂 bug 后

## 用法

调用方式：`/superpowers:requesting-code-review`

在完成任务、实现主要功能或准备合并前调用此技能。流程如下：

1. 获取 git SHA 信息
2. 分派代码审查子代理
3. 根据反馈采取行动

## 示例

### 示例 1: 基本用法 -- 任务完成后请求审查

```bash
# 第一步：获取 git SHA
BASE_SHA=$(git rev-parse HEAD~1)  # 或 origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

```
# 第二步：分派代码审查子代理，填充模板
WHAT_WAS_IMPLEMENTED: 验证和修复函数
PLAN_OR_REQUIREMENTS: 计划文件中的任务 2
BASE_SHA: a7981ec
HEAD_SHA: 3df7661
DESCRIPTION: 添加了 verifyIndex() 和 repairIndex()，支持 4 种问题类型
```

```
# 第三步：子代理返回审查结果
优点：架构清晰，测试真实有效
问题：
  重要：缺少进度指示器
  次要：魔法数字（100）用于报告间隔
评估：可以继续

# 第四步：根据反馈行动
[修复进度指示器问题]
[继续下一个任务]
```

### 示例 2: 高级用法 -- 处理不同严重级别的反馈

审查反馈按严重级别分类，处理策略不同：

| 严重级别 | 处理方式 |
|----------|----------|
| Critical（严重） | 立即修复，不得继续 |
| Important（重要） | 继续之前必须修复 |
| Minor（次要） | 记录下来，稍后处理 |

```
审查子代理返回：
  Critical: SQL 注入漏洞在 user.query()
  Important: 缺少输入验证
  Minor: 变量命名可以更清晰

处理顺序：
1. [立即修复 SQL 注入漏洞]
2. [添加输入验证]
3. [记录变量命名问题，后续处理]
```

### 示例 3: 实际场景 -- 在子代理驱动开发中的审查

```
[完成任务 2: 添加验证函数]

你：在继续之前请求代码审查。

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | awk '{print $1}')
HEAD_SHA=$(git rev-parse HEAD)

[分派代码审查子代理]
  WHAT_WAS_IMPLEMENTED: 对话索引的验证和修复函数
  PLAN_OR_REQUIREMENTS: docs/superpowers/plans/deployment-plan.md 中的任务 2
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
  DESCRIPTION: 添加了 verifyIndex() 和 repairIndex()，支持 4 种问题类型

[子代理返回]:
  优点：架构清晰，真实测试
  问题：
    重要：缺少进度指示器
    次要：魔法数字（100）用于报告间隔
  评估：准备继续

你：[修复进度指示器]
[继续任务 3]
```

## 注意事项

### 审查模板的关键占位符

分派审查子代理时需要填写以下信息：

- `{WHAT_WAS_IMPLEMENTED}` -- 你刚刚构建了什么
- `{PLAN_OR_REQUIREMENTS}` -- 它应该做什么
- `{BASE_SHA}` -- 起始提交
- `{HEAD_SHA}` -- 结束提交
- `{DESCRIPTION}` -- 简要摘要

### 禁止事项

- 不要因为"改动很简单"就跳过审查
- 不要忽略 Critical 级别的问题
- 不要在 Important 级别的问题未修复时继续
- 不要面对有效的技术反馈进行无意义的争辩

### 处理审查者的错误意见

如果审查者的意见有误：

- 用技术论据进行反驳
- 展示证明功能正常的代码/测试
- 请求澄清具体细节

### 在不同工作流中的集成

| 工作流 | 审查时机 |
|--------|----------|
| 子代理驱动开发 | 每个任务完成后审查 |
| 执行计划 | 每批（3 个任务）完成后审查 |
| 临时开发 | 合并前审查，遇困时审查 |

### 与其他 superpowers 技能的关系

- 与 `superpowers:receiving-code-review` 互补 -- 一个负责请求审查，一个负责接收反馈
- 在 `superpowers:subagent-driven-development` 中作为每个任务的必要步骤
- 审查模板位于 `requesting-code-review/code-reviewer.md`
