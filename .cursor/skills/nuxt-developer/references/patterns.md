# 推荐实现模式

本文件给出组件、页面、布局、API 与数据请求的推荐写法与示例，便于统一实现风格与降低出错率。

## 1. 应用入口 app/app.vue

- 使用 `<NuxtLayout>` 包裹 `<NuxtPage />`，保证布局与页面切换正常。
- 可按需加入 `<NuxtLoadingIndicator />` 作为导航进度条。
- 保持单根或一层包裹 div，便于过渡与挂载。

```vue
<template>
  <div>
    <NuxtLoadingIndicator />
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>
```

## 2. 默认布局 app/layouts/default.vue

- 通过 `<slot />` 承接当前页面内容。
- 头部、底部等公共部分放在布局中，对应组件置于 `app/components/` 并自动导入。

```vue
<template>
  <div>
    <AppHeader />
    <main>
      <slot />
    </main>
    <AppFooter />
  </div>
</template>
```

## 3. 组件（app/components/）

- 使用 `<script setup lang="ts">`，props 用接口 + 默认值。
- 命名 PascalCase，与文件名一致；无需在页面中 import。
- 列表/导航/表单项等 ≥3 项时，用配置数组 + `v-for` 数据驱动。

```vue
<script setup lang="ts">
interface Props {
  title?: string
}
withDefaults(defineProps<Props>(), { title: '' })
</script>
<template>
  <header>
    <nav>
      <NuxtLink v-for="item in navItems" :key="item.path" :to="item.path">
        {{ item.label }}
      </NuxtLink>
    </nav>
  </header>
</template>
```

若 navItems 来自多处，可放入 composable 或 app.config，避免在组件内写死。

## 4. 页面（app/pages/）

- **单根**：模板必须有且仅有一个根元素（HTML 注释也计为一根）。
- **路由参数**：用 `useRoute().params`；动态段如 `[id]` 对应 `route.params.id`。
- **元数据**：用 `definePageMeta({ layout, middleware, validate, ... })`；不在其中引用组件实例或响应式数据。
- **导航**：站内链接一律用 `<NuxtLink to="...">`，以利用预取与 SPA 切换。

```vue
<!-- app/pages/posts/[id].vue -->
<script setup lang="ts">
const route = useRoute()
const id = computed(() => route.params.id as string)
</script>
<template>
  <div>
    <h1>文章 {{ id }}</h1>
    <NuxtLink to="/">返回首页</NuxtLink>
  </div>
</template>
```

## 5. 数据请求

- **首屏 / SEO 相关**：使用 `useFetch` 或 `useAsyncData`，在 setup 顶层 `await`，以利用服务端请求与 payload 脱水，避免重复请求与水合异常。
- **仅客户端、事件驱动**：使用 `$fetch`；若需和 SSR 复用同一数据，用 `useAsyncData` + 自定义 fetcher。
- **状态**：必须处理 `pending` / `status`、成功与 `error`，模板中避免未定义引用。

```vue
<script setup lang="ts">
const { data, pending, error } = await useFetch<{ message: string }>('/api/hello')
</script>
<template>
  <div>
    <p v-if="pending">加载中…</p>
    <p v-else-if="error">加载失败</p>
    <p v-else>{{ data?.message }}</p>
  </div>
</template>
```

- **key**：同一接口在不同页面/参数下需区分缓存时，为 `useAsyncData` 指定明确 key（如 `'hello'`、`` `posts:${id}` ``）。
- **服务端 API 路径**：相对路径 `/api/xxx` 在服务端会经 Nitro 代理，可直接 `useFetch('/api/xxx')`。

## 6. 服务端 API（server/api/）

- 使用 `defineEventHandler`；返回可序列化 JSON；如需区分方法，用 `*.get.ts`、`*.post.ts` 或事件内 `event.method` 判断。
- 为返回体定义类型，并在前端 `useFetch<ResponseType>` 或 `$fetch<ResponseType>` 中使用。

```ts
// server/api/hello.get.ts
interface HelloResponse {
  message: string
}
export default defineEventHandler((): HelloResponse => ({
  message: 'Hello from Nuxt API!',
}))
```

动态路径示例：

```ts
// server/api/posts/[id].get.ts
export default defineEventHandler((event) => {
  const id = getRouterParam(event, 'id')
  if (!id) throw createError({ statusCode: 400 })
  return { id, title: `Post ${id}` }
})
```

## 7. 配置使用

- **构建时、非敏感**：`app/app.config.ts` + `useAppConfig()`。
- **运行时、可被环境变量覆盖**：`nuxt.config.ts` 的 `runtimeConfig` + `useRuntimeConfig()`；仅 `runtimeConfig.public` 与 `runtimeConfig.app` 暴露到客户端。
- 敏感信息只放在服务端可访问的 key 中，不写入 `public`。

## 8. 错误与边界

- 全局错误：在 `app/error.vue` 中接收 `error`，提供友好提示与返回入口。
- 接口错误：在 `useFetch` / `useAsyncData` 的 `error` 或 `status === 'error'` 时在模板中展示明确提示，必要时配合 `clear` 或 `refresh` 重试。

上述模式与 `doc/开发计划.md` 及 Nuxt 4 官方文档一致，可按需在项目中复制、裁剪为具体实现。
