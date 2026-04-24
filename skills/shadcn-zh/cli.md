# shadcn CLI 参考指南

配置信息从 `components.json` 中读取。

> **重要：** 始终使用项目的包运行器执行命令：`npx shadcn@latest`、`pnpm dlx shadcn@latest` 或 `bunx --bun shadcn@latest`。请检查项目上下文中的 `packageManager` 以选择正确的运行器。以下示例均使用 `npx shadcn@latest`，但在实际操作中请替换为项目对应的运行器。

> **重要：** 仅使用下方列出的参数（Flags）。不要自行发明或猜测参数 —— 如果某参数未在此列出，则表示它不存在。CLI 会通过项目的 lockfile 自动检测包管理器，不存在 `--package-manager` 参数。

## 目录

- 命令：init, apply, add (dry-run, 智能合并), search, view, docs, info, build
- 模板：next, vite, start, react-router, astro
- 预设 (Presets)：命名预设、代码预设、URL 格式及字段
- 切换预设

---

## 命令

### `init` — 初始化或创建项目

```bash
npx shadcn@latest init [components...] [options]
```

在现有项目中初始化 shadcn/ui，或创建一个新项目（当提供 `--name` 时）。可选在同一步骤中安装组件。

| 参数 (Flag)              | 缩写  | 描述                                                       | 默认值 |
| ----------------------- | ----- | --------------------------------------------------------- | ------- |
| `--template <template>` | `-t`  | 模板 (next, start, vite, next-monorepo, react-router)     | —       |
| `--preset [name]`       | `-p`  | 预设配置 (名称、代码或 URL)                                 | —       |
| `--yes`                 | `-y`  | 跳过确认提示                                               | `true`  |
| `--defaults`            | `-d`  | 使用默认值 (`--template=next --preset=base-nova`)         | `false` |
| `--force`               | `-f`  | 强制覆盖现有配置                                           | `false` |
| `--cwd <cwd>`           | `-c`  | 工作目录                                                   | 当前目录 |
| `--name <name>`         | `-n`  | 新项目的名称                                               | —       |
| `--silent`              | `-s`  | 静默输出                                                   | `false` |
| `--rtl`                 |       | 启用 RTL 支持                                              | —       |
| `--reinstall`           |       | 重新安装现有的 UI 组件                                      | `false` |
| `--monorepo`            |       | 构建 monorepo 项目                                         | —       |
| `--no-monorepo`         |       | 跳过 monorepo 提示                                         | —       |

`npx shadcn@latest create` 是 `npx shadcn@latest init` 的别名。

### `apply` — 向现有项目应用预设

```bash
npx shadcn@latest apply [preset] [options]
```

将预设应用到现有项目，覆盖由预设驱动的配置、字体、CSS 变量以及检测到的 UI 组件。

| 参数 (Flag)          | 缩写  | 描述                        | 默认值 |
| ------------------- | ----- | --------------------------- | ------- |
| `--preset <preset>` | —     | 预设配置 (名称、代码或 URL)   | —       |
| `--yes`             | `-y`  | 跳过确认提示                 | `false` |
| `--cwd <cwd>`       | `-c`  | 工作目录                     | 当前目录 |
| `--silent`          | `-s`  | 静默输出                     | `false` |

`[preset]` 是 `--preset <preset>` 的简写。如果两者都提供，它们必须一致。
如果没有提供预设，CLI 会提议在 `ui.shadcn.com/create` 上打开自定义预设构建器。

### `add` — 添加组件

> **重要：** 若要对比本地组件与上游组件或预览更改，务必使用 `npx shadcn@latest add <component> --dry-run`、`--diff` 或 `--view`。切勿手动从 GitHub 或其他来源获取原始文件。CLI 会自动处理注册表解析、文件路径和 CSS 差异对比。

```bash
npx shadcn@latest add [components...] [options]
```

