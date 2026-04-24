# 章节定义 (Sections)

此文件定义了所有章节、排序方式、影响力级别及描述。
括号中的章节 ID（例如 async）是用于对规则进行分组的文件名前缀。

---

## 1. 消除瀑布流 (Eliminating Waterfalls) (async)

**影响力 (Impact):** CRITICAL  
**描述:** 瀑布流是性能的第一杀手。每一个顺序执行的 `await` 都会增加完整的网络延迟。消除瀑布流带来的收益最大。

## 2. 包体积优化 (Bundle Size Optimization) (bundle)

**影响力 (Impact):** CRITICAL  
**描述:** 减小初始包体积可以显著改善可交互时间 (Time to Interactive) 和最大内容绘制 (Largest Contentful Paint)。

## 3. 服务端性能 (Server-Side Performance) (server)

**影响力 (Impact):** HIGH  
**描述:** 优化服务端渲染和数据获取可以消除服务端瀑布流并缩短响应时间。

## 4. 客户端数据获取 (Client-Side Data Fetching) (client)

**影响力 (Impact):** MEDIUM-HIGH  
**描述:** 自动去重和高效的数据获取模式可以减少冗余的网络请求。

## 5. 重渲染优化 (Re-render Optimization) (rerender)

**影响力 (Impact):** MEDIUM  
**描述:** 减少不必要的重渲染可以最大程度降低计算浪费并提升 UI 响应速度。

## 6. 渲染性能 (Rendering Performance) (rendering)

**影响力 (Impact):** MEDIUM  
**描述:** 优化渲染过程可以减轻浏览器的处理负担。

## 7. JavaScript 性能 (JavaScript Performance) (js)

**影响力 (Impact):** LOW-MEDIUM  
**描述:** 对热点路径进行微优化可以累积成显著的性能提升。

## 8. 高级模式 (Advanced Patterns) (advanced)

**影响力 (Impact):** LOW  
**描述:** 适用于需要谨慎实现的特定场景的高级模式。
