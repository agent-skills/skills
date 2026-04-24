---
title: 基于依赖的并行化 (Dependency-Based Parallelization)
impact: CRITICAL
impactDescription: 性能提升 2-10 倍
tags: async, parallelization, dependencies, better-all
---

## 基于依赖的并行化 (Dependency-Based Parallelization)

对于具有部分依赖的操作，请使用 `better-all` 来最大化并行度。它会在最早的可能时刻自动启动每个任务。

**错误写法 (profile 不必要地等待 config 完成):**

```typescript
const [user, config] = await Promise.all([
  fetchUser(),
  fetchConfig()
])
const profile = await fetchProfile(user.id)
```

**正确写法 (config 和 profile 并行运行):**

```typescript
import { all } from 'better-all'

const { user, config, profile } = await all({
  async user() { return fetchUser() },
  async config() { return fetchConfig() },
  async profile() {
    return fetchProfile((await this.$.user).id)
  }
})
```

**不引入额外依赖的替代方案:**

我们也可以先创建所有的 Promise，最后再执行 `Promise.all()`。

```typescript
const userPromise = fetchUser()
const profilePromise = userPromise.then(user => fetchProfile(user.id))

const [user, config, profile] = await Promise.all([
  userPromise,
  fetchConfig(),
  profilePromise
])
```

参考资料: [https://github.com/shuding/better-all](https://github.com/shuding/better-all)
