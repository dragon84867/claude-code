# sourcegraph:sg-search - 使用自然语言或关键词搜索 Sourcegraph

> 通过自然语言或 Sourcegraph 查询语法在代码库中搜索，并总结最相关的匹配结果。

## 概述

`sourcegraph:sg-search` 技能提供了一个便捷的搜索入口，用于在 Sourcegraph 索引的代码库中执行搜索。技能会根据输入内容智能选择搜索方式：如果输入是自然语言描述，使用 `nls_search`（语义搜索）；如果输入看起来像 Sourcegraph 查询语法或正则表达式，使用 `keyword_search`（关键词搜索）。

搜索完成后，技能会自动总结最相关的匹配结果（包括所在仓库和文件路径），并在结果较泛时建议 1-3 个更精确的后续查询，帮助用户逐步缩小搜索范围。

## 所属插件

**sourcegraph** -- Sourcegraph 代码搜索与导航插件，通过 MCP 协议为 Claude Code 提供跨仓库的代码搜索、文件读取和符号导航能力。

## 使用场景

- 在不熟悉的代码库中寻找特定功能的实现
- 搜索跨多个仓库的代码模式或 API 使用方式
- 查找特定错误消息或日志字符串的来源
- 探索某个库或框架在组织内的使用情况
- 使用自然语言描述想要查找的代码逻辑

## 用法

调用方式：`/sourcegraph:sg-search <query>`

### 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| `query` | 是 | 搜索查询，可以是自然语言描述或 Sourcegraph 查询语法 |

### 搜索策略

- **自然语言查询** -- 技能自动调用 `nls_search` 进行语义搜索，适合探索性查找
- **Sourcegraph 语法/正则** -- 技能自动调用 `keyword_search` 进行精确搜索，适合已知模式的查找

## 示例

### 示例 1: 自然语言搜索

```
/sourcegraph:sg-search how does the authentication middleware validate JWT tokens
```

技能使用语义搜索找到与 JWT 验证逻辑相关的代码文件，并总结：
- 最相关的匹配结果及其所在仓库和文件路径
- 各个匹配的简要功能说明
- 建议的精确化查询（如 `repo:^github\.com/org/auth-service$ file:middleware`）

### 示例 2: Sourcegraph 查询语法搜索

```
/sourcegraph:sg-search repo:^github\.com/org/api$ lang:go func.*HandleRequest
```

使用关键词搜索精确匹配 Go 语言中的 `HandleRequest` 相关函数定义，返回具体的仓库、文件和行号信息。

### 示例 3: 搜索错误消息来源

```
/sourcegraph:sg-search "connection pool exhausted" lang:java
```

在所有 Java 代码中搜索包含此错误消息的位置，帮助定位错误的产生来源和处理逻辑。

## 注意事项

- **需要 Sourcegraph MCP 服务**：此技能依赖 Sourcegraph MCP 工具，需确保已配置并连接到可用的 Sourcegraph 实例
- **搜索范围**：搜索范围取决于 Sourcegraph 实例中索引的仓库和当前用户的访问权限
- **查询优化**：初次搜索结果较泛时，技能会建议添加约束条件（如 `repo:`、`file:`、`lang:`、`type:` 等过滤器）来缩小范围
- **语义搜索 vs 关键词搜索**：语义搜索适合「我想找做 X 事情的代码」，关键词搜索适合「我要找包含具体字符串 Y 的代码」
- **与 `sourcegraph:sg-file` 的关系**：先用 `sg-search` 找到目标文件，再用 `sg-file` 深入阅读文件内容并获取结构化总结
- **与 `sourcegraph:searching-sourcegraph` 的关系**：`sg-search` 是一个轻量级的搜索入口，`searching-sourcegraph` 提供更全面的搜索和导航工具链
