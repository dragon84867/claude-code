# 创建、编辑和验证技能文件

> 使用测试驱动开发（TDD）方法创建高质量的技能文档，确保代理能正确理解和执行。

## 概述

编写技能本质上就是**将 TDD 应用于流程文档**。你编写测试用例（带压力场景的子代理测试），观察它们失败（基线行为），编写技能文档，观察测试通过（代理遵循），然后重构（封堵漏洞）。

该技能解决了以下问题：
- 编写的技能文档看似清晰但代理无法正确执行
- 技能缺乏搜索优化导致无法被发现
- 没有经过验证就部署的技能在实际使用中频繁出问题
- 技能文档过于冗长，消耗过多 context 窗口

核心原则：**没有失败的测试就不写技能。和代码一样，先写测试，再写实现。**

## 使用场景

- 创建新的技能文件
- 编辑和改进现有技能
- 验证技能是否能被代理正确理解和执行
- 当发现某个模式/技术不是直觉上显而易见、值得记录供复用时

**不适合创建技能的情况：**

- 一次性解决方案
- 其他文档中已有详细记录的标准实践
- 项目特定的约定（应放在 CLAUDE.md 中）
- 可以用正则/验证等自动化手段强制执行的机械性约束

## 用法

调用方式：`/superpowers:writing-skills`

当需要创建新技能、编辑现有技能或验证技能是否可用时调用此技能。整个流程遵循 TDD 的 RED-GREEN-REFACTOR 循环。

## 示例

### 示例 1: 基本用法 -- 技能文件结构

技能文件必须遵循以下结构：

```
skills/
  skill-name/
    SKILL.md              # 主参考文档（必需）
    supporting-file.*     # 仅在需要时添加
```

SKILL.md 的 YAML frontmatter：

```yaml
---
name: Condition-Based-Waiting
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently
---
```

关键规则：
- `name` 只能使用字母、数字和连字符
- `description` 以 "Use when..." 开头，只描述触发条件，不描述技能的工作流程
- 整个 frontmatter 不超过 1024 字符

### 示例 2: 高级用法 -- TDD 循环创建技能

**RED 阶段 -- 编写失败的测试（基线）：**

```
[在没有技能的情况下运行压力场景]
[分派子代理处理需要遵循 TDD 的任务]

结果：子代理跳过了写测试的步骤，直接编码
合理化借口记录：
- "Too simple to test"
- "I'll test after"
- "Tests after achieve same goals"
```

**GREEN 阶段 -- 编写最小化的技能文档：**

```
[针对基线中记录的具体违规和借口编写技能]
[添加合理化借口对照表]
[添加红旗清单]

[在有技能的情况下运行相同的压力场景]
结果：子代理现在遵循 TDD 流程
```

**REFACTOR 阶段 -- 封堵漏洞：**

```
[发现新的合理化借口]
[添加明确的反驳]
[重新测试直到防弹]
```

### 示例 3: 实际场景 -- 搜索优化（CSO）

```yaml
# 错误：描述中包含工作流摘要 -- 代理可能直接按描述执行而不读取完整技能
description: Use when executing plans - dispatches subagent per task with code review between tasks

# 正确：只描述触发条件
description: Use when executing implementation plans with independent tasks in the current session
```

为什么这很重要：测试发现当 description 摘要了技能的工作流程时，Claude 可能会走"捷径"按描述执行。例如描述中说"code review between tasks"，Claude 只做了一次审查，而实际上技能的流程图要求两次审查（规格合规 + 代码质量）。

## 注意事项

### 铁律

```
没有失败的测试就不写技能
```

这适用于**新技能和对现有技能的编辑**。

- 先写技能再测试？删除重来
- 未经测试就编辑技能？同样违规
- 没有例外，不论改动多小

### 技能类型与测试方法

| 技能类型 | 示例 | 测试方法 | 成功标准 |
|----------|------|----------|----------|
| 纪律执行型 | TDD、验证流程 | 压力场景（时间 + 沉没成本 + 疲劳） | 代理在最大压力下仍遵守规则 |
| 技术指南型 | 条件等待、根因追踪 | 应用场景 + 边界情况 + 信息缺失测试 | 代理能正确应用技术 |
| 思维模式型 | 降低复杂度、信息隐藏 | 识别场景 + 应用场景 + 反例 | 代理正确识别何时/如何应用 |
| 参考资料型 | API 文档、命令参考 | 检索场景 + 应用场景 + 覆盖测试 | 代理能找到并正确使用信息 |

### Token 效率

技能文档会被加载到 context 窗口中，每个 token 都有成本：

- 常用技能：目标 < 200 词
- 其他技能：目标 < 500 词
- 将详细参数说明放到 `--help` 中引用
- 使用交叉引用避免重复内容
- 一个优秀的示例胜过多个平庸的示例

### 命名规范

- 使用主动语态，动词在前：`creating-skills` 而非 `skill-creation`
- 使用描述性名称：`condition-based-waiting` 而非 `async-test-helpers`
- 动名词（-ing）适合描述过程：`writing-skills`、`debugging-with-logs`

### 交叉引用其他技能

```markdown
# 正确：使用技能名称 + 明确的要求标记
**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development

# 错误：使用 @ 链接（会立即加载文件，消耗大量 context）
@skills/testing/test-driven-development/SKILL.md
```

### 封堵合理化借口

纪律执行型技能需要防范代理在压力下寻找漏洞：

1. **明确禁止具体的变通方式**（不只是陈述规则）
2. **添加合理化借口对照表**（每个借口配对现实回应）
3. **创建红旗清单**（方便代理自检）
4. **在描述中添加违规症状**（帮助触发技能）

### 常见跳过测试的借口

| 借口 | 现实 |
|------|------|
| "技能显然很清晰" | 对你清晰不等于对其他代理清晰 |
| "只是参考资料" | 参考资料也可能有遗漏和不清晰之处 |
| "测试是小题大做" | 未经测试的技能总是有问题 |
| "没时间测试" | 部署未经测试的技能后修复花费更多时间 |

### 与其他 superpowers 技能的关系

- **前置知识**：必须理解 `superpowers:test-driven-development` -- 该技能定义了 RED-GREEN-REFACTOR 循环的基本原理
- 创建的技能可以被其他所有 superpowers 技能引用和使用
- 技能保存位置：个人技能放在 `~/.claude/skills`（Claude Code）或 `~/.agents/skills/`（Codex）
