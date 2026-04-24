# Base vs Radix

`base` 与 `radix` 之间的 API 差异。请通过 `npx shadcn@latest info` 检查 `base` 字段。

## 目录

- 组合：asChild vs render
- 按钮 / 触发器作为非按钮元素
- Select（items 属性, 占位符, 定位, 多选, 对象值）
- ToggleGroup（type vs multiple）
- Slider（标量 vs 数组）
- Accordion（type 和 defaultValue）

---

## 组合：asChild (radix) vs render (base)

Radix 使用 `asChild` 来替换默认元素。Base 使用 `render`。不要在触发器外部包裹额外的元素。

**错误写法：**

```tsx
<DialogTrigger>
  <div>
    <Button>Open</Button>
  </div>
</DialogTrigger>
```

**正确写法 (radix)：**

```tsx
<DialogTrigger asChild>
  <Button>Open</Button>
</DialogTrigger>
```

**正确写法 (base)：**

```tsx
<DialogTrigger render={<Button />}>Open</DialogTrigger>
```

此规则适用于所有触发器和关闭组件：`DialogTrigger`, `SheetTrigger`, `AlertDialogTrigger`, `DropdownMenuTrigger`, `PopoverTrigger`, `TooltipTrigger`, `CollapsibleTrigger`, `DialogClose`, `SheetClose`, `NavigationMenuLink`, `BreadcrumbLink`, `SidebarMenuButton`, `Badge`, `Item`。

---

## 按钮 / 触发器作为非按钮元素 (仅限 base)

当使用 `render` 将元素更改为非按钮（如 `<a>`, `<span>`）时，需添加 `nativeButton={false}`。

**错误写法 (base)：** 缺少 `nativeButton={false}`。

```tsx
<Button render={<a href="/docs" />}>Read the docs</Button>
```

**正确写法 (base)：**

```tsx
<Button render={<a href="/docs" />} nativeButton={false}>
  Read the docs
</Button>
```

**正确写法 (radix)：**

```tsx
<Button asChild>
  <a href="/docs">Read the docs</a>
</Button>
```

对于 `render` 后不是 `Button` 的触发器同理：

```tsx
// base.
<PopoverTrigger render={<InputGroupAddon />} nativeButton={false}>
  Pick date
</PopoverTrigger>
```

---

## Select

**items 属性 (仅限 base)。** Base 要求在根组件上提供 `items` 属性。Radix 仅使用内联 JSX。

**错误写法 (base)：**

```tsx
<Select>
  <SelectTrigger><SelectValue placeholder="Select a fruit" /></SelectTrigger>
</Select>
```

**正确写法 (base)：**

```tsx
const items = [
  { label: "Select a fruit", value: null },
  { label: "Apple", value: "apple" },
  { label: "Banana", value: "banana" },
]

<Select items={items}>
  <SelectTrigger>
    <SelectValue />
  </SelectTrigger>
  <SelectContent>
    <SelectGroup>
      {items.map((item) => (
        <SelectItem key={item.value} value={item.value}>{item.label}</SelectItem>
      ))}
    </SelectGroup>
  </SelectContent>
</Select>
```

**正确写法 (radix)：**

```tsx
<Select>
  <SelectTrigger>
    <SelectValue placeholder="Select a fruit" />
  </SelectTrigger>
  <SelectContent>
    <SelectGroup>
      <SelectItem value="apple">Apple</SelectItem>
      <SelectItem value="banana">Banana</SelectItem>
    </SelectGroup>
  </SelectContent>
</Select>
```

**占位符 (Placeholder)。** Base 在 items 数组中使用一个 `{ value: null }` 项。Radix 使用 `<SelectValue placeholder="...">`。

**内容定位。** Base 使用 `alignItemWithTrigger`。Radix 使用 `position`。

```tsx
// base.
<SelectContent alignItemWithTrigger={false} side="bottom">

// radix.
<SelectContent position="popper">
```

---

## Select — 多选和对象值 (仅限 base)

Base 支持 `multiple`、`SelectValue` 上的渲染函数子项，以及通过 `itemToStringValue` 使用对象值。Radix 仅支持字符串值的单选。

**正确写法 (base — 多选)：**

