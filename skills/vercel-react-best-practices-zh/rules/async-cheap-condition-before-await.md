---
title: 在异步 Flag 之前先检查开销较小的同步条件
impact: HIGH
impactDescription: 当同步守卫条件已经失败时，避免不必要的异步工作
tags: async, await, feature-flags, short-circuit, conditional
---

## 在异步 Flag 之前先检查开销较小的同步条件

当一个分支需要通过 `await` 获取 Flag 或远程数值，且同时需要满足一个**开销较小（cheap）的同步**条件（如本地 props、请求元数据、已加载的状态）时，应**先**评估该同步条件。否则，即使复合条件永远不可能为真，你仍需为异步调用支付开销。

这是 [推迟 Await 直到需要时](./async-defer-await.md) 规则在 `flag && cheapCondition` 风格检查中的具体应用。

**错误写法:**

```typescript
const someFlag = await getFlag()

if (someFlag && someCondition) {
  // ...
}
```

**正确写法:**

```typescript
if (someCondition) {
  const someFlag = await getFlag()
  if (someFlag) {
    // ...
  }
}
```

当 `getFlag` 需要访问网络、功能开关 (feature-flag) 服务或进行 `React.cache` / 数据库操作时，这一点尤为重要：在 `someCondition` 为假时跳过它，可以消除冷路径 (cold path) 上的开销。

如果 `someCondition` 本身开销很大、依赖于该 Flag，或者你必须按固定顺序执行副作用，请保持原有的顺序。
