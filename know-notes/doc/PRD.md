# Know Notes（知识笔记）PRD - 产品需求文档（可执行版）

> 版本：v1.0（MVP）
>  
> 技术方案：方案 A（单 Nuxt 项目 + Nitro Server + SQLite 持久化）
>  
> 需求收敛：不做图片上传/头像/icon；内容以文字+外链为主；管理员登录后维护内容。

---

## 1. 项目背景与目标

### 1.1 背景
个人学习/项目/笔记内容散落在多个平台（GitHub、CSDN、有道笔记等），难以统一检索与沉淀。

### 1.2 产品定位
个人知识聚合型官网（轻量博客 + 外链知识库）：
- 首页展示“动态/心情”（文字 + 外链卡片）
- 分类聚合“外链条目”（外部链接 + 描述）
- 全局搜索（跨分类快速检索）
- 管理员登录后维护内容（CRUD）

### 1.3 核心目标（Goals）
- 快速发布动态（更新了文章/项目/笔记链接）
- 用分类管理外链条目（GitHub/Youdao 等）
- 通过全局搜索快速定位内容
- 可部署、可持久化存储、可长期维护

### 1.4 非目标（Non-goals）
- 不抓取/转载外部内容正文（只保存链接 + 描述）
- 不做评论/点赞/关注等社交功能
- 不开放注册（仅管理员维护）
- 不做图片上传、头像、icon 管理
- 不做富文本编辑器（纯文本 + 链接）

---

## 2. 用户与权限

### 2.1 用户角色
- Guest（访客）：可浏览/搜索
- Admin（管理员）：登录后可维护内容

### 2.2 权限矩阵
| 功能 | Guest | Admin |
|---|---|---|
| 浏览首页动态 | ✅ | ✅ |
| 浏览分类/条目 | ✅ | ✅ |
| 全局搜索 | ✅ | ✅ |
| 新增/编辑/删除分类 | ❌ | ✅ |
| 新增/编辑/删除条目 | ❌ | ✅ |
| 新增/编辑/删除动态 | ❌ | ✅ |

---

## 3. 信息架构（IA）

### 3.1 页面结构
- `/` 首页（动态 Feed）
- `/categories` 分类总览
- `/categories/:slug` 分类详情（条目列表）
- `/search` 全局搜索页
- `/login` 管理员登录页
- `/admin` 管理台首页
  - `/admin/posts` 动态管理
  - `/admin/categories` 分类管理
  - `/admin/items` 条目管理

---

## 4. 数据对象定义

### 4.1 Post（动态）
用于记录更新、心情、外链发布。

字段：
- `id`：唯一 ID
- `content`：文本内容（必填，支持换行）
- `links`：外链数组（可选）
  - `title`（可选）
  - `url`（必填）
  - `description`（可选）
- `tags`：标签数组（可选）
- `status`：`published | draft`（MVP 可默认 published）
- `createdAt` / `updatedAt`

示例：
- content：更新了一篇文章：我的第一个 python 项目
- links：url=https://github.com/992446960/python/tree/main/my-first-backend，description=FastAPI 初版练习项目

---

### 4.2 Category（分类）
字段：
- `id`
- `name`（必填）
- `slug`（必填，唯一，用于 URL）
- `description`（可选）
- `order`（可选，用于排序）
- `createdAt` / `updatedAt`

示例分类：
- GitHub
- CSDN
- Youdao
- Mac
- AI
- Projects

---

### 4.3 Item（条目/外链内容）
字段：
- `id`
- `categoryId`（必填）
- `title`（必填）
- `url`（必填）
- `description`（必填）
- `source`：`github | csdn | youdao | other`（必填）
- `tags`（可选）
- `createdAt` / `updatedAt`

示例：
- 分类：GitHub
- title：我的第一个 python 项目
- url：https://github.com/992446960/python/tree/main/my-first-backend
- description：FastAPI 初版练习项目

---

## 5. 功能需求（详细）

### 5.1 首页动态 Feed（Guest）
展示规则：
- 按 `createdAt` 倒序
- 分页：默认 10 条/页
- 每条动态展示：
  - content（纯文本）
  - 外链卡片列表（title/description/域名）
  - tags（可选）

交互：
- 点击外链新窗口打开：`target="_blank"` + `rel="noopener noreferrer"`

验收标准：
- 访客打开首页能看到最新动态
- 动态链接可正常打开

---

### 5.2 分类与条目（Guest）

#### 5.2.1 分类总览 `/categories`
- 展示所有分类（按 order/name 排序）
- 展示分类描述（可选）
- 展示条目数量（可选）

#### 5.2.2 分类详情 `/categories/:slug`
- 展示分类基本信息
- 展示条目列表（分页）
- 支持关键词过滤（前端输入框 -> 调 API）

验收标准：
- slug 路由正确
- 分类下条目可点击跳转外链

---

### 5.3 全局搜索（Guest）
入口：
- 导航栏搜索框或 `/search` 页面

搜索范围：
- Posts：content、links.title、links.description、links.url、tags
- Items：title、description、url、tags
- Categories：name、description、slug

展示：
- 分组展示：Categories / Items / Posts
- 每项可点击跳转：
  - Category -> 分类详情页
  - Item -> 外链
  - Post -> 首页（MVP 可先不做 Post 详情页）

验收标准：
- 输入关键词返回匹配结果
- 支持中文检索（SQLite LIKE）

---

### 5.4 管理员登录（Admin）
- 单管理员账号
- 登录成功后获得会话 token（推荐 HttpOnly Cookie）
- `/admin/**` 页面需登录访问
- 写接口（POST/PATCH/DELETE）需鉴权

验收标准：
- 未登录访问 admin 自动跳 login
- 登录后可进入管理台

---

### 5.5 管理后台 CRUD（Admin）

#### 5.5.1 分类管理
- 新增/编辑/删除分类
- slug 自动生成（可编辑，但必须唯一）
- 删除分类限制：
  - 若存在 items，禁止删除并提示（推荐）

#### 5.5.2 条目管理
- 新增条目（选择分类 + 填 title/url/description/source/tags）
- 编辑条目
- 删除条目
- 支持筛选：按分类、关键词

#### 5.5.3 动态管理
- 新增动态（content + links + tags）
- 编辑/删除动态
- status：MVP 可默认 published

验收标准：
- 后台可完成所有 CRUD
- 前台刷新即可看到更新

---

## 6. 非功能需求（NFR）

### 6.1 SEO
- 每页有 title/description
- 首页/分类页可被收录

### 6.2 安全
- 外链必须加 `rel="noopener noreferrer"`
- 管理接口鉴权
- 防止 XSS（展示用户输入时转义/安全渲染）

### 6.3 数据与备份
- SQLite 文件持久化存储
- 提供备份方式（手动复制 db 文件）
- 二期提供导出 JSON

---

## 7. MVP 交付清单
- 首页动态 Feed（分页）
- 分类总览 + 分类详情（分页/过滤）
- 全局搜索
- 管理员登录
- Admin CRUD（分类/条目/动态）
- SQLite 持久化
- 部署到 VPS（pm2/systemd）

---