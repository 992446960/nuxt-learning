

# Know Notes（知识笔记）TECH SPEC - 开发设计文档（可执行版）

> 版本：v1.0（MVP）
>
> 方案：Nuxt 单体（含 Nitro Server）+ SQLite 持久化
>
> 目标：实现一个个人博客/知识聚合官网：动态（文字+外链）、分类外链条目、全局搜索、管理员登录后维护（CRUD）。

---

## 1. 总体架构

### 1.1 约束与边界
- **只使用一个 Nuxt 项目**：前端页面 + Nitro `server/api`。
- **不做图片上传/头像/icon**。
- 内容以 **纯文本 + 外链** 为主（链接可带描述）。
- 数据持久化使用 **SQLite 文件**（必须部署在可持久化磁盘环境，如 VPS）。

### 1.2 模块划分
- **Public Web（访客）**：首页动态、分类页、搜索页。
- **Admin Console（管理员）**：登录、分类/条目/动态管理。
- **Nitro API**：鉴权、CRUD、搜索。
- **SQLite**：单文件数据库。

---

## 2. 技术栈

- Nuxt：Vue 3 + `<script setup>`
- Nitro：Nuxt 内置 Server API（`server/api/*`）
- DB：SQLite（文件持久化）
- SQLite Driver：`better-sqlite3`（同步 API，稳定、简单）
- Auth：JWT（HS256）+ HttpOnly Cookie（推荐）
- Search：MVP 使用 SQL `LIKE`（二期可升级 SQLite FTS5）

---

## 3. 目录结构（强制约定）

```txt
know-notes/
├─ app.vue
├─ nuxt.config.ts
├─ pages/
│  ├─ index.vue
│  ├─ categories/
│  │  ├─ index.vue
│  │  └─ [slug].vue
│  ├─ search.vue
│  ├─ login.vue
│  └─ admin/
│     ├─ index.vue
│     ├─ posts.vue
│     ├─ categories.vue
│     └─ items.vue
├─ components/
│  ├─ SiteHeader.vue
│  ├─ SiteFooter.vue
│  ├─ SearchBox.vue
│  ├─ PostCard.vue
│  └─ ItemCard.vue
├─ server/
│  ├─ db/
│  │  ├─ index.ts
│  │  └─ migrate.ts
│  ├─ utils/
│  │  ├─ auth.ts
│  │  ├─ validate.ts
│  │  └─ slug.ts
│  └─ api/
│     ├─ auth/
│     │  ├─ login.post.ts
│     │  ├─ logout.post.ts
│     │  └─ me.get.ts
│     ├─ posts/
│     │  ├─ index.get.ts
│     │  └─ index.post.ts
│     ├─ posts/[id].patch.ts
│     ├─ posts/[id].delete.ts
│     ├─ categories/
│     │  ├─ index.get.ts
│     │  └─ index.post.ts
│     ├─ categories/[id].patch.ts
│     ├─ categories/[id].delete.ts
│     ├─ items/
│     │  ├─ index.get.ts
│     │  └─ index.post.ts
│     ├─ items/[id].patch.ts
│     ├─ items/[id].delete.ts
│     └─ search.get.ts
└─ .env.example
```

---

## 4. 环境变量（必须提供）

创建 `.env.example`：

```env
DB_PATH=./.data/db.sqlite
JWT_SECRET=change_me_to_random
ADMIN_USERNAME=clare
ADMIN_PASSWORD=change_me
SITE_NAME=Night Notes
SITE_URL=http://localhost:3000
```

约束：
- `JWT_SECRET` 必须存在，否则启动失败。
- `ADMIN_USERNAME/ADMIN_PASSWORD` 仅用于**首次初始化**管理员（admin_users 表为空时）。

---

## 5. SQLite 持久化策略（关键）

### 5.1 DB 文件位置
- 开发环境默认：`./.data/db.sqlite`
- 生产环境（VPS 推荐）：`/var/lib/know-notes/db.sqlite`

> 注意：Vercel/Netlify 这类 Serverless 平台的文件系统通常不保证持久化，不适合作为 SQLite 写入存储。

### 5.2 启动迁移
在服务启动时执行 `migrate()`：
- 创建表（若不存在）
- 初始化管理员（若 admin_users 为空）

---

## 6. 数据模型与表结构（DDL）

### 6.1 表：categories
```sql
CREATE TABLE IF NOT EXISTS categories (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  slug TEXT NOT NULL UNIQUE,
  description TEXT DEFAULT '',
  "order" INTEGER DEFAULT 0,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
```

