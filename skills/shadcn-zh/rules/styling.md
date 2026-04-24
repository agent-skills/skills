# 样式与自定义 (Styling & Customization)

关于主题、CSS 变量及添加自定义颜色的说明，请参阅 [customization.md](../customization.md)。

## 目录

- 语义化颜色 (Semantic colors)
- 优先使用内置变体
- className 仅用于布局
- 禁止使用 space-x-* / space-y-*
- 宽高相等时优先使用 size-* 而非 w-* h-*
- 优先使用 truncate 简写
- 禁止手动使用 dark: 颜色覆盖
- 使用 cn() 处理条件类名
- 禁止在覆盖层组件上手动设置 z-index

---

## 语义化颜色 (Semantic colors)

**错误写法：**

```tsx
<div className="bg-blue-500 text-white">
  <p className="text-gray-600">Secondary text</p>
</div>
```

**正确写法：**

```tsx
<div className="bg-primary text-primary-foreground">
  <p className="text-muted-foreground">Secondary text</p>
</div>
```

---

## 状态/指示器禁止使用原始颜色值

对于正面、负面或状态指示器，请使用 Badge 变体、语义化 Token（如 `text-destructive`）或定义自定义 CSS 变量 —— 不要直接使用原始 Tailwind 颜色。

**错误写法：**

```tsx
<span className="text-emerald-600">+20.1%</span>
<span className="text-green-500">Active</span>
<span className="text-red-600">-3.2%</span>
```

**正确写法：**

```tsx
<Badge variant="secondary">+20.1%</Badge>
<Badge>Active</Badge>
<span className="text-destructive">-3.2%</span>
```

如果你需要一种不存在于语义 Token 中的成功/正面颜色，请使用 Badge 变体，或询问用户是否在主题中添加自定义 CSS 变量（参见 [customization.md](../customization.md)）。

---

## 优先使用内置变体

**错误写法：**

```tsx
<Button className="border border-input bg-transparent hover:bg-accent">
  Click me
</Button>
```

**正确写法：**

```tsx
<Button variant="outline">Click me</Button>
```

---

## className 仅用于布局

使用 `className` 进行布局（如 `max-w-md`, `mx-auto`, `mt-4`），而 **不是** 用于覆盖组件颜色或字体。要更改颜色，请使用语义化 Token、内置变体或 CSS 变量。

**错误写法：**

```tsx
<Card className="bg-blue-100 text-blue-900 font-bold">
  <CardContent>Dashboard</CardContent>
</Card>
```

**正确写法：**

```tsx
<Card className="max-w-md mx-auto">
  <CardContent>Dashboard</CardContent>
</Card>
```

要自定义组件外观，请按以下优先级顺序操作：
1. **内置变体** —— `variant="outline"`, `variant="destructive"` 等。
2. **语义化颜色 Token** —— `bg-primary`, `text-muted-foreground`。
3. **CSS 变量** —— 在全局 CSS 文件中定义自定义颜色（参见 [customization.md](../customization.md)）。

---

## 禁止使用 space-x-* / space-y-*

使用 `gap-*` 代替。`space-y-4` → `flex flex-col gap-4`。`space-x-2` → `flex gap-2`。

```tsx
<div className="flex flex-col gap-4">
  <Input />
  <Input />
  <Button>Submit</Button>
</div>
```

---

## 宽高相等时优先使用 size-* 而非 w-* h-*

使用 `size-10` 而非 `w-10 h-10`。适用于图标、头像、骨架屏等。

---

## 优先使用 truncate 简写

使用 `truncate` 而非 `overflow-hidden text-ellipsis whitespace-nowrap`。

---

## 禁止手动使用 dark: 颜色覆盖

使用语义化 Token —— 它们通过 CSS 变量自动处理亮/暗模式。使用 `bg-background text-foreground` 而非 `bg-white dark:bg-gray-950`。

---

## 使用 cn() 处理条件类名

使用项目中的 `cn()` 工具函数处理条件类名或合并类名。不要在 className 字符串中手动编写三元表达式。

**错误写法：**

```tsx
<div className={`flex items-center ${isActive ? "bg-primary text-primary-foreground" : "bg-muted"}`}>
```

**正确写法：**

```tsx
import { cn } from "@/lib/utils"

<div className={cn("flex items-center", isActive ? "bg-primary text-primary-foreground" : "bg-muted")}>
```

---

## 禁止在覆盖层组件上手动设置 z-index

`Dialog`, `Sheet`, `Drawer`, `AlertDialog`, `DropdownMenu`, `Popover`, `Tooltip`, `HoverCard` 会自行处理层级。绝不添加 `z-50` 或 `z-[999]`。
