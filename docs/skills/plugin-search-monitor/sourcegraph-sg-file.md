# sourcegraph:sg-file - 从 Sourcegraph 读取文件并总结

> 通过 Sourcegraph 读取远程代码仓库中的指定文件，并自动生成内容摘要。

## 概述

`sourcegraph:sg-file` 技能利用 Sourcegraph MCP 工具的 `read_file` 功能，从 Sourcegraph 实例中获取指定代码仓库中的文件内容。读取文件后，技能会自动完成三项工作：总结文件功能、标注关键导出符号或入口点、推荐应该接下来阅读的相关文件。

该技能解决的问题是：当你需要快速了解一个远程代码仓库中某个文件的作用时，无需克隆整个仓库或在浏览器中打开 Sourcegraph 网页，直接在 Claude Code 中即可完成文件阅读和理解。

## 所属插件

**sourcegraph** -- Sourcegraph 代码搜索与导航插件，提供对 Sourcegraph 实例的搜索、文件读取、符号导航等功能，通过 MCP（Model Context Protocol）与 Claude Code 集成。

## 使用场景

- 需要快速了解远程仓库中某个文件的功能和结构
- 代码审查时需要查看依赖的上游代码
- 在跨仓库调试时需要阅读其他服务的源码
- 探索不熟悉的代码库，快速建立对特定文件的理解
- 需要了解某个模块的导出 API 和入口点

## 用法

调用方式：`/sourcegraph:sg-file <repo> [revision] <path>`

### 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| `repo` | 是 | Sourcegraph 上的仓库标识，如 `github.com/org/repo` |
| `revision` | 否 | 代码版本（分支名、tag 或 commit hash），不填则使用默认分支 |
| `path` | 是 | 文件在仓库中的路径 |

### 输入格式

技能支持两种输入格式：

- `repo path` -- 使用默认版本读取文件
- `repo revision path` -- 指定版本读取文件

## 示例

### 示例 1: 读取默认分支的文件

```
/sourcegraph:sg-file github.com/gorilla/mux mux.go
```

技能将从 Sourcegraph 读取 gorilla/mux 仓库的 `mux.go` 文件，并输出：
- 文件功能摘要（如「这是 gorilla/mux 路由器的核心实现文件」）
- 关键导出符号（如 `Router`、`Route`、`NewRouter()`）
- 推荐阅读的相关文件（如 `route.go`、`middleware.go`）

### 示例 2: 指定分支读取文件

```
/sourcegraph:sg-file github.com/prometheus/prometheus v2.45.0 cmd/prometheus/main.go
```

读取 Prometheus 项目 v2.45.0 版本的入口文件，了解程序启动流程和主要依赖。

### 示例 3: 探索项目结构

```
/sourcegraph:sg-file github.com/anthropics/anthropic-sdk-python src/anthropic/client.py
```

快速了解 Anthropic Python SDK 的客户端实现，包括导出的类和方法，以及建议下一步应该阅读哪些文件以深入理解 SDK 架构。

## 注意事项

- **需要 Sourcegraph MCP 服务**：此技能依赖 Sourcegraph MCP 工具，需确保已配置并连接到 Sourcegraph 实例
- **仓库访问权限**：只能读取当前 Sourcegraph 账户有权访问的仓库
- **文件路径准确性**：需提供文件的完整相对路径，路径错误会导致读取失败
- **大文件处理**：对于非常大的文件，可以配合 `read_file` 的 `startLine` 和 `endLine` 参数只读取部分内容
- **与 `sourcegraph:sg-search` 的关系**：通常先用 `sg-search` 搜索定位目标文件，再用 `sg-file` 深入阅读具体文件内容
- **与 `sourcegraph:searching-sourcegraph` 的关系**：`searching-sourcegraph` 是更底层的综合指南，`sg-file` 专注于文件读取与总结这一特定任务
