# 表单与输入框 (Forms & Inputs)

## 目录

- 表单使用 FieldGroup + Field
- InputGroup 需要搭配 InputGroupInput/InputGroupTextarea
- 输入框内的按钮使用 InputGroup + InputGroupAddon
- 选项集（2–7 个选项）使用 ToggleGroup
- 使用 FieldSet + FieldLegend 对相关字段进行分组
- 字段验证与禁用状态

---

## 表单使用 FieldGroup + Field

务必使用 `FieldGroup` + `Field` —— 绝不使用带有 `space-y-*` 的原始 `div`：

```tsx
<FieldGroup>
  <Field>
    <FieldLabel htmlFor="email">Email</FieldLabel>
    <Input id="email" type="email" />
  </Field>
  <Field>
    <FieldLabel htmlFor="password">Password</FieldLabel>
    <Input id="password" type="password" />
  </Field>
</FieldGroup>
```

对于设置页面，使用 `Field orientation="horizontal"`。对于视觉上需要隐藏的标签，使用 `FieldLabel className="sr-only"`。

**表单控件的选择：**

- 简单文本输入 → `Input`
- 带有预定义选项的下拉框 → `Select`
- 可搜索的下拉框 → `Combobox`
- 原生 HTML select (无需 JS) → `native-select`
- 布尔切换 → `Switch` (用于设置) 或 `Checkbox` (用于表单)
- 少量选项的单选 → `RadioGroup`
- 2–5 个选项的切换 → `ToggleGroup` + `ToggleGroupItem`
- OTP/验证码 → `InputOTP`
- 多行文本 → `Textarea`

---

## InputGroup 需要搭配 InputGroupInput/InputGroupTextarea

在 `InputGroup` 内部绝不使用原始 `Input` 或 `Textarea`。

**错误写法：**

```tsx
<InputGroup>
  <Input placeholder="Search..." />
</InputGroup>
```

**正确写法：**

```tsx
import { InputGroup, InputGroupInput } from "@/components/ui/input-group"

<InputGroup>
  <InputGroupInput placeholder="Search..." />
</InputGroup>
```

---

## 输入框内的按钮使用 InputGroup + InputGroupAddon

绝不将 `Button` 直接放置在 `Input` 内部或相邻位置并进行自定义定位。

**错误写法：**

```tsx
<div className="relative">
  <Input placeholder="Search..." className="pr-10" />
  <Button className="absolute right-0 top-0" size="icon">
    <SearchIcon />
  </Button>
</div>
```

**正确写法：**

```tsx
import { InputGroup, InputGroupInput, InputGroupAddon } from "@/components/ui/input-group"

<InputGroup>
  <InputGroupInput placeholder="Search..." />
  <InputGroupAddon>
    <Button size="icon">
      <SearchIcon data-icon="inline-start" />
    </Button>
  </InputGroupAddon>
</InputGroup>
```

---

## 选项集（2–7 个选项）使用 ToggleGroup

不要手动循环渲染带有激活状态的 `Button` 组件。

**错误写法：**

```tsx
const [selected, setSelected] = useState("daily")

<div className="flex gap-2">
  {["daily", "weekly", "monthly"].map((option) => (
    <Button
      key={option}
      variant={selected === option ? "default" : "outline"}
      onClick={() => setSelected(option)}
    >
      {option}
    </Button>
  ))}
</div>
```

**正确写法：**

```tsx
import { ToggleGroup, ToggleGroupItem } from "@/components/ui/toggle-group"

<ToggleGroup spacing={2}>
  <ToggleGroupItem value="daily">Daily</ToggleGroupItem>
  <ToggleGroupItem value="weekly">Weekly</ToggleGroupItem>
  <ToggleGroupItem value="monthly">Monthly</ToggleGroupItem>
</ToggleGroup>
```

配合 `Field` 使用带标签的切换组：

```tsx
<Field orientation="horizontal">
  <FieldTitle id="theme-label">Theme</FieldTitle>
  <ToggleGroup aria-labelledby="theme-label" spacing={2}>
    <ToggleGroupItem value="light">Light</ToggleGroupItem>
    <ToggleGroupItem value="dark">Dark</ToggleGroupItem>
    <ToggleGroupItem value="system">System</ToggleGroupItem>
  </ToggleGroup>
</Field>
```

> **注意：** `defaultValue` 和 `type`/`multiple` 属性在 base 和 radix 之间存在差异。详见 [base-vs-radix.md](./base-vs-radix.md#togglegroup)。

---

## 使用 FieldSet + FieldLegend 对相关字段进行分组

对相关的复选框、单选框或切换开关使用 `FieldSet` + `FieldLegend` —— 而非带有标题的 `div`：

```tsx
<FieldSet>
  <FieldLegend variant="label">Preferences</FieldLegend>
  <FieldDescription>Select all that apply.</FieldDescription>
  <FieldGroup className="gap-3">
    <Field orientation="horizontal">
      <Checkbox id="dark" />
      <FieldLabel htmlFor="dark" className="font-normal">Dark mode</FieldLabel>
    </Field>
  </FieldGroup>
</FieldSet>
```

---

## 字段验证与禁用状态

这两个属性都是必需的 —— `data-invalid`/`data-disabled` 用于为字段（标签、描述）设置样式，而 `aria-invalid`/`disabled` 用于为控件设置样式。

```tsx
// 无效状态。
<Field data-invalid>
  <FieldLabel htmlFor="email">Email</FieldLabel>
  <Input id="email" aria-invalid />
  <FieldDescription>Invalid email address.</FieldDescription>
</Field>

// 禁用状态。
<Field data-disabled>
  <FieldLabel htmlFor="email">Email</FieldLabel>
  <Input id="email" disabled />
</Field>
```

适用于所有控件：`Input`, `Textarea`, `Select`, `Checkbox`, `RadioGroupItem`, `Switch`, `Slider`, `NativeSelect`, `InputOTP`。
