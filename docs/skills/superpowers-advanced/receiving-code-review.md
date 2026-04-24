# 接收代码审查反馈

> 以技术严谨的态度接收和处理代码审查反馈，验证后再实现，必要时合理反驳。

## 概述

代码审查需要的是技术评估，而非情感表演。该技能定义了接收代码审查反馈时的标准处理流程：先理解，再验证，再评估技术合理性，最后才实施。

这解决了以下常见问题：
- 表演性同意（"You're absolutely right!"）导致盲目实施错误建议
- 未经验证就直接实现反馈意见，可能破坏现有功能
- 面对外部审查者的错误建议时不敢反驳
- 部分理解就开始实现，导致错误的修改

核心原则：**验证优先于实现。提问优先于假设。技术正确性优先于社交舒适。**

## 使用场景

- 收到代码审查反馈后，准备实施建议之前
- 反馈内容不够清晰或在技术上存疑时
- 需要决定是否接受或反驳某条审查意见
- 处理来自不同来源（团队成员、外部审查者）的反馈

## 用法

调用方式：`/superpowers:receiving-code-review`

当你收到代码审查反馈，尤其是反馈看起来不够清晰或在技术上存疑时，应在实施建议之前调用此技能。该技能指导你按照以下模式处理反馈：

```
1. READ: 完整阅读反馈，不急于反应
2. UNDERSTAND: 用自己的话重述需求（或提问）
3. VERIFY: 对照代码库实际情况验证
4. EVALUATE: 对于当前代码库来说技术上是否合理？
5. RESPOND: 技术性确认或有理有据的反驳
6. IMPLEMENT: 逐项实施，每项单独测试
```

## 示例

### 示例 1: 基本用法 -- 处理正确的反馈

```
审查者："Remove legacy code"

正确做法：
"Fixed. Removed legacy fallback in auth module since minimum target is now 13+."

错误做法：
"You're absolutely right! Let me remove that..."
```

当反馈确实正确时，直接修复并简要描述改动，无需感谢或赞美。代码本身就是你对反馈的回应。

### 示例 2: 高级用法 -- 技术验证与反驳

```
审查者："Remove legacy code"

你的验证过程：
"Checking... build target is 10.15+, this API needs 13+.
Need legacy for backward compat. Current impl has wrong bundle ID -
fix it or drop pre-13 support?"
```

经过验证发现审查者的建议不适用于当前情况，用技术事实进行反驳，而非盲目服从。

### 示例 3: 实际场景 -- 处理不清晰的多项反馈

```
用户："Fix items 1-6"

你理解了第 1, 2, 3, 6 项，但第 4, 5 项不清楚。

错误做法：先实现 1, 2, 3, 6，之后再问第 4, 5 项
正确做法："I understand items 1, 2, 3, 6. Need clarification
on 4 and 5 before proceeding."
```

项目之间可能有关联，部分理解等于错误理解。必须先澄清所有不清楚的项目，再开始实施。

## 注意事项

### 禁止的回应方式

以下表达被明确禁止：

- "You're absolutely right!"（表演性同意）
- "Great point!" / "Excellent feedback!"（奉承）
- "Thanks for catching that!"（任何感谢表达）
- "Let me implement that now"（未经验证就同意实施）

正确的回应方式：

- 重述技术需求
- 提出澄清问题
- 用技术论据反驳（如果有误）
- 直接开始修复（行动胜于言辞）

### 不同来源的处理方式

**来自团队成员的反馈：**
- 信任度较高，理解后直接实施
- 仍需在范围不明确时提问
- 跳过表演性同意，直接行动

**来自外部审查者的反馈：**
- 实施前必须验证技术正确性
- 检查是否会破坏现有功能
- 了解当前实现的理由
- 审查者是否理解完整上下文

### YAGNI 检查

当审查者建议"实现更专业的方案"时：

```bash
# 搜索代码库中的实际使用情况
grep -r "endpoint_name" src/
```

如果没有代码调用该功能，则应质疑："This endpoint isn't called. Remove it (YAGNI)?"

### 实施顺序

处理多项反馈时，按以下优先级排序：

1. 阻塞性问题（功能中断、安全漏洞）
2. 简单修复（拼写错误、导入语句）
3. 复杂修复（重构、逻辑调整）
4. 逐项测试每个修复
5. 验证无回归

### 何时应该反驳

以下情况应当反驳：

- 建议会破坏现有功能
- 审查者缺乏完整上下文
- 违反 YAGNI 原则（未使用的功能）
- 对当前技术栈来说技术上不正确
- 存在遗留/兼容性原因
- 与之前的架构决策冲突

反驳方式：使用技术论据，引用可运行的测试/代码，在涉及架构问题时上报。

### GitHub 线程回复

在 GitHub 上回复行内审查评论时，应在评论线程中回复（`gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies`），而不是作为顶级 PR 评论。

### 与其他 superpowers 技能的关系

- 与 `superpowers:requesting-code-review` 互补 -- 一个负责请求审查，一个负责接收反馈
- 在 `superpowers:subagent-driven-development` 的审查环节中会用到此技能的原则
- 当反驳被证明有误时，应实事求是地纠正并继续，不要长篇辩解
