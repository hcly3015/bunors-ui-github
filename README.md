# BUNORS · 极光导航空间

基于 Vue 3 + TypeScript + Vite 构建的极光主题个人导航空间。

## 功能特性

- **极光视觉主题**：深色渐变背景配合卡片光晕与动态交互动效。
- **多引擎搜索**：支持「站内直达」实时筛选导航卡片，以及 Google、Bing、GitHub 快捷搜索跳转。
- **精选导航入口**：通过 `navItems` 数组集中管理站点卡片（标题、描述、域名、标签、主题色与图标）。
- **实时时钟与问候**：自动根据当前时间展示问候语与实时时间。
- **环境变量支持**：内置 `.env`、`.env.development`、`.env.production` 与强类型 `ImportMetaEnv`。

## 项目结构

```text
bunors-ui-github/
├── .vscode/
│   └── settings.json        # 工作区设置与文件嵌套 (fileNesting) 配置
├── src/
│   ├── views/
│   │   └── index.vue        # 导航主页（站点配置、搜索、时钟）
│   ├── App.vue              # 根组件
│   ├── main.ts              # 应用入口
│   ├── style.css            # 全局样式
│   └── vite-env.d.ts        # Vite 环境变量类型声明 (ImportMetaEnv)
├── .env                     # 通用环境变量
├── .env.development         # 开发环境变量
├── .env.production          # 生产环境变量
├── index.html               # HTML 入口
├── package.json             # 依赖与脚本配置
├── tsconfig.json            # TypeScript 配置
└── vite.config.ts           # Vite 构建与开发服务器配置
```

## 环境变量配置

项目使用 Vite 标准 `.env*` 文件管理环境变量，并在 `src/vite-env.d.ts` 中提供类型提示：

| 变量名 | 说明 | 默认值 |
| --- | --- | --- |
| `VITE_APP_TITLE` | 应用标题 | `BUNORS · 极光导航空间` |
| `VITE_BASE` | 部署基础路径 | `/` |
| `VITE_API_BASE` | 接口基础路径（预留） | `/api/v1` |
| `VITE_ALLOWED_HOSTS` | Vite `server.allowedHosts` / `preview.allowedHosts` 允许的域名（逗号分隔） | `kian.dns.ge,localhost,127.0.0.1` |

## `kian.ddns.ge` 配置说明

1. **导航入口**：已在 `src/views/index.vue` 的 `navItems` 中配置 `kian.ddns.ge`（`id: 'kian-ddns'`，`url: 'https://kian.ddns.ge/'`）。
2. **域名访问白名单**：已在 `.env` 的 `VITE_ALLOWED_HOSTS` 中加入 `kian.ddns.ge`，并在 `vite.config.ts` 中通过 `loadEnv` 读取后注入 `server.allowedHosts` 与 `preview.allowedHosts`，确保通过 `kian.ddns.ge` 访问开发或预览服务时不会被 Vite Host 校验拦截。

## 游戏空间模块 (`src/views/games/`)

- **入口切换**：顶部 HUD 按钮与首页「游戏空间」卡片均可触发站内导航，通过 `window.location.hash`（`#games`、`#games/christmas-tree`、`#games/2048`、`#games/memory-match`）在首页与 `GameHub.vue` 之间无缝切换。
- **内置玩法**：
  - `ChristmasTree.vue`：圣诞树特效舞台
  - `Game2048.vue`：霓虹 2048
  - `MemoryMatch.vue`：圣诞记忆翻牌

## 开发、构建与部署

```bash
# 安装依赖
pnpm install

# 启动开发服务器（默认端口 5566）
pnpm dev

# 类型检查并构建生产产物
pnpm build

# 本地预览生产构建产物（端口 5566）
pnpm preview
```

构建完成后，将 `dist/` 目录部署至静态托管服务（如 Nginx、Vercel、Cloudflare Pages 等）即可。若部署在子路径下，请同步修改 `.env.production` 中的 `VITE_BASE`。
