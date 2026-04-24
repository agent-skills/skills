---
title: 策略性使用 Suspense 边界 (Strategic Suspense Boundaries)
impact: HIGH
impactDescription: 更快的初始绘制 (initial paint)
tags: async, suspense, streaming, layout-shift
---

## 策略性使用 Suspense 边界 (Strategic Suspense Boundaries)

不要在异步组件返回 JSX 之前 `await` 数据，而是使用 Suspense 边界，以便在数据加载时更快地显示包装 UI。

**错误写法 (包装 UI 被数据获取阻塞):**

```tsx
async function Page() {
  const data = await fetchData() // 阻塞整个页面
  
  return (
    <div>
      <div>Sidebar</div>
      <div>Header</div>
      <div>
        <DataDisplay data={data} />
      </div>
      <div>Footer</div>
    </div>
  )
}
```

即使只有中间部分需要数据，整个布局仍需等待。

**正确写法 (包装 UI 立即显示，数据流式传输):**

```tsx
function Page() {
  return (
    <div>
      <div>Sidebar</div>
      <div>Header</div>
      <div>
        <Suspense fallback={<Skeleton />}>
          <DataDisplay />
        </Suspense>
      </div>
      <div>Footer</div>
    </div>
  )
}

async function DataDisplay() {
  const data = await fetchData() // 仅阻塞此组件
  return <div>{data.content}</div>
}
```

侧边栏 (Sidebar)、页眉 (Header) 和页脚 (Footer) 会立即渲染。只有 `DataDisplay` 会等待数据。

**替代方案 (跨组件共享 Promise):**

```tsx
function Page() {
  // 立即启动获取，但不执行 await
  const dataPromise = fetchData()
  
  return (
    <div>
      <div>Sidebar</div>
      <div>Header</div>
      <Suspense fallback={<Skeleton />}>
        <DataDisplay dataPromise={dataPromise} />
        <DataSummary dataPromise={dataPromise} />
      </Suspense>
      <div>Footer</div>
    </div>
  )
}

function DataDisplay({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise) // 解包 Promise
  return <div>{data.content}</div>
}

function DataSummary({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise) // 复用同一个 Promise
  return <div>{data.summary}</div>
}
```

两个组件共享同一个 Promise，因此只发生一次获取。布局立即渲染，两个组件共同等待。

**何时不建议使用此模式:**

- 布局决策所需的关键数据（影响定位）。
- 首页首屏 (Above the fold) 对 SEO 至关重要的内容。
- Suspense 开销不值得的小型、快速查询。
- 当你想要避免布局偏移 (Layout Shift) 时（加载状态 → 内容跳变）。

**权衡:** 更快的初始绘制 vs 潜在的布局偏移。请根据你的 UX 优先级进行选择。