支持组件名称、带注册表前缀的名称 (`@magicui/shimmer-button`)、URL 或本地路径。

| 参数 (Flag)      | 缩写  | 描述                                                                                                   | 默认值 |
| --------------- | ----- | ------------------------------------------------------------------------------------------------------ | ------- |
| `--yes`         | `-y`  | 跳过确认提示                                                                                            | `false` |
| `--overwrite`   | `-o`  | 覆盖现有文件                                                                                            | `false` |
| `--cwd <cwd>`   | `-c`  | 工作目录                                                                                                | 当前目录 |
| `--all`         | `-a`  | 添加所有可用组件                                                                                        | `false` |
| `--path <path>` | `-p`  | 组件的目标路径                                                                                          | —       |
| `--silent`      | `-s`  | 静默输出                                                                                                | `false` |
| `--dry-run`     |       | 在不写入文件的情况下预览所有更改                                                                          | `false` |
| `--diff [path]` |       | 显示差异。如果不指定路径，显示前 5 个文件。如果指定路径，仅显示该文件（隐含 `--dry-run`）                  | —       |
| `--view [path]` |       | 显示文件内容。如果不指定路径，显示前 5 个文件。如果指定路径，仅显示该文件（隐含 `--dry-run`）              | —       |

#### Dry-Run 模式 (预览模式)

使用 `--dry-run` 预览 `add` 将执行的操作而不写入任何文件。`--diff` 和 `--view` 都会隐含启用 `--dry-run`。

```bash
# 预览所有更改。
npx shadcn@latest add button --dry-run

# 显示所有文件的差异 (前 5 个)。
npx shadcn@latest add button --diff

# 显示特定文件的差异。
npx shadcn@latest add button --diff button.tsx

# 显示所有文件的内容 (前 5 个)。
npx shadcn@latest add button --view

# 显示特定文件的完整内容。
npx shadcn@latest add button --view button.tsx

# 同样适用于 URL。
npx shadcn@latest add https://api.npoint.io/abc123 --dry-run

# CSS 差异。
npx shadcn@latest add button --diff globals.css
```

**何时使用 dry-run：**

- 当用户询问“这将添加哪些文件？”或“这将更改什么？”时 —— 使用 `--dry-run`。
- 在覆盖现有组件之前 —— 使用 `--diff` 先预览更改。
- 当用户只想查看组件源码而不安装时 —— 使用 `--view`。
- 检查 `globals.css` 将会发生哪些 CSS 更改时 —— 使用 `--diff globals.css`。
- 当用户要求在安装前审查或审计第三方注册表代码时 —— 使用 `--view` 检查源码。

> **`npx shadcn@latest add --dry-run` 对比 `npx shadcn@latest view`：** 当用户想要预览对项目的更改时，优先使用 `npx shadcn@latest add --dry-run/--diff/--view` 而非 `npx shadcn@latest view`。`npx shadcn@latest view` 仅显示原始注册表元数据。`npx shadcn@latest add --dry-run` 则显示在用户项目中具体会发生的情况：解析后的文件路径、与现有文件的差异对比以及 CSS 更新。仅在用户想要在没有项目上下文的情况下浏览注册表信息时才使用 `npx shadcn@latest view`。

#### 从上游智能合并 (Smart Merge)

