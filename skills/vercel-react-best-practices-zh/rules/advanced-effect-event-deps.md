---
title: 请勿将 Effect Event 放入依赖数组
impact: LOW
impactDescription: 避免不必要的 Effect 重新运行和 Lint 错误
tags: advanced, hooks, useEffectEvent, dependencies, effects
---

## 请勿将 Effect Event 放入依赖数组

Effect Event 函数不具有稳定的身份。它们的身份被设计为在每次渲染时都会发生变化。请勿将 `useEffectEvent` 返回的函数包含在 `useEffect` 的依赖数组中。应将实际的响应式值保持为依赖项，并从 Effect 主体内部或由该 Effect 创建的订阅中调用 Effect Event。

**错误写法 (将 Effect Event 添加为依赖项)：**

```tsx
import { useEffect, useEffectEvent } from 'react'

function ChatRoom({ roomId, onConnected }: {
  roomId: string
  onConnected: () => void
}) {
  const handleConnected = useEffectEvent(onConnected)

  useEffect(() => {
    const connection = createConnection(roomId)
    connection.on('connected', handleConnected)
    connection.connect()

    return () => connection.disconnect()
  }, [roomId, handleConnected])
}
```

将 Effect Event 包含在依赖项中会导致 Effect 在每次渲染时重新运行，并触发 React Hooks 的 Lint 规则。

**正确写法 (依赖响应式值而非 Effect Event)：**

```tsx
import { useEffect, useEffectEvent } from 'react'

function ChatRoom({ roomId, onConnected }: {
  roomId: string
  onConnected: () => void
}) {
  const handleConnected = useEffectEvent(onConnected)

  useEffect(() => {
    const connection = createConnection(roomId)
    connection.on('connected', handleConnected)
    connection.connect()

    return () => connection.disconnect()
  }, [roomId])
}
```

参考资料：[React useEffectEvent: Effect Event in deps](https://react.dev/reference/react/useEffectEvent#effect-event-in-deps)
