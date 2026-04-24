# shadcn MCP 服务端

CLI 包含一个 MCP (Model Context Protocol) 服务端，允许 AI 助手从注册表中搜索、浏览、查看和安装组件。

---

## 安装与设置

```bash
shadcn mcp        # 启动 MCP 服务端 (stdio)
shadcn mcp init   # 为你的编辑器写入配置
```

编辑器配置文件路径：

| 编辑器 | 配置文件 |
|--------|------------|
| Claude Code | `.mcp.json` |
| Cursor | `.cursor/mcp.json` |
| VS Code | `.vscode/mcp.json` |
| OpenCode | `opencode.json` |
| Codex | `~/.codex/config.toml` (手动设置) |

---

## 工具 (Tools)

> **提示：** MCP 工具负责处理注册表操作（搜索、查看、安装）。对于项目配置（别名、框架、Tailwind 版本），请使用 `npx shadcn@latest info` —— 目前没有等效的 MCP 命令。

### `shadcn:get_project_registries`

从 `components.json` 中返回注册表名称。如果 `components.json` 不存在则报错。

**输入：** 无

### `shadcn:list_items_in_registries`

列出一个或多个注册表中的所有项目。

**输入：** `registries` (string[]), `limit` (number, 可选), `offset` (number, 可选)

### `shadcn:search_items_in_registries`

跨注册表进行模糊搜索。

**输入：** `registries` (string[]), `query` (string), `limit` (number, 可选), `offset` (number, 可选)

### `shadcn:view_items_in_registries`

查看项目详情，包括完整的文件内容。

**输入：** `items` (string[]) — 例如 `["@shadcn/button", "@shadcn/card"]`

### `shadcn:get_item_examples_from_registries`

查找包含源码的使用示例和演示。

**输入：** `registries` (string[]), `query` (string) — 例如 `"accordion-demo"`, `"button example"`

### `shadcn:get_add_command_for_items`

返回 CLI 安装命令。

**输入：** `items` (string[]) — 例如 `["@shadcn/button"]`

### `shadcn:get_audit_checklist`

返回用于验证组件的检查清单（导入、依赖、Lint、TypeScript）。

**输入：** 无

---

## 配置注册表

注册表在 `components.json` 中设置。`@shadcn` 注册表始终内置。

```json
{
  "registries": {
    "@acme": "https://acme.com/r/{name}.json",
    "@private": {
      "url": "https://private.com/r/{name}.json",
      "headers": { "Authorization": "Bearer ${MY_TOKEN}" }
    }
  }
}
```

- 名称必须以 `@` 开头。
- URL 必须包含 `{name}` 占位符。
- `${VAR}` 引用会从环境变量中解析。

社区注册表索引：`https://ui.shadcn.com/r/registries.json`
