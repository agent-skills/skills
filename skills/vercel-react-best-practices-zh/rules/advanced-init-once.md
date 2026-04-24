---
title: 应用初始化仅执行一次，而非每次挂载时执行
impact: LOW-MEDIUM
impactDescription: 避免在开发模式下重复初始化
tags: initialization, useEffect, app-startup, side-effects
---

## 应用初始化仅执行一次，而非每次挂载时执行

不要将应用加载时必须运行一次的全应用初始化操作放在组件的 `useEffect([])` 中。组件可能会重新挂载，导致 Effect 重新运行。请改用模块级守卫或在入口模块中进行顶级初始化。

**错误写法 (在开发模式下运行两次，并在重新挂载时重复运行)：**

```tsx
function Comp() {
  useEffect(() => {
    loadFromStorage()
    checkAuthToken()
  }, [])

  // ...
}
```

**正确写法 (每次应用加载仅运行一次)：**

```tsx
let didInit = false

function Comp() {
  useEffect(() => {
    if (didInit) return
    didInit = true
    loadFromStorage()
    checkAuthToken()
  }, [])

  // ...
}
```

参考资料：[Initializing the application](https://react.dev/learn/you-might-not-need-an-effect#initializing-the-application)
