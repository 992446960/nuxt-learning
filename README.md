# Nuxt Learning

本仓库用于 Nuxt 学习，所有学习项目均放在 `projects/` 下，每个子目录为可独立运行的 Nuxt 应用。规范、开发计划与任务日志集中在根目录 `doc/` 中。

---

## 目录结构

```
nuxt-learning/
├── README.md                 # 本文件：仓说明、项目索引、运行方式
├── doc/                      # 仓库级文档
│   ├── 开发计划.md            # 当前对应「官网项目」的完整开发计划
│   └── logs/                 # 任务日志，按日追加
│       └── YYYY-MM-DD.md
├── projects/                 # 所有学习项目
│   └── 01-official-website/  # 第一个项目：Nuxt 4 官网示例（规划中）
├── .cursor/
│   └── skills/
│       └── nuxt-developer/   # 全仓共享的 Nuxt 开发规范与技能
└── .gitignore / .nvmrc
```

| 路径 | 说明 |
|------|------|
| `doc/` | 仓库级文档：开发计划、学习路线、任务日志。 |
| `doc/logs/` | 按日记录任务与变更，格式见项目规范中的「任务日志」。 |
| `projects/` | 各学习项目独立目录，按 `01-xxx`、`02-xxx` 编号。 |
| `.cursor/skills/nuxt-developer/` | Nuxt 开发规范、目录约定、模式与自检清单，可供 Cursor 规则或 @ 引用。 |

---

## 项目列表

| 项目 | 路径 | 说明 | 运行方式 |
|------|------|------|----------|
| 官网示例 | `projects/01-official-website/` | Nuxt 4 官网模板示例：布局、路由、数据请求、服务端 API。 | 进入该目录后执行 `npm install`、`npm run dev`，详见该项目内 README。 |

开发计划与阶段拆解见：[doc/开发计划.md](doc/开发计划.md)。

---

## 规范与日志

- **类型与代码**：TypeScript 严格模式、Composition API + `<script setup>`、数据驱动 UI（列表/表格/表单项 ≥3 项时用 config + 遍历）。
- **提交**：Conventional Commits，格式 `\<type\>(<scope>): <subject>`，Subject 简体中文、祈使句。
- **任务日志**：每完成具体任务后，在 `doc/logs/YYYY-MM-DD.md` 追加记录（若文件不存在则创建），格式见仓库协作规范中的「任务日志」。
- **Nuxt 开发规范**：以 `.cursor/skills/nuxt-developer/` 为准，包含目录结构、命名与模式约定。

---

## 环境要求

- **Node**：20+（建议使用 LTS）。
- **包管理**：以 npm 为主，文档中会兼容 pnpm / yarn 命令。
- **Nuxt**：以 [Nuxt 4.x 官方文档](https://nuxt.com/docs/4.x/getting-started/installation) 为基准。

---

## 快速开始

1. 克隆本仓库并进入根目录。
2. 进入目标项目：`cd projects/01-official-website/`。
3. 安装依赖并启动开发服务：

   ```bash
   npm install
   npm run dev
   ```

4. 按终端提示在浏览器访问（默认多为 `http://localhost:3000`）。

官网项目的详细目标、阶段与文件清单见 [doc/开发计划.md](doc/开发计划.md)。
