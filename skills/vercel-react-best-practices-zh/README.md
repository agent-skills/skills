# React 最佳实践

这是一个结构化的仓库，旨在创建和维护专门为 AI 助手和大语言模型 (LLMs) 优化的 React 最佳实践指南。

## 目录结构

- `rules/` - 独立的规则文件 (每条规则一个文件)
  - `_sections.md` - 章节元数据 (标题、影响力、描述)
  - `_template.md` - 创建新规则的模板
  - `area-description.md` - 具体的规则文件
- `src/` - 构建脚本和工具类
- `metadata.json` - 文档元数据 (版本、组织、摘要)
- __`AGENTS.md`__ - 编译后的输出文件 (自动生成)
- __`test-cases.json`__ - 用于 LLM 评估的测试用例 (自动生成)

## 快速开始

1. 安装依赖：
   ```bash
   pnpm install
   ```

2. 从规则文件构建 AGENTS.md：
   ```bash
   pnpm build
   ```

3. 验证规则文件：
   ```bash
   pnpm validate
   ```

4. 提取测试用例：
   ```bash
   pnpm extract-tests
   ```

## 创建新规则

1. 将 `rules/_template.md` 复制为 `rules/area-description.md`
2. 选择合适的领域前缀：
   - `async-` 用于“消除瀑布流” (第 1 节)
   - `bundle-` 用于“包体积优化” (第 2 节)
   - `server-` 用于“服务端性能” (第 3 节)
   - `client-` 用于“客户端数据获取” (第 4 节)
   - `rerender-` 用于“重渲染优化” (第 5 节)
   - `rendering-` 用于“渲染性能” (第 6 节)
   - `js-` 用于“JavaScript 性能” (第 7 节)
   - `advanced-` 用于“高级模式” (第 8 节)
3. 填写 Frontmatter (YAML 元数据) 和内容
4. 确保包含清晰的示例及解释
5. 运行 `pnpm build` 以重新生成 AGENTS.md 和 test-cases.json

## 规则文件结构

每个规则文件应遵循以下结构：

```markdown
---
title: 规则标题
impact: MEDIUM
impactDescription: 可选的描述
tags: tag1, tag2, tag3
---

## 规则标题

对该规则及其重要性的简要说明。

**错误写法 (描述错误之处):**

```typescript
// 错误代码示例
```

**正确写法 (描述正确之处):**

```typescript
// 正确代码示例
```

示例后的可选说明文字。

参考资料：[链接](https://example.com)

## 文件命名规范

- 以 `_` 开头的文件是特殊的（不参与构建）
- 规则文件：`area-description.md` (例如 `async-parallel.md`)
- 章节 (Section) 会根据文件名前缀自动推断
- 在每个章节内，规则按标题字母顺序排序
- ID (如 1.1, 1.2) 在构建过程中自动生成

## 影响力级别 (Impact Levels)

- `CRITICAL` - 最高优先级，显著的性能提升
- `HIGH` - 重要的性能改进
- `MEDIUM-HIGH` - 中高水平的提升
- `MEDIUM` - 中等程度的性能改进
- `LOW-MEDIUM` - 中低水平的提升
- `LOW` - 增量改进

## 脚本命令

- `pnpm build` - 将规则编译为 AGENTS.md
- `pnpm validate` - 验证所有规则文件
- `pnpm extract-tests` - 提取用于 LLM 评估的测试用例
- `pnpm dev` - 构建并验证

## 贡献指南

添加或修改规则时：

1. 为你的章节使用正确的文件名前缀
2. 遵循 `_template.md` 结构
3. 包含清晰的错误/正确示例及解释
4. 添加合适的标签 (Tags)
5. 运行 `pnpm build` 以重新生成 AGENTS.md 和 test-cases.json
6. 规则会自动按标题排序 —— 无需手动维护编号！

## 鸣谢

最初由 [@shuding](https://x.com/shuding) 在 [Vercel](https://vercel.com) 创建。
