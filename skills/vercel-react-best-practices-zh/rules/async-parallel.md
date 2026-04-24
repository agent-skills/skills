---
title: 对独立操作使用 Promise.all()
impact: CRITICAL
impactDescription: 性能提升 2-10 倍
tags: async, parallelization, promises, waterfalls
---

## 对独立操作使用 Promise.all()

当异步操作之间没有相互依赖关系时，请使用 `Promise.all()` 并发执行它们。

**错误写法 (串行执行，需要 3 个往返周期)：**

```typescript
const user = await fetchUser()
const posts = await fetchPosts()
const comments = await fetchComments()
```

**正确写法 (并行执行，仅需 1 个往返周期)：**

```typescript
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments()
])
```
