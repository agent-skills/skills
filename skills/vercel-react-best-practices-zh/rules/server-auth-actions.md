---
title: 像对待 API 路由一样对 Server Actions 进行身份验证
impact: CRITICAL
impactDescription: 防止对服务端变更操作的未经授权访问
tags: server, server-actions, authentication, security, authorization
---

## 像对待 API 路由一样对 Server Actions 进行身份验证

**影响力：关键 (CRITICAL) - 防止对服务端变更操作的未经授权访问**

Server Actions（带有 `"use server"` 的函数）就像 API 路由一样，是暴露在外的公开端点。务必在每个 Server Action **内部** 验证身份验证 (Authentication) 和授权 (Authorization) —— 不要仅仅依赖于中间件 (Middleware)、布局守卫 (Layout guards) 或页面级检查，因为 Server Actions 可以被直接调用。

Next.js 文档明确指出：“请以对待面向公众的 API 端点相同的安全性考虑来对待 Server Actions，并验证用户是否被允许执行变更操作。”

**错误写法 (无身份验证检查)：**

```typescript
'use server'

export async function deleteUser(userId: string) {
  // 任何人都可以调用！无身份验证检查
  await db.user.delete({ where: { id: userId } })
  return { success: true }
}
```

**正确写法 (Action 内部进行身份验证)：**

```typescript
'use server'

import { verifySession } from '@/lib/auth'
import { unauthorized } from '@/lib/errors'

export async function deleteUser(userId: string) {
  // 始终在 Action 内部检查身份验证
  const session = await verifySession()
  
  if (!session) {
    throw unauthorized('必须登录')
  }
  
  // 同时进行授权检查
  if (session.user.role !== 'admin' && session.user.id !== userId) {
    throw unauthorized('无法删除其他用户')
  }
  
  await db.user.delete({ where: { id: userId } })
  return { success: true }
}
```

**配合输入验证：**

```typescript
'use server'

import { verifySession } from '@/lib/auth'
import { z } from 'zod'

const updateProfileSchema = z.object({
  userId: z.string().uuid(),
  name: z.string().min(1).max(100),
  email: z.string().email()
})

export async function updateProfile(data: unknown) {
  // 先验证输入
  const validated = updateProfileSchema.parse(data)
  
  // 然后验证身份
  const session = await verifySession()
  if (!session) {
    throw new Error('Unauthorized')
  }
  
  // 然后进行授权
  if (session.user.id !== validated.userId) {
    throw new Error('只能更新自己的个人资料')
  }
  
  // 最后执行变更操作
  await db.user.update({
    where: { id: validated.userId },
    data: {
      name: validated.name,
      email: validated.email
    }
  })
  
  return { success: true }
}
```

参考资料：[https://nextjs.org/docs/app/guides/authentication](https://nextjs.org/docs/app/guides/authentication)
