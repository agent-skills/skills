# 自定义与主题定制

组件通过引用语义化的 CSS 变量 Token 来实现样式控制。修改变量即可全局改变所有组件的样式。

## 目录

- 运作原理 (CSS 变量 → Tailwind 工具类 → 组件)
- 颜色变量与 OKLCH 格式
- 暗黑模式设置
- 更改主题 (预设、CSS 变量)
- 添加自定义颜色 (Tailwind v3 和 v4)
- 圆角 (Border radius)
- 自定义组件 (变体、className、包装组件)
- 检查更新

---

## 运作原理

1. 在 `:root` (浅色) 和 `.dark` (深色) 中定义 CSS 变量。
2. Tailwind 将这些变量映射为工具类（Utilities）：`bg-primary`、`text-muted-foreground` 等。
3. 组件使用这些工具类 —— 更改一个变量会同步改变所有引用该变量的组件。

---

## 颜色变量

每种颜色都遵循 `name` / `name-foreground` 命名规范。基础变量用于背景，`-foreground` 变量用于该背景上的文本或图标。

| 变量                                     | 用途                          |
| --------------------------------------- | ----------------------------- |
| `--background` / `--foreground`         | 页面背景及默认文本             |
| `--card` / `--card-foreground`          | 卡片表面                      |
| `--primary` / `--primary-foreground`    | 主要按钮及操作                 |
| `--secondary` / `--secondary-foreground`| 次要操作                      |
| `--muted` / `--muted-foreground`        | 禁用/减淡状态                  |
| `--accent` / `--accent-foreground`      | 悬停及强调状态                 |
| `--destructive` / `--destructive-foreground` | 错误及破坏性操作               |
| `--border`                              | 默认边框颜色                  |
| `--input`                               | 表单输入框边框                |
| `--ring`                                | 焦点环颜色                    |
| `--chart-1` 到 `--chart-5`               | 图表/数据可视化                |
| `--sidebar-*`                           | 侧边栏专用颜色                |
| `--surface` / `--surface-foreground`    | 次要表面                      |

颜色使用 OKLCH 格式：`--primary: oklch(0.205 0 0)`，其数值分别代表亮度 (lightness, 0–1)、色度 (chroma, 0 = 灰色) 和色调 (hue, 0–360)。

---

## 暗黑模式

通过在根元素上切换 `.dark` 类实现。在 Next.js 中，推荐使用 `next-themes`：

```tsx
import { ThemeProvider } from "next-themes"

<ThemeProvider attribute="class" defaultTheme="system" enableSystem>
  {children}
</ThemeProvider>
```

---

## 更改主题

```bash
# 应用来自 ui.shadcn.com 的预设代码。
npx shadcn@latest apply --preset a2r6bw

# 位置简写同样有效。
npx shadcn@latest apply a2r6bw

# 切换到命名预设并覆盖现有组件。
npx shadcn@latest apply --preset nova

# 仅更新配置而不重新安装现有组件。
npx shadcn@latest init --preset nova --force --no-reinstall

# 使用自定义主题 URL。
npx shadcn@latest apply --preset "https://ui.shadcn.com/init?base=radix&style=nova&theme=blue&..."
```

或者直接在 `globals.css` 中编辑 CSS 变量。

---

## 添加自定义颜色

将变量添加到 `npx shadcn@latest info` 返回的 `tailwindCssFile` 文件中（通常是 `globals.css`）。切勿为此创建新的 CSS 文件。

```css
/* 1. 在全局 CSS 文件中定义。 */
:root {
  --warning: oklch(0.84 0.16 84);
  --warning-foreground: oklch(0.28 0.07 46);
}
.dark {
  --warning: oklch(0.41 0.11 46);
  --warning-foreground: oklch(0.99 0.02 95);
}
```

```css
/* 2a. 在 Tailwind v4 中注册 (@theme inline)。 */
@theme inline {
  --color-warning: var(--warning);
  --color-warning-foreground: var(--warning-foreground);
}
```

当 `tailwindVersion` 为 `"v3"` 时（可通过 `npx shadcn@latest info` 检查），请在 `tailwind.config.js` 中注册：

```js
// 2b. 在 Tailwind v3 中注册 (tailwind.config.js)。
module.exports = {
  theme: {
    extend: {
      colors: {
        warning: "oklch(var(--warning) / <alpha-value>)",
        "warning-foreground":
          "oklch(var(--warning-foreground) / <alpha-value>)",
      },
    },
  },
}
```

```tsx
// 3. 在组件中使用。
<div className="bg-warning text-warning-foreground">Warning</div>
```

---

## 圆角 (Border Radius)

`--radius` 变量全局控制圆角大小。组件会基于该值进行派生计算（例如：`rounded-lg` 对应 `var(--radius)`，`rounded-md` 对应 `calc(var(--radius) - 2px)`）。

---

## 自定义组件

另请参阅：[rules/styling.md](./rules/styling.md) 获取错误与正确示例。

推荐按以下顺序尝试不同的自定义方案：

### 1. 使用内置变体 (Variants)

```tsx
<Button variant="outline" size="sm">
  Click
</Button>
```

### 2. 通过 `className` 传递 Tailwind 类

```tsx
<Card className="mx-auto max-w-md">...</Card>
```

### 3. 添加新变体

编辑组件源码，通过 `cva` 添加变体：

```tsx
// components/ui/button.tsx
warning: "bg-warning text-warning-foreground hover:bg-warning/90",
```

### 4. 包装组件 (Wrapper Components)

将 shadcn/ui 基础组件组合成更高阶的业务组件：

```tsx
export function ConfirmDialog({ title, description, onConfirm, children }) {
  return (
    <AlertDialog>
      <AlertDialogTrigger asChild>{children}</AlertDialogTrigger>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>{title}</AlertDialogTitle>
          <AlertDialogDescription>{description}</AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel>Cancel</AlertDialogCancel>
          <AlertDialogAction onClick={onConfirm}>Confirm</AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  )
}
```

---

## 检查更新

```bash
npx shadcn@latest add button --diff
```

若要在更新前准确预览会发生哪些更改，请使用 `--dry-run` 和 `--diff`：

```bash
npx shadcn@latest add button --dry-run        # 查看受影响的文件列表
npx shadcn@latest add button --diff button.tsx # 查看特定文件的差异对比
```

完整的智能合并流程请参阅 [SKILL.md 中的更新组件](./SKILL.md#updating-components)。
