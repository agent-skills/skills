---
title: 防止 API 路由中的瀑布流链 (Waterfall Chains)
impact: CRITICAL
impactDescription: 性能提升 2-10 倍
tags: api-routes, server-actions, waterfalls, parallelization
---

## 防止 API 路由中的瀑布流链 (Waterfall Chains)

在 API 路由和 Server Actions 中，应立即启动相互独立的并行操作，即使你暂时还不 `await` 它们。

**错误写法 (config 等待 auth，data 等待前两者):**

```typescript
export async function GET(request: Request) {
  const session = await auth()
  const config = await fetchConfig()
  const data = await fetchData(session.user.id)
  return Response.json({ data, config })
}
```

**正确写法 (auth 和 config 立即开始):**

```typescript
export async function GET(request: Request) {
  const sessionPromise = auth()
  const configPromise = fetchConfig()
  const session = await sessionPromise
  const [config, data] = await Promise.all([
    configPromise,
    fetchData(session.user.id)
  ])
  return Response.json({ data, config })
}
```

对于具有更复杂依赖链的操作，请使用 `better-all` 来自动最大化并行度（参见“基于依赖的并行化”章节）。
