# AGENTS.md — `jm-blog` 项目协作与运维规范

本文件供后续 Remote Agent 会话自动加载。所有沟通使用中文，先给结论再附验证证据，禁止编造未验证的结果。

## 1. 会话启动自检（必做）

1. **云端网络**：当前运行在云端沙箱，无法访问本地文件、本地代理（如 `127.0.0.1:10808`）或本地浏览器登录态；访问 GitHub / Vercel 直接使用云端网络，不要配置本地代理。
2. **先读核心文件**：进入仓库根目录后先阅读 `README.md`、`package.json`、`astro.config.mjs`、`src/consts.ts`、`src/content.config.ts`。
3. **验证基线构建**：执行 `npm ci && npm run build`，确认静态页面正常输出到 `dist/`（当前基线为 17 页）。若基线构建失败，立即停止新任务并报告错误，不在坏基线上叠改。

## 2. 项目事实

- **定位**：SAP FICO 顾问 / 独立开发者 JM 的个人品牌博客，中文为主，记录 AI 实战、工具实测与独立开发，并为自有项目做自然外链。
- **技术栈**：Astro 静态站（以 `package.json` 实际版本为准，当前为 `astro ^7.4.13`、`@astrojs/mdx`、`@astrojs/rss`、`@astrojs/sitemap`），零默认客户端 JS，支持明暗主题切换。
- **线上地址**：`https://jm-blog-zeta.vercel.app`
- **仓库与部署**：GitHub `Jimsnote/jm-blog`，push 到 `master` 后由 Vercel 自动构建部署（约 30～60 秒），构建命令 `npm run build`，输出目录 `dist`。
- **关键约束**：
  - `astro.config.mjs` 的 `site` 为正式域名（末尾不带 `/`），影响 canonical、RSS、OG 与 sitemap，**未经用户许可不得修改**。
  - `package.json` 中 `build` 脚本必须保持为 `astro build`，**禁止加回 `astro check`**（云端不装 devDependencies，会导致 Vercel 构建失败）。

## 3. 常用命令

```bash
npm ci              # 锁定版本安装依赖
npm run dev         # 启动开发服务器（http://localhost:4321）
npm run build       # 构建静态产物到 dist/（仅 astro build）
npm run preview     # 预览 dist/ 构建产物
```

## 4. 分支与发布红线

- **代码 / 样式 / 组件 / 配置类改动**：
  - 必须新建特性分支开发并提交 PR 到 `master`；
  - 等待 Vercel Preview 构建成功，并用预览链接自测通过；
  - 经用户确认后再合并，**禁止直接 push 到 `master`**。
- **纯文章新增或文字修订**：
  - 完成本地构建与产物验证后，**仅在用户明确指示“发布/推送”时**才允许 push 到 `master`；否则保留在分支并汇报。
- **凭据安全**：
  - 禁止在代码、`.agents/environment.json`、提交记录或对话中写入任何 Token、API Key、Cookie 或密码；
  - 禁止强行提交 `.env*`、`.vercel/`；需要额外权限时提示用户通过 Antigravity OAuth 插件或 Network secrets 配置。

## 5. 交付前构建与部署复核

1. **浏览器验收**：启动 `npm run dev` 或 `npm run preview`，使用内置浏览器检查页面渲染、暗色模式切换、移动端视口无横向滚动，以及控制台无报错。
2. **文章产物核查**：修改或新增文章时，检查 `dist/blog/<slug>/index.html`：
   - `<link rel="canonical">` 指向正式线上 URL；
   - 外链数量、目标 URL 与属性正确；
   - `dist/rss.xml` 与 `dist/sitemap-index.xml`（及子 sitemap）包含新文章。
3. **部署后复核**：push 或合并到 `master` 后，轮询线上页面直至返回 HTTP 200，并抓取线上 HTML 核对关键内容；拿到 200 与页面证据前不得宣称“已上线”。搜索引擎收录仅陈述事实，不做收录保证。

## 6. 文章目录与 Frontmatter Schema

- 目录：`src/content/blog/<slug>.md`（或 `.mdx`），文件名即 slug，线上路径为 `/blog/<slug>/`。
- `src/content.config.ts` 的 zod schema 必填字段：

```yaml
---
title: 文章标题          # string，必填
date: 2026-12-21        # YYYY-MM-DD（z.coerce.date()），必填
description: 一两句话摘要  # string，必填，用于列表与 SEO/OG
tags: ["AI 实战"]        # string[]，必填，至少 1 项
---
```

## 7. 内容与内外链写作规范

1. **事实核查**：动笔前必须先实际访问目标网站核实功能与数据，禁止凭域名或想象编造功能；遇反爬拦截改用浏览器读取真实页面。
2. **写作风格**：第一人称实战复盘（做了什么、为什么做、踩坑与差异化、下一步），避免营销软文与关键词堆砌；写作前先读最近 1～2 篇文章对齐语气。
3. **链接规范**：
   - **内链**：一律使用根相对路径并带尾部斜杠（如 `[关于](/about/)`、`[最小可发布方法论](/blog/consultant-indie-minimal-launch/)`），不写完整域名。
   - **自有站外链**：`ilovepdftoo.cn` 统一使用无重定向的规范直链 `https://www.ilovepdftoo.cn` 及其核心内页（`/invoice-merge`、`/ofd-to-pdf`、`/caj-to-pdf`、`/expense-box`，均不带尾部斜杠，避免 301/308 权重损耗），锚文本自然带上核心业务词，正文自然插入 2～4 条相关 dofollow 链接，与页脚、关于页保持一致。
   - **第三方链接**：不背书的第三方链接显式标注 `{rel="nofollow noopener"}`（注意：当前 `astro.config.mjs` 尚未配置 remark 属性插件，如需编译出 HTML `rel` 属性，请确认是否改用原生 `<a>` 标签或引入插件）。
   - **站内互链**：有同主题旧文时优先正文互链或文末补充“延伸阅读”。

## 8. 汇报格式

每次任务结束按以下三段结构回复：

- **【完成】** 做了什么
- **【验证】** 构建输出 / 预览链接 / 线上 HTTP 状态与页面证据
- **【风险或待办】** 需要用户决策或操作的事项
