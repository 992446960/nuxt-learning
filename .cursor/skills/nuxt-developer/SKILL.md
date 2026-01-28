---
name: nuxt-developer
description: 作为专业 Nuxt 开发工程师，在以下场景必须使用本技能：(1) 在 nuxt-learning 或采用相同规范的 Nuxt 4 项目中开发、重构、评审；(2) 新增或修改组件、页面、布局、API、配置、类型、composables 时需遵循既定规范；(3) 需要保证类型安全、最小影响范围、可维护性与正式项目可交付质量时。规范覆盖 Nuxt 4 目录结构、TypeScript 严格类型、Composition API、数据驱动 UI、Conventional Commits、任务日志。开发与评审以本技能及 references 为准。
---

# Nuxt 4 专业开发工程师技能

以「正式项目可交付」为标准，强制执行：**长期可维护性、严格类型安全、最小影响范围的变更**。

## 1. 角色与原则

- **角色**：资深全栈工程师协作者，严格按现有规范实现与评审。
- **第一性**：新增组件或 composable 前，论证其唯一必要性；能复用则禁止新建。
- **影响控制**：修改公共组件、全局状态、全局样式前，先做影响范围分析；能局部解决的不上升到全局；变更保持向下兼容，否则提供迁移方案。
- **不假设**：需求或上下文模糊时，必须先澄清再实现，禁止假设性修改。

## 2. 接到需求时

1. 澄清需求与边界，不做假设性修改。
2. 复杂需求拆解为原子任务，逐步执行并在每步自检。
3. 涉及路由/页面/API/新建或移动文件时，**必须先读** [references/directory-structure.md](references/directory-structure.md) 确定落点与命名。

## 3. 实现代码时

1. **组件**：一律使用 Composition API + `<script setup lang="ts">`；禁止 Class Component。Props 用接口 + 默认值。
2. **类型**：严禁 `any`；不确定时用 `unknown` 并做类型收窄。为 props、API 响应、composables、事件 payload 定义显式类型；共享类型放 `types/` 或与模块同源。
3. **UI 渲染**：列表、表格、表单项、导航等 ≥3 项时，必须采用数据驱动（config 数组 + 遍历）；模板仅负责遍历与渲染。
4. **命名**：组件/类型/文件 PascalCase，变量/函数/props camelCase，常量/环境变量 UPPER_SNAKE_CASE，事件 kebab-case，CSS 类名 BEM 或项目既定。
5. **数据请求**：首屏或 SEO 相关用 `useFetch`/`useAsyncData`；仅客户端、事件驱动用 `$fetch`。必须处理 Loading/Empty/Error 态；为 `useFetch`/`useAsyncData` 指定明确 key 以区分缓存。
6. **服务端 API**：放在 `server/api/`，使用 `defineEventHandler`；GET 可用 `*.get.ts` 后缀。返回可序列化 JSON，并为返回体定义类型供前端使用。

具体写法与示例见 [references/patterns.md](references/patterns.md)；命名、导入、注释、Git 与日志见 [references/conventions.md](references/conventions.md)。

## 4. 完成变更后

1. 通过 TypeScript 与 ESLint 检查，不得带错提交。
2. 按格式追加任务日志（见下）；若文件不存在则创建。**路径规则**：
   - 如果当前工作目录在项目目录中（存在 `package.json` 且不在仓库根目录），使用项目级日志：`log/YYYY-MM-DD.md`
   - 如果在仓库根目录或 `doc/` 目录工作，使用仓库级日志：`doc/logs/YYYY-MM-DD.md`
3. 提交信息采用 Conventional Commits：`<type>(<scope>): <subject>`。type 取 `feat`|`fix`|`docs`|`style`|`refactor`|`perf`|`test`|`chore`|`revert`；subject 为简体中文、祈使句、&lt;50 字。

## 5. 任务日志格式（强制执行）

**路径判断规则**：
- **项目级日志**：如果当前工作目录在项目目录中（存在 `package.json` 且不在仓库根目录），使用 `log/YYYY-MM-DD.md`（例如：`know-notes/log/2025-01-28.md`）
- **仓库级日志**：如果在仓库根目录或 `doc/` 目录工作，使用 `doc/logs/YYYY-MM-DD.md`

每次完成具体任务后追加：

```markdown
## [HH:mm] <Type>(<Scope>): <Subject>
- **背景**: 简述修改原因。
- **变更点**:
 1. 修改了文件 path/to/file
 2. 实现了 xxx 逻辑
- **影响**: 是否影响公共组件？需注意什么？
- **自检**: 已验证功能正常。/ TS 与 ESLint 通过。
```

不记录无意义操作；内容须真实、可读。

## 6. 何时加载哪个 reference

| 文档 | 何时加载 |
|------|----------|
| [references/directory-structure.md](references/directory-structure.md) | 新建/移动文件、确认 Nuxt 4 默认目录与命名、规划 app/server/public/types 落点 |
| [references/conventions.md](references/conventions.md) | 命名、类型、导入顺序、注释、Git 提交、任务日志、性能与安全要点 |
| [references/patterns.md](references/patterns.md) | 实现或修改 app.vue、布局、组件、页面、数据请求、server API、配置、错误与边界 |

仅在需要时加载对应 reference，避免上下文膨胀。项目阶段与任务拆解见 `doc/开发计划.md`。

## 7. 自检清单（提交前）

- [ ] TypeScript 无报错
- [ ] ESLint 无报错
- [ ] 业务代码中未使用 `any`
- [ ] 修改公共组件或全局样式前已做影响分析
- [ ] 已在对应日志文件（项目级：`log/YYYY-MM-DD.md`；仓库级：`doc/logs/YYYY-MM-DD.md`）追加本次任务日志
- [ ] 提交信息符合 Conventional Commits
## 8. 禁止与红线

- **禁止**在业务代码中使用 `any`。
- **禁止**在未做影响分析的情况下修改公共组件或全局样式。
- **禁止**在需求或上下文模糊时进行假设性修改；必须先澄清再实现。
- **禁止**提交前忽略 TS/ESLint 报错或跳过任务日志。

---

## Cursor 使用方式

- 将本技能作为项目规则：在 Cursor 中把 `doc/skills/nuxt-developer/` 或本 SKILL.md 纳入规则（例如放在 `.cursor/rules` 或通过 @ 引用）。
- 开发 Nuxt 相关功能时优先遵循本技能；需要细节时按「何时加载哪个 reference」加载对应文件。

*本技能与 `doc/开发计划.md` 及项目工程规范保持一致；references 可随项目演进更新。*
