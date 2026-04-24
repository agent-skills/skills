# 组件组合 (Component Composition)

## 目录

- 子项始终位于其分组 (Group) 组件内部
- 提示框使用 Alert
- 空状态使用 Empty 组件
- Toast 通知使用 sonner
- 覆盖层组件的选择
- Dialog, Sheet 和 Drawer 始终需要标题
- Card 结构
- Button 没有 isPending 或 isLoading 属性
- TabsTrigger 必须位于 TabsList 内部
- Avatar 始终需要 AvatarFallback
- 使用 Separator 而非原始 hr 或边框 div
- 使用 Skeleton 作为加载占位符
- 使用 Badge 而非自定义样式的 span

---

## 子项始终位于其分组 (Group) 组件内部

绝不直接在内容容器内渲染子项。

**错误写法：**

```tsx
<SelectContent>
  <SelectItem value="apple">Apple</SelectItem>
  <SelectItem value="banana">Banana</SelectItem>
</SelectContent>
```

**正确写法：**

```tsx
<SelectContent>
  <SelectGroup>
    <SelectItem value="apple">Apple</SelectItem>
    <SelectItem value="banana">Banana</SelectItem>
  </SelectGroup>
</SelectContent>
```

此规则适用于所有基于分组的组件：

| 子项 | 分组组件 |
|------|-------|
| `SelectItem`, `SelectLabel` | `SelectGroup` |
| `DropdownMenuItem`, `DropdownMenuLabel`, `DropdownMenuSub` | `DropdownMenuGroup` |
| `MenubarItem` | `MenubarGroup` |
| `ContextMenuItem` | `ContextMenuGroup` |
| `CommandItem` | `CommandGroup` |

---

## 提示框使用 Alert

```tsx
<Alert>
  <AlertTitle>Warning</AlertTitle>
  <AlertDescription>Something needs attention.</AlertDescription>
</Alert>
```

---

## 空状态使用 Empty 组件

```tsx
<Empty>
  <EmptyHeader>
    <EmptyMedia variant="icon"><FolderIcon /></EmptyMedia>
    <EmptyTitle>No projects yet</EmptyTitle>
    <EmptyDescription>Get started by creating a new project.</EmptyDescription>
  </EmptyHeader>
  <EmptyContent>
    <Button>Create Project</Button>
  </EmptyContent>
</Empty>
```

---

## Toast 通知使用 sonner

```tsx
import { toast } from "sonner"

toast.success("Changes saved.")
toast.error("Something went wrong.")
toast("File deleted.", {
  action: { label: "Undo", onClick: () => undoDelete() },
})
```

---

## 覆盖层组件的选择

| 使用场景 | 组件 |
|----------|-----------|
| 需要输入焦点的特定任务 | `Dialog` |
| 破坏性操作的确认 | `AlertDialog` |
| 带有详情或过滤器的侧边栏 | `Sheet` |
| 移动端优先的底部面板 | `Drawer` |
| 悬停时的快速信息预览 | `HoverCard` |
| 点击时的短小上下文内容 | `Popover` |

---

## Dialog, Sheet 和 Drawer 始终需要标题

出于无障碍考虑，必须包含 `DialogTitle`, `SheetTitle`, `DrawerTitle`。如果视觉上需要隐藏，请使用 `className="sr-only"`。

```tsx
<DialogContent>
  <DialogHeader>
    <DialogTitle>Edit Profile</DialogTitle>
    <DialogDescription>Update your profile.</DialogDescription>
  </DialogHeader>
  ...
</DialogContent>
```

---

## Card 结构

使用完整的组合方式——不要将所有内容塞进 `CardContent`：

```tsx
<Card>
  <CardHeader>
    <CardTitle>Team Members</CardTitle>
    <CardDescription>Manage your team.</CardDescription>
  </CardHeader>
  <CardContent>...</CardContent>
  <CardFooter>
    <Button>Invite</Button>
  </CardFooter>
</Card>
```

---

## Button 没有 isPending 或 isLoading 属性

使用 `Spinner` + `data-icon` + `disabled` 进行组合：

```tsx
<Button disabled>
  <Spinner data-icon="inline-start" />
  Saving...
</Button>
```

---

## TabsTrigger 必须位于 TabsList 内部

绝不直接在 `Tabs` 中渲染 `TabsTrigger`——务必将其包裹在 `TabsList` 中：

```tsx
<Tabs defaultValue="account">
  <TabsList>
    <TabsTrigger value="account">Account</TabsTrigger>
    <TabsTrigger value="password">Password</TabsTrigger>
  </TabsList>
  <TabsContent value="account">...</TabsContent>
</Tabs>
```

---

## Avatar 始终需要 AvatarFallback

始终包含 `AvatarFallback` 以防图片加载失败：

```tsx
<Avatar>
  <AvatarImage src="/avatar.png" alt="User" />
  <AvatarFallback>JD</AvatarFallback>
</Avatar>
```

---

## 使用现有组件而非自定义标记

| 替代方案 | 推荐组件 |
|---|---|
| `<hr>` 或 `<div className="border-t">` | `<Separator />` |
| 带有样式的 `<div className="animate-pulse">` | `<Skeleton className="h-4 w-3/4" />` |
| `<span className="rounded-full bg-green-100 ...">` | `<Badge variant="secondary">` |