完整的流程请参阅 [SKILL.md 中的更新组件](./SKILL.md#updating-components)。

### `search` — 搜索注册表

```bash
npx shadcn@latest search <registries...> [options]
```

在注册表中进行模糊搜索。别名为 `npx shadcn@latest list`。如果不带 `-q`，则列出所有项目。

| 参数 (Flag)          | 缩写  | 描述                  | 默认值 |
| ------------------- | ----- | --------------------- | ------- |
| `--query <query>`   | `-q`  | 搜索查询词             | —       |
| `--limit <number>`  | `-l`  | 每个注册表的最大项目数  | `100`   |
| `--offset <number>` | `-o`  | 跳过的项目数           | `0`     |
| `--cwd <cwd>`       | `-c`  | 工作目录               | 当前目录 |

### `view` — 查看项目详情

```bash
npx shadcn@latest view <items...> [options]
```

显示项目信息，包括文件内容。示例：`npx shadcn@latest view @shadcn/button`。

### `docs` — 获取组件文档 URL

```bash
npx shadcn@latest docs <components...> [options]
```

输出组件文档、示例和 API 参考的解析后 URL。支持一个或多个组件名称。获取这些 URL 以获取实际内容。

`npx shadcn@latest docs input button` 的示例输出：

```
base  radix

input
  docs      https://ui.shadcn.com/docs/components/radix/input
  examples  https://raw.githubusercontent.com/.../examples/input-example.tsx

button
  docs      https://ui.shadcn.com/docs/components/radix/button
  examples  https://raw.githubusercontent.com/.../examples/button-example.tsx
```

某些组件包含指向底层库的 `api` 链接（例如 command 组件对应的 `cmdk`）。

### `diff` — 检查更新

不要使用此命令。请改用 `npx shadcn@latest add --diff`。

### `info` — 项目信息

```bash
npx shadcn@latest info [options]
```

显示项目信息和 `components.json` 配置。首先运行此命令以发现项目的框架、别名、Tailwind 版本和解析后的路径。

| 参数 (Flag)    | 缩写  | 描述      | 默认值 |
| ------------- | ----- | --------- | ------- |
| `--cwd <cwd>` | `-c`  | 工作目录   | 当前目录 |

**项目信息 (Project Info) 字段：**

| 字段                 | 类型      | 含义                                                            |
| -------------------- | --------- | -------------------------------------------------------------- |
| `framework`          | `string`  | 检测到的框架 (`next`, `vite`, `react-router`, `start` 等)       |
| `frameworkVersion`   | `string`  | 框架版本 (例如 `15.2.4`)                                        |
| `isSrcDir`           | `boolean` | 项目是否使用 `src/` 目录                                        |
| `isRSC`              | `boolean` | 是否启用了 React Server Components (RSC)                        |
| `isTsx`              | `boolean` | 项目是否使用 TypeScript                                         |
| `tailwindVersion`    | `string`  | `"v3"` 或 `"v4"`                                               |
| `tailwindConfigFile` | `string`  | Tailwind 配置文件路径                                           |
| `tailwindCssFile`    | `string`  | 全局 CSS 文件路径                                               |
| `aliasPrefix`        | `string`  | 导入别名前缀 (例如 `@`, `~`, `@/`)                              |
| `packageManager`     | `string`  | 检测到的包管理器 (`npm`, `pnpm`, `yarn`, `bun`)                 |

**Components.json 字段：**

| 字段                 | 类型      | 含义                                                                                     |
| -------------------- | --------- | ---------------------------------------------------------------------------------------- |
| `base`               | `string`  | 基础库 (`radix` 或 `base`) —— 决定组件 API 和可用属性                                      |
| `style`              | `string`  | 视觉样式 (例如 `nova`, `vega`)                                                            |
| `rsc`                | `boolean` | 配置中的 RSC 标志                                                                        |
| `tsx`                | `boolean` | TypeScript 标志                                                                          |
| `tailwind.config`    | `string`  | Tailwind 配置路径                                                                        |
| `tailwind.css`       | `string`  | 全局 CSS 路径 —— 自定义 CSS 变量存放在此                                                   |
| `iconLibrary`        | `string`  | 图标库 —— 决定图标导入包 (例如 `lucide-react`, `@tabler/icons-react`)                       |
| `aliases.components` | `string`  | 组件导入别名 (例如 `@/components`)                                                        |
| `aliases.utils`      | `string`  | 工具类导入别名 (例如 `@/lib/utils`)                                                       |
| `aliases.ui`         | `string`  | UI 组件别名 (例如 `@/components/ui`)                                                      |
| `aliases.lib`        | `string`  | 库别名 (例如 `@/lib`)                                                                    |
| `aliases.hooks`      | `string`  | Hook 别名 (例如 `@/hooks`)                                                               |
| `resolvedPaths`      | `object`  | 每个别名对应的绝对文件系统路径                                                             |
| `registries`         | `object`  | 配置的自定义注册表                                                                       |

**链接 (Links) 字段：**

`info` 输出包含一个 **Links** 部分，其中包含组件文档、源码和示例的模板化 URL。若要获取解析后的 URL，请改用 `npx shadcn@latest docs <component>`。

### `build` — 构建自定义注册表

```bash
npx shadcn@latest build [registry] [options]
```

将 `registry.json` 构建为单独的 JSON 文件以便分发。默认输入：`./registry.json`，默认输出：`./public/r`。

| 参数 (Flag)        | 缩写  | 描述      | 默认值      |
| ----------------- | ----- | --------- | ------------ |
| `--output <path>` | `-o`  | 输出目录   | `./public/r` |
| `--cwd <cwd>`     | `-c`  | 工作目录   | 当前目录     |

---

## 模板 (Templates)

| 值              | 框架          | Monorepo 支持 |
| -------------- | ------------- | ------------- |
| `next`         | Next.js       | 是            |
| `vite`         | Vite          | 是            |
| `start`        | TanStack Start| 是            |
| `react-router` | React Router  | 是            |
| `astro`        | Astro         | 是            |
| `laravel`      | Laravel       | 否            |

所有模板都支持通过 `--monorepo` 参数构建 monorepo。传入该参数后，CLI 将使用 monorepo 特有的模板目录（例如 `next-monorepo`, `vite-monorepo`）。当既未传入 `--monorepo` 也未传入 `--no-monorepo` 时，CLI 将进行交互式提示。Laravel 不支持 monorepo 构建。

---

## 预设 (Presets)

通过 `--preset` 指定预设的三种方式：

1. **命名 (Named):** `--preset nova` 或 `--preset lyra`
2. **代码 (Code):** `--preset a2r6bw` (版本前缀的 base62 字符串，例如 `a2r6bw` 或 `b0`)
3. **URL:** `--preset "https://ui.shadcn.com/init?base=radix&style=nova&..."`

> **重要：** 切勿尝试手动解码、获取或解析预设代码。预设代码是不透明的 —— 请直接将其传递给 `npx shadcn@latest init --preset <code>`，由 CLI 处理解析。
> 当覆盖现有项目的预设时，请使用 `npx shadcn@latest apply --preset <code>`。

## 切换预设

首先询问用户：是 **覆盖 (overwrite)**、**合并 (merge)** 还是 **跳过 (skip)** 现有组件？

- **覆盖 / 重新安装 (Overwrite / Re-install)** → `npx shadcn@latest apply --preset <code>`。使用新预设样式覆盖所有检测到的组件文件。当用户未自定义组件时使用。
- **合并 (Merge)** → `npx shadcn@latest init --preset <code> --force --no-reinstall`，然后运行 `npx shadcn@latest info` 获取已安装组件列表，并使用 [智能合并流程](./SKILL.md#updating-components) 逐一更新它们，同时保留本地更改。当用户已自定义组件时使用。
- **跳过 (Skip)** → `npx shadcn@latest init --preset <code> --force --no-reinstall`。仅更新配置和 CSS 变量，保持现有组件不变。

务必在用户项目目录下运行预设命令。`apply` 仅在包含 `components.json` 文件的现有项目中有效。CLI 会自动保留 `components.json` 中的当前基础库设置 (`base` 或 `radix`)。如果必须使用临时目录（例如进行 `--dry-run` 对比），请显式传入 `--base <current-base>` —— 预设代码不包含基础库信息。
