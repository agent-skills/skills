---
title: 在 Ref 中存储事件处理器
impact: LOW
impactDescription: 保持稳定的订阅
tags: advanced, hooks, refs, event-handlers, optimization
---

## 在 Ref 中存储事件处理器

当在不应在回调函数更改时重新订阅的 Effect 中使用回调时，请将回调存储在 Ref 中。

**错误写法 (每次渲染都会重新订阅)：**

```tsx
function useWindowEvent(event: string, handler: (e) => void) {
  useEffect(() => {
    window.addEventListener(event, handler)
    return () => window.removeEventListener(event, handler)
  }, [event, handler])
}
```

**正确写法 (稳定的订阅)：**

```tsx
function useWindowEvent(event: string, handler: (e) => void) {
  const handlerRef = useRef(handler)
  useEffect(() => {
    handlerRef.current = handler
  }, [handler])

  useEffect(() => {
    const listener = (e) => handlerRef.current(e)
    window.addEventListener(event, listener)
    return () => window.removeEventListener(event, listener)
  }, [event])
}
```

**替代方案：如果你使用的是最新版本的 React，请使用 `useEffectEvent`：**

```tsx
import { useEffectEvent } from 'react'

function useWindowEvent(event: string, handler: (e) => void) {
  const onEvent = useEffectEvent(handler)

  useEffect(() => {
    window.addEventListener(event, onEvent)
    return () => window.removeEventListener(event, onEvent)
  }, [event])
}
```

`useEffectEvent` 为相同模式提供了一个更简洁的 API：它创建了一个稳定的函数引用，该引用始终调用处理器的最新版本。
