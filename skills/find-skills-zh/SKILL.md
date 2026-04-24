---
name: find-skills
description: 帮助用户发现并安装 Agent 技能。当用户询问“我该如何做 X”、“寻找关于 X 的技能”、“是否有技能可以...”或表现出扩展能力的兴趣时，应使用此技能。当用户寻找可能以安装技能形式存在的功能时，此技能非常有用。
---

# 寻找技能 (Find Skills)

此技能可帮助你从开放的 Agent 技能生态系统中发现并安装技能。

## 何时使用此技能

当用户出现以下情况时使用此技能：

- 询问“我该如何做 X”，而 X 可能是已有技能可以处理的常见任务
- 说“寻找关于 X 的技能”或“是否有关于 X 的技能”
- 询问“你能做 X 吗”，而 X 是一项专门的能力
- 表现出扩展 Agent 能力的兴趣
- 想要搜索工具、模板或工作流
- 提到希望在特定领域（设计、测试、部署等）获得帮助

## 什么是 Skills CLI？

Skills CLI (`npx skills`) 是开放 Agent 技能生态系统的包管理器。技能是模块化的软件包，通过专门的知识、工作流和工具来扩展 Agent 的能力。

**核心命令：**

- `npx skills find [query]` - 通过交互式或关键字搜索技能
- `npx skills add <package>` - 从 GitHub 或其他来源安装技能
- `npx skills check` - 检查技能更新
- `npx skills update` - 更新所有已安装的技能

**浏览技能：** https://skills.sh/

## 如何帮助用户寻找技能

### 第一步：理解用户需求

当用户寻求帮助时，请识别：

1. 领域（例如：React、测试、设计、部署）
2. 具体任务（例如：编写测试、创建动画、评审 PR）
3. 这是否是一个常见到可能有现成技能的任务

### 第二步：优先检查排行榜

在运行 CLI 搜索之前，请检查 [skills.sh 排行榜](https://skills.sh/)，看该领域是否已有知名的技能。排行榜按总安装量对技能进行排名，展示了最受欢迎且经过实战检验的选项。

例如，Web 开发领域的顶级技能包括：
- `vercel-labs/agent-skills` — React, Next.js, Web 设计（各 10 万+ 安装量）
- `anthropics/skills` — 前端设计, 文档处理（各 10 万+ 安装量）

### 第三步：搜索技能

如果排行榜没有涵盖用户的需求，请运行查找命令：

```bash
npx skills find [query]
```

例如：

- 用户询问“如何让我的 React 应用更快？” → `npx skills find react performance`
- 用户询问“你能帮我评审 PR 吗？” → `npx skills find pr review`
- 用户询问“我需要创建一个变更日志” → `npx skills find changelog`

### 第四步：推荐前验证质量

**不要仅根据搜索结果推荐技能。** 务必验证：

1. **安装量** — 优先选择安装量在 1000+ 的技能。对于安装量低于 100 的技能需保持谨慎。
2. **来源信誉** — 官方来源（`vercel-labs`, `anthropics`, `microsoft`）比未知作者更值得信任。
3. **GitHub Star 数** — 检查源仓库。Star 数少于 100 的仓库所提供的技能应持怀疑态度。

### 第五步：向用户展示选项

当你找到相关技能时，请向用户展示以下信息：

1. 技能名称及其功能
2. 安装量和来源
3. 他们可以运行的安装命令
4. 了解更多信息的 skills.sh 链接

示例回复：

```
我找到了一个可能对你有帮助的技能！"react-best-practices" 技能提供了来自 Vercel 工程团队的 React 和 Next.js 性能优化指南。
(18.5 万次安装)

安装命令：
npx skills add vercel-labs/agent-skills@react-best-practices

了解更多：https://skills.sh/vercel-labs/agent-skills/react-best-practices
```

### 第六步：提议安装

如果用户想继续，你可以帮他们安装该技能：

```bash
npx skills add <owner/repo@skill> -g -y
```

`-g` 标志表示全局安装（用户级），`-y` 跳过确认提示。

## 常见技能类别

在搜索时，可以考虑以下常见类别：

| 类别 | 示例查询 |
| --------------- | ---------------------------------------- |
| Web 开发 | react, nextjs, typescript, css, tailwind |
| 测试 | testing, jest, playwright, e2e |
| DevOps | deploy, docker, kubernetes, ci-cd |
| 文档 | docs, readme, changelog, api-docs |
| 代码质量 | review, lint, refactor, best-practices |
| 设计 | ui, ux, design-system, accessibility |
| 生产力 | workflow, automation, git |

## 高效搜索技巧

1. **使用具体关键字**：“react testing” 比单纯的 “testing” 更好
2. **尝试备选术语**：如果 “deploy” 没结果，尝试 “deployment” 或 “ci-cd”
3. **检查热门来源**：许多技能来自 `vercel-labs/agent-skills` 或 `ComposioHQ/awesome-claude-skills`

## 未找到技能时

如果没有找到相关的技能：

1. 告知用户未找到现有技能
2. 提议利用你的通用能力直接协助完成任务
3. 建议用户可以使用 `npx skills init` 创建自己的技能

示例：

```
我搜索了关于 "xyz" 的技能，但没有找到匹配项。
不过我仍可以直接帮你处理这个任务！你想让我开始吗？

如果你经常需要处理这个任务，也可以创建自己的技能：
npx skills init my-xyz-skill
```
