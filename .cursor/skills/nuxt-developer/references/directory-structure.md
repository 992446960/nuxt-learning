# Nuxt 4 目录结构约定

本文件约定 Nuxt 4 默认源码目录及本项目推荐结构。新建或移动文件时须据此落点与命名。

## 1. 根目录与 Nuxt 文件

- `nuxt.config.ts`：Nuxt 主配置，唯一入口；环境覆盖用 `$production` / `$development` / `$env`。
- `tsconfig.json`：由 Nuxt 生成或扩展，一般不手改根配置。
- `.nuxtignore`：构建时忽略根目录下指定文件。

## 2. app/ 目录（默认源码目录）

Nuxt 4 以 `app/` 为默认源码目录，与 Nuxt 3 根下 `pages/` 等不同。

| 路径 | 用途 | 约定 |
|------|------|------|
| `app/app.vue` | 应用入口 | 使用 `<NuxtLayout>`、`<NuxtPage />`，可选 `<NuxtLoadingIndicator />`；单根或包裹 div。 |
| `app/app.config.ts` | 构建时公共配置 | `defineAppConfig({ ... })`，通过 `useAppConfig()` 读取；不可用环境变量覆盖。 |
| `app/error.vue` | 全局错误页 | 接收 `error` prop，提供统一错误展示与返回入口。 |
| `app/assets/` | 需构建的静态资源 | 图片、字体等；通过 `~/assets/` 或导入使用。 |
| `app/components/` | 自动导入组件 | 组件文件 PascalCase（如 `AppHeader.vue`）；无需手写 import。 |
| `app/composables/` | 可复用逻辑 | 以 `use` 开头命名；自动导入。 |
| `app/layouts/` | 布局组件 | `default.vue` 为默认；用 `<slot />` 承接页面内容。 |
| `app/middleware/` | 路由中间件 | 文件名即中间件名（kebab-case）；`.global.ts` 为全局。 |
| `app/pages/` | 文件系统路由 | 每文件对应一路由；动态段用 `[id].vue`、可选用 `[[slug]].vue`。 |
| `app/plugins/` | Vue/应用插件 | 在应用创建时执行；区分 client/server 可用 `.client.ts` / `.server.ts`。 |
| `app/utils/` | 工具函数 | 纯函数或与请求无关的辅助；自动导入。 |

**页面单根**：`app/pages/` 下组件必须单根元素，否则客户端路由过渡会异常；HTML 注释也算一根。

## 3. server/ 目录

| 路径 | 用途 | 约定 |
|------|------|------|
| `server/api/` | API 路由 | 文件即路径；`hello.get.ts` → GET `/api/hello`，`user/[id].get.ts` → GET `/api/user/:id`。 |
| `server/routes/` | 服务端路由 | 如 sitemap、robots 等，非 JSON API 时使用。 |
| `server/middleware/` | 服务端中间件 | 在任意服务端路由之前执行。 |
| `server/plugins/` | Nitro 插件 | 服务端生命周期钩子。 |
| `server/utils/` | 服务端工具 | 仅在 server 上下文中使用。 |

**API 命名**：`*.get.ts`、`*.post.ts` 等显式 HTTP 方法后缀优先；无后缀时在 `defineEventHandler` 内根据 `event.method` 分支。

## 4. public/ 与 types/

- **public/**：原样提供，不经过构建；适合 favicon、robots.txt、已有固定文件名资源。
- **types/**：共享 TypeScript 类型定义；可被 `app/`、`server/` 引用；模块私有类型可与实现同文件。

## 5. 本项目推荐最小集（与开发计划一致）

```
app/
├── app.vue
├── app.config.ts    # 可选
├── error.vue        # 可选
├── assets/
├── components/      # 如 AppHeader.vue, AppFooter.vue
├── composables/     # 按需
├── layouts/
│   └── default.vue
├── pages/
│   ├── index.vue
│   ├── about.vue
│   └── posts/
│       └── [id].vue
├── plugins/         # 按需
└── utils/           # 按需
server/
└── api/
    └── hello.get.ts
public/
doc/
├── 开发计划.md
└── logs/
    └── YYYY-MM-DD.md
```

新建文件时优先落入上述结构；新增目录或层级需与 `doc/开发计划.md` 中「目录结构计划」对齐。

**与开发计划对应**：目录结构计划见 `doc/开发计划.md` 第 4 节，文件创建清单与实施顺序见第 6 节，阶段与任务拆解见第 5 节。