```tsx
<Select items={items} multiple defaultValue={[]}>
  <SelectTrigger>
    <SelectValue>
      {(value: string[]) => value.length === 0 ? "Select fruits" : `${value.length} selected`}
    </SelectValue>
  </SelectTrigger>
  ...
</Select>
```

**正确写法 (base — 对象值)：**

```tsx
<Select defaultValue={plans[0]} itemToStringValue={(plan) => plan.name}>
  <SelectTrigger>
    <SelectValue>{(value) => value.name}</SelectValue>
  </SelectTrigger>
  ...
</Select>
```

---

## ToggleGroup

Base 使用 `multiple` 布尔属性。Radix 使用 `type="single"` 或 `type="multiple"`。

**错误写法 (base)：**

```tsx
<ToggleGroup type="single" defaultValue="daily">
  <ToggleGroupItem value="daily">Daily</ToggleGroupItem>
</ToggleGroup>
```

**正确写法 (base)：**

```tsx
// 单选 (不需要属性)，defaultValue 始终为数组。
<ToggleGroup defaultValue={["daily"]} spacing={2}>
  <ToggleGroupItem value="daily">Daily</ToggleGroupItem>
  <ToggleGroupItem value="weekly">Weekly</ToggleGroupItem>
</ToggleGroup>

// 多选。
<ToggleGroup multiple>
  <ToggleGroupItem value="bold">Bold</ToggleGroupItem>
  <ToggleGroupItem value="italic">Italic</ToggleGroupItem>
</ToggleGroup>
```

**正确写法 (radix)：**

```tsx
// 单选，defaultValue 为字符串。
<ToggleGroup type="single" defaultValue="daily" spacing={2}>
  <ToggleGroupItem value="daily">Daily</ToggleGroupItem>
  <ToggleGroupItem value="weekly">Weekly</ToggleGroupItem>
</ToggleGroup>

// 多选。
<ToggleGroup type="multiple">
  <ToggleGroupItem value="bold">Bold</ToggleGroupItem>
  <ToggleGroupItem value="italic">Italic</ToggleGroupItem>
</ToggleGroup>
```

**受控单选值：**

```tsx
// base — 需手动处理数组的包装/解包。
const [value, setValue] = React.useState("normal")
<ToggleGroup value={[value]} onValueChange={(v) => setValue(v[0])}>

// radix — 直接使用字符串。
const [value, setValue] = React.useState("normal")
<ToggleGroup type="single" value={value} onValueChange={setValue}>
```

---

## Slider

Base 接受单个数字表示单个滑块。Radix 始终要求使用数组。

**错误写法 (base)：**

```tsx
<Slider defaultValue={[50]} max={100} step={1} />
```

**正确写法 (base)：**

```tsx
<Slider defaultValue={50} max={100} step={1} />
```

**正确写法 (radix)：**

```tsx
<Slider defaultValue={[50]} max={100} step={1} />
```

两者在范围选择滑块上均使用数组。Base 中的受控 `onValueChange` 可能需要类型断言：

```tsx
// base.
const [value, setValue] = React.useState([0.3, 0.7])
<Slider value={value} onValueChange={(v) => setValue(v as number[])} />

// radix.
const [value, setValue] = React.useState([0.3, 0.7])
<Slider value={value} onValueChange={setValue} />
```

---

## Accordion

Radix 要求提供 `type="single"` 或 `type="multiple"`，并支持 `collapsible`。`defaultValue` 为字符串。Base 不需要 `type` 属性，使用 `multiple` 布尔值，且 `defaultValue` 始终为数组。

**错误写法 (base)：**

```tsx
<Accordion type="single" collapsible defaultValue="item-1">
  <AccordionItem value="item-1">...</AccordionItem>
</Accordion>
```

**正确写法 (base)：**

```tsx
<Accordion defaultValue={["item-1"]}>
  <AccordionItem value="item-1">...</AccordionItem>
</Accordion>

// 多选。
<Accordion multiple defaultValue={["item-1", "item-2"]}>
  <AccordionItem value="item-1">...</AccordionItem>
  <AccordionItem value="item-2">...</AccordionItem>
</Accordion>
```

**正确写法 (radix)：**

```tsx
<Accordion type="single" collapsible defaultValue="item-1">
  <AccordionItem value="item-1">...</AccordionItem>
</Accordion>
```
