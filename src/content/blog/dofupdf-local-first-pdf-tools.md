---
title: 为什么我又做了一个「零上传」的日本市场 PDF 工具站：DofuPDF
date: 2026-12-30
description: 从中文 PDF 站到面向日本职场与经会计场景的纯本地工具站：复盘 DofuPDF 如何用 WebAssembly 在浏览器里完成 AES-256 加密、完全墨消し、电子印鑑、電帳法发票重命名与提出前检查，以及为什么选择买断制 Pro。
tags: ["独立开发", "出海", "PDF", "WebAssembly"]
---

之前在博客里复盘过我的第一个中文站 [免费在线 PDF / OFD / 报销工具站 iPDFToo](https://www.ilovepdftoo.cn)，后来又试水了面向外国游客的英文出海站 [China Visit Kit](/blog/china-visit-kit-launch/)。最近我把这两条线的经验合到了一起，做了一个专门面向日本商务与机密文档场景的开源 PDF 工具站——**[DofuPDF](https://dofupdf.com/)**（名字和 Logo 都来自一块小豆腐）。

之所以已经做过 PDF 工具还要另起一个完全独立的站，源于日常做财务和企业咨询时反复遇到的一个矛盾体验：很多时候你只是想给合同加个密码、把几张请求书按电账法规范重命名，或者把报价单上的金额彻底涂黑，结果点开绝大多数在线 PDF 网站，第一步却是把整份机密文件**上传到陌生服务器**。

合同、银行流水、确定申告单据、身份证明扫描件、薪资明细——PDF 里装的往往是最不适合离开本机的数据。哪怕网站写着“2 小时后自动删除”，使用者根本无从验证文件在队列、临时存储或备份里到底经过了什么。

所以这次我给 [DofuPDF](https://dofupdf.com/) 定了一个死前提：**不建文件处理后端，100% 在浏览器本地完成，文件 1 字节也不离开用户的设备**。

## 核心设计：把“零上传”做成可验证的事实

从架构上说，DofuPDF 的做法是让计算靠近文件——直接把成熟的 PDF 引擎编译成 WebAssembly，在浏览器的主线程或 Web Worker 里本地运行。

但光在首页写一句“不上传文件”，很难让注重隐私和合规的日本职场用户真正放心。为了把口号变成可自行验证的事实，我在底层做了三件事：

1. **严格的 CSP 响应头约束**：锁定 `connect-src 'self' blob:`（仅放行同源通信、WASM Blob 加载，以及不使用 Cookie 的 Cloudflare Web Analytics 汇总统计），从浏览器安全层限制文件外发。
2. **实时上传字节计数器**：每个工具页下方都挂着拦截 `fetch`、`XMLHttpRequest` 与 `sendBeacon` 的监控计数器，处理 PDF 期间始终显示 `0 B`（不包含任何文件内容的授权校验通信会明确排除）。
3. **断网可用 + 开源可查**：页面和引擎首次加载并缓存后，直接断开 Wi-Fi 依然能照常加密、压缩、黑涂；全站代码以 AGPL-3.0 协议开源在 [GitHub（Jimsnote/dofupdf）](https://github.com/Jimsnote/dofupdf)，配合浏览器 DevTools 的 Network 面板可以随时自查。

## 为什么聚焦日本职场，只打磨 14 个精选工具

之前做 [iPDFToo 中文 PDF 工具站](https://www.ilovepdftoo.cn) 时，我沿着[《最小可发布方法论》](/blog/consultant-indie-minimal-launch/)从最基础的压缩和合并切入，后面围绕国内财税和学术刚需补齐了[数电票 A4 合并打印](https://www.ilovepdftoo.cn/invoice-merge)、[OFD 电子发票转 PDF](https://www.ilovepdftoo.cn/ofd-to-pdf)、[报销盒子（混合发票智能报销整理）](https://www.ilovepdftoo.cn/expense-box)与[CAJ/KDH 转 PDF](https://www.ilovepdftoo.cn/caj-to-pdf)；这次切日本市场，我没有去做一个 30+ 功能的泛用大杂烩，而是盯着日本经会计（経理）、法务与行政申报里真正高频且敏感的环节，收束到了 **14 个精选工具**（完整清单见 [PDFツール一覧](https://dofupdf.com/tools/)）：

### 1. 加密保护与真正不可逆的「完全墨消し」

- **[PDF 保護（密码保护）](https://dofupdf.com/protect-pdf/) / [PDF ロック解除（解锁）](https://dofupdf.com/unlock-pdf/)**：基于 `qpdf-wasm` 实现 AES-256 加密与解密，支持印刷、复制、编辑等细粒度权限控制；Owner 密码随机生成后直接丢弃，避免权限被轻易绕过。
- **[PDF 黒塗り・完全墨消し（不可逆涂黑）](https://dofupdf.com/redact-pdf/)**：很多人习惯在 PDF 上盖一个黑色矩形，但底层的文字和矢量数据其实原封不动，鼠标拖选或丢给 AI 读取就能直接还原。DofuPDF 在画布上框选后，会把**含涂黑区域的页面重新栅格化为扁平图像**（未涂黑页面保留可选文字），从物理层面销毁下层文本与字体数据，并同步清除 `/Info` 字典与 XMP 元数据（作者、标题、制作软件等隐藏痕迹）。

### 2. 日本電帳法、经会计与行政提出前检查

这部分是我作为财务顾问背景最顺手、也最容易和泛用 PDF 站拉开差异化的地方：

- **[電帳法リネーム（电账法批量重命名）](https://dofupdf.com/invoice-rename/)**：批量读取請求書、領収書 PDF（无文字层的扫描件自动回退本地 OCR），自动提取日期与金额，整理为 `YYYYMMDD_金額_取引先` 规范文件名，并附带在 Excel 里不乱码的带 BOM UTF-8 台账 `index.csv` 打包导出 ZIP。
- **[領収書まとめ印刷（领收书拼版打印）](https://dofupdf.com/receipt-sheet/)**：将多份电子领收书自动排版到 A4 纸（每页 1〜9 张），支持左装订边（2 孔文件夹 20mm / 活页夹 30mm）与裁剪引导线，预览坐标与导出 PDF 同源计算。
- **[提出前 PDF チェック（提交前自检）](https://dofupdf.com/pdf-check/)**：预设了日本入管局在留申请（25MB・禁加密）、e-Tax（14MB・禁加密）、邮件附件（10MB）及自定义规则，在本地一键排查体积、页数、PDF 版本、密码限制、残留表单字段与空白页。
- **[PDF 圧縮（压缩）](https://dofupdf.com/compress-pdf/)**：基于 `ghostscript-wasm` 提供 72 / 150 / 300 DPI 三档压缩，同时支持单文件与批量处理。

### 3. 电子印鑑生成器与契印・署名

- **[契印・割り印](https://dofupdf.com/hanko-pdf/) & [PDF に署名](https://dofupdf.com/sign-pdf/)**：内置纯前端 Canvas **电子印鑑生成器**，可实时生成透明背景 PNG 的**丸印（認印）**、**データ印**与**角印（社印）**，支持明朝体 / ゴシック体、三种朱色以及传统从右向左的竖排布局。既可以上传实体印章照片自动去除白底，也能直接用生成的电子印鑑完成跨页契印、通し印或自由拖拽署名。

### 4. 日常高频基础操作

- 合并（[PDF結合](https://dofupdf.com/merge-pdf/)）、拆分（[PDF分割](https://dofupdf.com/split-pdf/)）、页面整理/旋转/删除（[ページ整理](https://dofupdf.com/organize-pdf/)）、[JPG を PDF に](https://dofupdf.com/jpg-to-pdf/)（自动校正 EXIF 拍摄方向），以及针对 iPhone 用户的 [HEIC を PDF に](https://dofupdf.com/heic-to-pdf/)（基于 `heic-to/csp` 本地解码）。

## 工程取舍：首屏要轻，重引擎全部懒加载

纯浏览器端跑 WebAssembly PDF 工具最大的坑，就是很容易把首屏包体撑爆。这次整体技术架构围绕「首屏轻、按需加载、后端极小化」来搭：

- **框架与静态部署**：Next.js 15（App Router，`output: 'export'` 纯静态导出）+ React 19 + TypeScript strict + Tailwind CSS 3.4，托管在 **Cloudflare Workers Static Assets**。
- **重型引擎全部按需动态加载**：
  - 页面与对象操作：`@cantoo/pdf-lib`（动态 `import`，绝不打进首屏 bundle）
  - 渲染与文本提取：`pdfjs-dist` v6
  - 加密与压缩：`@jspawn/qpdf-wasm`、`@jspawn/ghostscript-wasm`（放在 Web Worker 里跑，配进度条与 Cache Storage 缓存，避免阻塞主线程）
  - 双语种本地 OCR：`tesseract.js`（自托管 `eng + jpn` 语言包）
  - HEIC 本地解码：`heic-to/csp`（LGPL-3.0，无 `eval`，兼容严格 CSP）
- **极简站点 Worker**：全站只有极少量边缘逻辑——给已下线的旧工具/指南返回语义化的 HTTP `410 Gone`，以及代理 Dodo Payments 的公开授权 API（KV 里仅存 SHA-256 哈希后的 key、instance ID 与 product ID，不落明文 key）。

## 商业化选择：避开订阅疲劳，做买断制 Pro

做日本市场调研时一个很明显的感受是：用户对“每月自动扣费的 PDF 订阅”普遍很反感。再加上 DofuPDF 的计算全部在用户浏览器里跑，单次处理几乎没有边际服务器成本，所以我干脆放弃了月付订阅，在 **[DofuPDF Pro 定价页](https://dofupdf.com/pricing/)** 上做了更透明的买断方案：

- **免费版（永久免费、无水印、免注册）**：全部 **14 个工具的单文件处理**、电子印鑑生成器，以及批量模式 **3 文件以内**（電帳法リネーム在 4+ 文件时也允许免费预览提取结果）。
- **Pro 买断制（¥4,980 含税，最多 3 台设备）**：通过 Dodo Payments 托管结账，一次买断解锁 **4〜50 文件批量处理**（一括保护/解锁/改密、一括压缩、電帳法リネーム ZIP、一括元数据清除/全页栅格化、文件名规则与 `log.csv`），以及保存在浏览器 `localStorage` 中的常用预设（电子印鑑 5 组、交易对象与命名模板 10 组、保护权限 5 组）。

体验上还顺手补了一个小细节：跨标签页监听 `storage` 同步。如果用户在批量工具页选好 4 个以上文件触发了升级提示，切到新标签页打开 `/pricing/` 完成 Pro 激活后，原工具页无需刷新就会立刻解锁，不用重新选一遍文件。

## 下一步与体验入口

目前 [DofuPDF](https://dofupdf.com/) 刚刚上线，全站以日语界面服务日本商务与经会计工作流，接下来会继续观察 Google 和 Yahoo! JAPAN 的搜索词反馈，重点打磨電帳法发票识别准确率和常见行政表格的提交前规则。

如果你日常会碰到需要保密处理的日语合同、請求書、領収書，或者对纯浏览器 WebAssembly PDF 架构感兴趣，欢迎体验并提建议：

- **官网首页**：[https://dofupdf.com/](https://dofupdf.com/)
- **全部 14 个工具**：[https://dofupdf.com/tools/](https://dofupdf.com/tools/)
- **Pro 买断版说明**：[https://dofupdf.com/pricing/](https://dofupdf.com/pricing/)
- **开源仓库（AGPL-3.0）**：[https://github.com/Jimsnote/dofupdf](https://github.com/Jimsnote/dofupdf)

> **日本語の読者向けメモ**：ファイルを 1 バイトもサーバーへ送信せず、ブラウザ内（WebAssembly）だけで PDF の保護・完全墨消し・電子印鑑・電帳法リネーム・提出前チェックを完結できる無料ツール **[DofuPDF](https://dofupdf.com/)** を公開しました。全 14 ツールの一覧は [PDFツール一覧](https://dofupdf.com/tools/)、一括処理（4〜50 件）対応の買い切り Pro は [料金ページ](https://dofupdf.com/pricing/) から確認できます。

---

**延伸阅读**

- [咨询顾问做独立开发：我的“最小可发布”方法论](/blog/consultant-indie-minimal-launch/)
- [第二个独立站上线：给外国游客做了一个来华工具箱 China Visit Kit](/blog/china-visit-kit-launch/)
- [AI 编程工具实测三个月：Claude Code、Cursor 与 Copilot 的真实分工](/blog/ai-coding-tools-3-months/)
