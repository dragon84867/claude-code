# ralph-loop:help - 解释 Ralph Loop 插件及可用命令

> 展示 Ralph Loop 插件的完整说明，包括核心概念、可用命令和使用指南。

## 概述

`ralph-loop:help` 是 Ralph Loop 插件的帮助技能，用于向用户解释 Ralph Loop 的工作原理、核心概念和所有可用命令。Ralph Loop 实现了 Geoffrey Huntley 首创的「Ralph Wiggum 技术」-- 一种基于持续 AI 循环的迭代开发方法论。

核心机制是将同一个 prompt 反复喂给 Claude，每次迭代中 Claude 都能看到自己之前在文件和 Git 历史中留下的工作成果，从而实现增量式改进直到任务完成。这种「自我参照」不是将输出作为输入回传，而是通过文件系统中的持久化状态实现的。

## 所属插件

**ralph-loop** -- 实现 Ralph Wiggum 迭代开发技术的 Claude Code 插件，提供在当前会话中启动、管理和取消 Ralph 循环的能力。

## 使用场景

- 第一次接触 Ralph Loop，想了解它是什么以及如何使用
- 需要查看 Ralph Loop 插件提供的所有可用命令
- 想了解 Completion Promise（完成承诺）机制的工作原理
- 需要评估某个任务是否适合使用 Ralph Loop

## 用法

调用方式：`/ralph-loop:help`

无需传递参数。技能会输出以下内容：

1. **什么是 Ralph Loop** -- 核心概念和工作原理
2. **可用命令** -- `/ralph-loop` 和 `/cancel-ralph` 的详细用法
3. **关键概念** -- Completion Promise、自我参照机制的解释
4. **使用示例** -- 实际场景中的用法演示
5. **适用性指南** -- 何时该用、何时不该用 Ralph Loop

## 示例

### 示例 1: 查看帮助信息

```
/ralph-loop:help
```

输出 Ralph Loop 的完整说明文档，包括：

- 核心循环原理：
  ```
  while :; do
    cat PROMPT.md | claude-code --continue
  done
  ```
- 每次迭代的流程：接收 prompt -> 修改文件 -> 尝试退出 -> Stop hook 拦截 -> 再次接收相同 prompt -> 看到之前的工作 -> 继续改进

### 示例 2: 了解可用命令

帮助信息中会列出两个可用命令：

- `/ralph-loop <PROMPT> [OPTIONS]` -- 启动 Ralph 循环
  - `--max-iterations <n>` -- 最大迭代次数
  - `--completion-promise <text>` -- 完成信号文本
- `/cancel-ralph` -- 取消当前活跃的 Ralph 循环

### 示例 3: 判断是否适合使用

帮助信息中的适用性指南：

**适合使用的场景：**
- 有明确成功标准的定义良好的任务
- 需要反复迭代和自我修正的任务
- 绿地项目开发

**不适合使用的场景：**
- 需要人工判断或设计决策的任务
- 一次性操作
- 成功标准不明确的任务
- 生产环境问题调试

## 注意事项

- **纯信息技能**：此技能仅展示帮助文档，不执行任何操作
- **前置知识**：了解 Ralph Loop 前建议先阅读 Geoffrey Huntley 的原始文章：https://ghuntley.com/ralph/
- **与其他技能的关系**：
  - `ralph-loop:ralph-loop` -- 实际启动 Ralph 循环
  - `ralph-loop:cancel-ralph` -- 取消活跃的 Ralph 循环
  - `ralph-loop:help` -- 本技能，提供帮助文档
- **Completion Promise 机制**：Ralph Loop 使用 `<promise>` 标签来检测任务完成信号，没有此标签（或 `--max-iterations` 限制），循环会无限运行
