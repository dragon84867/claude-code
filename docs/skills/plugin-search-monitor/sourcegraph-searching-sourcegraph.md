# sourcegraph:searching-sourcegraph - 使用 Sourcegraph MCP 工具搜索和导航代码

> 提供 Sourcegraph 全套搜索和代码导航工具的综合使用指南，包括语义搜索、符号导航、提交历史查询等。

## 概述

`sourcegraph:searching-sourcegraph` 是 Sourcegraph 插件中最全面的技能，它提供了通过 MCP 协议访问 Sourcegraph 全部搜索和代码导航工具的详细指南。与 `sg-search`（专注搜索）和 `sg-file`（专注文件读取）不同，此技能涵盖了从代码搜索、文件浏览、符号定义跳转、引用查找到提交历史分析的完整工作流。

核心工作流程遵循「约束优先，逐步深入」的原则：先用受限的搜索条件获取初步结果，再根据结果添加约束并迭代，最后用 `read_file` 确认行为。

## 所属插件

**sourcegraph** -- Sourcegraph 代码搜索与导航插件，通过 MCP 协议提供跨仓库的代码智能能力，支持语义搜索、关键词搜索、符号导航、提交分析等功能。

## 使用场景

- 需要在多个仓库中进行复杂的代码搜索和导航
- 追踪某个符号（函数、类、接口）的定义和所有引用位置
- 分析代码变更历史，查找特定时间段或作者的提交
- 比较两个版本之间的差异
- 使用 Deep Search 功能回答复杂的跨仓库技术问题
- 发现特定贡献者在各仓库中的活动

## 用法

调用方式：`/sourcegraph:searching-sourcegraph`

此技能加载后提供以下 MCP 工具的使用指导：

### 可用工具

| 工具 | 功能 | 适用场景 |
|------|------|----------|
| `nls_search({ query })` | 语义搜索 | 自然语言探索性搜索 |
| `keyword_search({ query })` | 关键词/正则搜索 | 精确匹配 Sourcegraph 查询语法 |
| `read_file({ repo, path, ... })` | 读取文件内容 | 确认搜索结果、深入阅读代码 |
| `list_repos({ query, ... })` | 列出仓库 | 发现相关仓库 |
| `list_files({ repo, path?, ... })` | 列出文件和目录 | 浏览仓库结构 |
| `go_to_definition({ repo, path, symbol, ... })` | 跳转到定义 | 查找符号定义位置 |
| `find_references({ repo, path, symbol, ... })` | 查找引用 | 追踪符号使用位置 |
| `commit_search({ repos, ... })` | 搜索提交历史 | 按消息、作者、时间查找提交 |
| `diff_search({ pattern, ... })` | 搜索代码差异 | 查找特定代码的添加或删除 |
| `compare_revisions({ repo, base, head, ... })` | 比较版本 | 查看两个版本间的差异 |
| `get_contributor_repos({ author, ... })` | 贡献者仓库 | 查看某人参与的仓库 |
| `deepsearch({ question })` | 深度搜索 | 复杂的多步骤跨仓库问题 |
| `deepsearch_read({ identifier })` | 读取深度搜索结果 | 获取之前的 Deep Search 对话 |

## 示例

### 示例 1: 约束搜索工作流

```
/sourcegraph:searching-sourcegraph
```

典型搜索工作流：

```
1. 初始搜索（添加约束）:
   keyword_search({ query: "repo:^github\\.com/org/repo$ file:\\.go$ type:symbol handleAuth" })

2. 结果太泛，添加更多约束:
   keyword_search({ query: "repo:^github\\.com/org/repo$ file:auth/middleware\\.go$ func handleAuth" })

3. 找到目标，读取确认:
   read_file({ repo: "github.com/org/repo", path: "auth/middleware.go" })
```

### 示例 2: 符号导航

追踪一个接口的定义和所有实现：

```
1. 查找定义:
   go_to_definition({ repo: "github.com/org/repo", path: "pkg/store/store.go", symbol: "Store" })

2. 查找所有引用:
   find_references({ repo: "github.com/org/repo", path: "pkg/store/store.go", symbol: "Store" })

3. 逐一读取实现文件:
   read_file({ repo: "github.com/org/repo", path: "pkg/store/postgres/postgres.go" })
```

### 示例 3: 提交历史分析

查找某位作者在特定时间段内对认证模块的修改：

```
commit_search({
  repos: ["github.com/org/repo"],
  authors: ["alice"],
  files: ["auth/*"],
  after: "2024-01-01",
  before: "2024-06-30"
})
```

### 示例 4: Deep Search 复杂问题

```
deepsearch({ question: "How does the rate limiting system interact with the authentication middleware across all microservices?" })
```

Deep Search 会自动执行多步搜索，跨仓库收集信息并综合回答。

## 注意事项

- **需要 Sourcegraph MCP 服务**：所有工具均通过 MCP 协议调用，需确保 Sourcegraph MCP 服务已配置
- **查询语法技巧**：
  - 使用 `repo:^github\\.com/org/repo$` 精确匹配仓库（注意转义点号）
  - 使用 `file:\\.(go|ts|py)$` 按文件扩展名过滤
  - 使用 `type:symbol` 搜索定义，`type:file` 搜索文件内容
- **搜索策略**：优先使用 `nls_search` 进行探索，使用 `keyword_search` 进行精确搜索
- **迭代搜索**：从宽泛搜索开始，根据结果逐步添加 `repo:`、`file:`、`lang:` 等约束条件
- **Deep Search 使用时机**：仅在问题足够复杂、需要跨多个仓库综合分析时使用，简单搜索用 `nls_search` 或 `keyword_search` 即可
- **与其他 Sourcegraph 技能的关系**：`searching-sourcegraph` 是最全面的指南；`sg-search` 是轻量级搜索快捷方式；`sg-file` 专注于单文件读取与总结。三者按需使用，互为补充