### 6.2 表：items
```sql
CREATE TABLE IF NOT EXISTS items (
  id TEXT PRIMARY KEY,
  category_id TEXT NOT NULL,
  title TEXT NOT NULL,
  url TEXT NOT NULL,
  description TEXT NOT NULL,
  source TEXT NOT NULL CHECK (source IN ('github','csdn','youdao','other')),
  tags TEXT NOT NULL DEFAULT '[]',
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

### 6.3 表：posts
```sql
CREATE TABLE IF NOT EXISTS posts (
  id TEXT PRIMARY KEY,
  content TEXT NOT NULL,
  links TEXT NOT NULL DEFAULT '[]',
  tags TEXT NOT NULL DEFAULT '[]',
  status TEXT NOT NULL DEFAULT 'published' CHECK (status IN ('published','draft')),
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
```

### 6.4 表：admin_users
```sql
CREATE TABLE IF NOT EXISTS admin_users (
  id TEXT PRIMARY KEY,
  username TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

说明：
- `tags`、`links` 采用 JSON 字符串存储（MVP 简化）。
- `links` JSON 结构：`[{"title": "", "url": "", "description": ""}]`。

---

## 7. API 设计（必须按此实现）

### 7.1 Auth
- `POST /api/auth/login`
  - body: `{ username: string, password: string }`
  - 成功：签发 JWT，写入 **HttpOnly Cookie**
  - resp: `{ ok: true }`
- `POST /api/auth/logout`
  - 清除 cookie
  - resp: `{ ok: true }`
- `GET /api/auth/me`
  - resp: `{ loggedIn: boolean, username?: string }`

### 7.2 Categories
- `GET /api/categories`
  - resp: `Category[]`
- `POST /api/categories`（鉴权）
  - body: `{ name, slug?, description?, order? }`
- `PATCH /api/categories/:id`（鉴权）
- `DELETE /api/categories/:id`（鉴权）
  - 若该分类下存在 items：返回 `409 Conflict`

### 7.3 Items
- `GET /api/items?categorySlug=&q=&page=&pageSize=`
  - resp: `{ list: Item[], total: number }`
- `POST /api/items`（鉴权）
  - body: `{ categoryId, title, url, description, source, tags? }`
- `PATCH /api/items/:id`（鉴权）
- `DELETE /api/items/:id`（鉴权）

### 7.4 Posts
- `GET /api/posts?page=&pageSize=`
  - resp: `{ list: Post[], total: number }`
- `POST /api/posts`（鉴权）
  - body: `{ content, links?, tags?, status? }`
- `PATCH /api/posts/:id`（鉴权）
- `DELETE /api/posts/:id`（鉴权）

### 7.5 Search
- `GET /api/search?q=keyword`
  - resp:
```json
{
  "categories": [],
  "items": [],
  "posts": []
}
```

---

## 8. 鉴权实现（推荐标准）

### 8.1 JWT
- 算法：HS256
- payload 建议：
  - `sub`：admin user id
  - `username`
  - `iat` / `exp`

### 8.2 Cookie
- Cookie 名：`kn_token`（可自定义）
- 属性：`HttpOnly`、`SameSite=Lax`
- 生产环境：`Secure=true`

### 8.3 API 鉴权工具
在 `server/utils/auth.ts` 实现：
- `signToken(payload)`
- `verifyToken(token)`
- `requireAdmin(event)`：读取 cookie，校验 token，不通过抛 `401`

---

## 9. 搜索实现（MVP：LIKE）

### 9.1 查询规则
- Categories：`name LIKE ? OR description LIKE ? OR slug LIKE ?`
- Items：`title LIKE ? OR description LIKE ? OR url LIKE ? OR tags LIKE ?`
- Posts：`content LIKE ? OR links LIKE ? OR tags LIKE ?`

### 9.2 安全要求
- 必须使用**参数化查询**，避免 SQL 注入。
- `q` 为空时返回空结果。

### 9.3 二期升级（可选）
- SQLite FTS5：更强的全文检索与排名。

---

## 10. 前端页面实现约束

### 10.1 页面职责
- `/`：展示 posts（分页）
- `/categories`：展示 categories
- `/categories/[slug]`：展示 items（分页、q 过滤）
- `/search`：展示搜索结果（分组）
- `/login`：管理员登录
- `/admin/*`：后台 CRUD

### 10.2 SEO
- `nuxt.config.ts`：全局 titleTemplate + 默认 description
- 各页面：`useHead` 设置页面 title/description

### 10.3 外链安全
所有外链必须：
- `target="_blank"`
- `rel="noopener noreferrer"`

---

## 11. 管理端路由保护

实现 route middleware（建议）：
- `middleware/admin.global.ts`：
  - 访问 `/admin/**` 时请求 `/api/auth/me`
  - 未登录则跳转 `/login`

---

## 12. 部署说明（VPS 推荐）

### 12.1 构建
```bash
npm run build
```

### 12.2 启动
```bash
node .output/server/index.mjs
```

### 12.3 使用 pm2（推荐）
```bash
pm2 start .output/server/index.mjs --name know-notes
pm2 save
pm2 startup
```

### 12.4 DB 目录（生产）
```bash
sudo mkdir -p /var/lib/know-notes
sudo chown -R $USER /var/lib/know-notes
```

设置环境变量：
```bash
export DB_PATH=/var/lib/know-notes/db.sqlite
```

---

## 13. 备份策略（MVP）

- 定期复制 SQLite 文件：`db.sqlite`
- 建议每周至少一次备份（可手动/脚本）
- 二期可增加导出 JSON 的管理接口

---

## 14. 给 AI 编辑器的实现任务描述（可复制）

```text
实现 Know Notes（Nuxt 单体 + Nitro + SQLite）：

1) 使用 Nuxt（Vue3 script setup）创建项目结构。
2) 使用 better-sqlite3 实现 SQLite 连接，支持 DB_PATH 环境变量。
3) 服务启动时 migrate：创建 categories/items/posts/admin_users 表。
4) 初始化管理员：读取 ADMIN_USERNAME/ADMIN_PASSWORD，若 admin_users 为空则创建并 hash 密码。
5) 实现 Auth API：login/logout/me，JWT 写入 HttpOnly Cookie。
6) 实现 categories/items/posts 的 CRUD API（写操作 requireAdmin 鉴权）。
7) 实现 /api/search?q=：使用 LIKE 搜索 categories/items/posts。
8) 实现页面：
   - / 首页动态列表（posts）
   - /categories 分类列表
   - /categories/[slug] 分类条目
   - /search 搜索页
   - /login 登录页
   - /admin/posts /admin/categories /admin/items 管理 CRUD
9) 不实现图片上传/头像/icon。
10) 所有外链新窗口打开并加 rel="noopener noreferrer"。
11) 提供 README + .env.example（启动、部署、备份说明）。
```