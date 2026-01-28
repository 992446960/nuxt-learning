# 代码与工程规范

本文件约定命名、类型、导入、注释、Git 与任务日志的细则。实现与评审均须符合。

## 1. 命名约定

| 对象 | 规范 | 示例 |
|------|------|------|
| 组件、类型、文件名 | PascalCase | `AppHeader.vue`、`UserProfile.ts` |
| 变量、函数、props | camelCase | `userId`、`getUserById` |
| 常量、环境变量 | UPPER_SNAKE_CASE | `API_BASE`、`NUXT_PUBLIC_*` |
| 事件名（Vue） | kebab-case | `@update:name`、`@submit` |
| CSS 类名 | BEM 或项目既定 | `block__element--modifier` |
| 路由中间件文件 | kebab-case | `auth.global.ts`、`some-middleware.ts` |

## 2. TypeScript 类型安全（红线）

- **严禁使用 `any`**。不确定时用 `unknown` 并做类型收窄。
- 为以下对象定义显式类型：
  - 组件 props（含默认值）
  - API 响应与请求体
  - composables 参数与返回值
  - 事件 payload
- 共享类型放在 `types/` 或通过 `shared/` 在 app 与 server 间复用；模块私有类型与实现同源。
- 优先用 `interface` 描述对象结构。

## 3. 导入与文件组织

- **导入顺序**：第三方库 → 项目绝对路径（`~/`、`#imports` 等）→ 相对路径。
- **单一职责**：一个文件只做一个核心任务；复杂逻辑抽到 composables 或 utils。
- **清理**：移除未使用的 import 与死代码；临时代码标 `// TODO:`，技术债标 `// FIXME:`。
- **注释**：复杂逻辑写 JSDoc；公开 API 注明用途、参数与返回值。

## 4. Vue / Nuxt 特定

- **组件**：一律使用 Composition API + `<script setup lang="ts">`。
- **逻辑复用**：业务逻辑抽到 composables（`useXxx`）；复杂计算用 `computed`，避免模板内复杂表达式。
- **模板**：`v-for` 必须绑定稳定 `key`；列表/表格/表单项等 ≥3 项时采用数据驱动（config 数组 + 遍历）。
- **Composables 调用时机**：在 setup、Nuxt plugin、route middleware 等「正确上下文」内同步调用；避免在无关异步回调中直接调用需 Nuxt 上下文的 composable（如 `useRuntimeConfig`）。

## 5. Git 提交（Conventional Commits）

- 格式：`<type>(<scope>): <subject>`。
- **type**：`feat` | `fix` | `docs` | `style` | `refactor` | `perf` | `test` | `chore` | `revert`。
- **scope**：可选，模块或目录，如 `pages`、`api`、`layout`。
- **subject**：简体中文、祈使句、&lt;50 字；不写句号。
- **body**（可选）：复杂变更时在标题下空一行，用 `-` 列动机与细节。

示例：

```
feat(pages): 增加文章详情页与动态路由
fix(api): 修复 hello 接口在 GET 下的类型推断
docs(readme): 补充快速开始与环境要求
```

## 6. 任务日志（doc/logs/YYYY-MM-DD.md）

## 6. 任务日志

**路径判断规则**：
- **项目级日志**：如果当前工作目录在项目目录中（存在 `package.json` 且不在仓库根目录），使用 `log/YYYY-MM-DD.md`（例如：`know-notes/log/2025-01-28.md`）
- **仓库级日志**：如果在仓库根目录或 `doc/` 目录工作，使用 `doc/logs/YYYY-MM-DD.md`

- **时机**：每完成一个具体任务或阶段性目标后追加，不记录无意义操作。
- **格式**：
n
## [HH:mm] <Type>(<Scope>): <Subject>
- **背景**: 为什么要做这次修改？
- **变更点**:
 1. 修改/新增了 X 模块（文件路径）
 2. 实现了 Y 逻辑
- **影响**: 是否影响公共组件？是否有破坏性？需注意什么？
- **自检**: 功能已验证 / TS 与 ESLint 通过 / 无未处理副作用。

- 内容须真实、可读，便于 Review 与回溯。

## 7. 性能与安全（简要）

- **渲染**：避免不必要的重渲染；大列表考虑虚拟滚动或分页。
- **加载**：组件/路由懒加载，资源按需引入。
- **高频事件**：Resize、Scroll、Input 等做防抖或节流。
- **状态**：接口与页面须处理 Loading、Empty、Error 态，防止白屏。
- **数据**：禁止明文硬编码敏感信息；前后端均做必要校验。
- **a11y**：语义化 HTML；交互元素提供 `aria-label`；图片提供 `alt`。
