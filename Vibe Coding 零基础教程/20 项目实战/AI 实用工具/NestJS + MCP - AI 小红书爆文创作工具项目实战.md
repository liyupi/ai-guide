# NestJS + MCP - AI 小红书爆文创作工具项目实战

这是一套以 AI 内容生产和浏览器排版引擎为核心的 TypeScript 全栈项目教程，基于 NestJS + Prisma + React + MCP 开发。你只需要导入一篇 Markdown 长文，AI 就会按章节生成结构化卡片初稿，编辑台在浏览器里真实测量每一页的高度并做排版体检，再由修版 Agent 多轮修改直到排版达标，最后一键导出可直接发布到小红书的 3:4 高清图片卡片，同时还通过 MCP 服务开放给 Codex、Claude、Cursor 等外部 AI 工具调用。

项目代码免费开源：https://github.com/yuyuanweb/xhs-ai-creator

完整视频教程 + 文字教程（预计 5 ~ 7 天学完）：https://www.codefather.cn/course/2128800099994701826

![](https://pic.yupi.icu/1/558d1c91-1561-464a-8a95-787a67ace7a9.png)



## 项目介绍

小红书图文笔记的正文最多只能写 1,000 字，一篇几千字的技术教程或深度测评根本放不下，只能把内容做成图片卡片，正文里只放几句引导语。但手工把长文做成十几张卡片非常折腾：要压缩文字、挑截图、调排版、一页页检查有没有装不下，而且单篇笔记最多只能放 18 张图。

这个项目的难点不在传统增删改查，而在「排版」和「可控的 AI 工程化」上。AI 模型并不知道一段文字渲染出来有多高，靠字数估算分页的结果往往不是文字溢出，就是空了大半页。

所以本项目把真实测高放在浏览器里执行，让修版 Agent 拿着真实的排版体检数据一轮轮提交增量补丁，越改越差还能自动回退到最好的一版；除了内置模型，还提供 MCP 服务让外部 AI 编程工具直接调用。更重要的是，这套「结构化输出 + 代码校验 + 测量驱动的 Agent + MCP 接入」工程模式，可以直接复用到 AI 生成报告、AI 生成 PPT 等各类 AI 内容生产应用中。

![小红书卡片成品](https://pic.yupi.icu/pine/01-01-cards.png)



## 项目功能演示

1）文章导入，配图自动转存

上传 Markdown 文件或者直接粘贴正文，后端用 `markdown-it` 把文章解析成一个个内容块。原文配图会自动下载保存到自己的服务器上，避免原图床失效或防盗链导致导出失败；同时按标题把原文拆成章节单元，为后面检查 AI 有没有漏写做准备。

![文章导入弹窗](https://pic.yupi.icu/pine/01-03-create-dialog.png)



2）AI 写初稿，不漏章节、不编内容

AI 模型按固定 JSON 格式写出封面和全部内页。后端用代码清洗初稿，只要图注里出现原文没有的名称或数字就直接清空；再按章节逐节对账，不管是内置模型还是外部 AI 工具交稿，发现漏写核心章节就会追问 AI 补写，并按原文顺序插回去。

![章节对账补写](https://pic.yupi.icu/pine/06-11-chapter-gap-v2.png)



3）浏览器里真实测高，排版体检一目了然

编辑台在屏幕外按真实样式渲染每一块内容，测量出真实高度后用装箱算法分进一张张卡片里。排版体检会直接标出哪一页装不下、哪一页偏空，每页填充率一目了然。

![排版体检报告](https://pic.yupi.icu/pine/01-05-layout-report.png)



4）测高驱动的修版 Agent

修版 Agent 拿着排版体检的结果，按内容块 id 提交增量补丁，每改一轮重新测量、通过 `layoutScore` 打分，一旦越改越差就退回到最好的一版。实测一份 14 张、5 页偏空的卡片稿，两轮修改后变成 11 张，全部排版达标。

![修版前后对比](https://pic.yupi.icu/pine/01-06-before-after.png)



5）MCP 接入，外部 AI 工具直接写稿

项目自带 stdio 传输的 MCP 服务，Codex、Claude、Cursor 等外部 AI 工具可以直接调用导入文章、读取写稿规则、交初稿、补章节、读取排版、修改内容块等 8 个工具。外部 AI 工具读到的排版结果，同样通过测高桥来自编辑台在浏览器里的真实测量。

![MCP 调用流程](https://pic.yupi.icu/pine/08-05-tool-flow.png)



6）多套主题切换与小红书手机预览

内置瑞士、论文、手帐、暗夜、波普五套 CSS 变量主题，每套提供多种强调色。编辑台、缩略图、手机预览和导出共用同一套渲染组件，所见即所得；还能按小红书手机「发现页」双列比例提前确认封面标题是否醒目。

![五套主题效果](https://pic.yupi.icu/pine/01-07-themes.png)

![小红书发现页预览](https://pic.yupi.icu/pine/01-10-preview-feed.png)



7）卡片原地编辑与 AI 封面图

在卡片上点击文字即可原地修改，改完自动重新测高；支持撤销重做、拖放贴纸、给 AI 写批注、单块重写、按页重新生成（人工改过的页会被标记，避免被 AI 覆盖），还可调用 Gemini 结合风格提示词与参考图生成专属 AI 封面。

![卡片在线编辑](https://pic.yupi.icu/pine/01-08-inline-edit.png)



8）浏览器内一键高清导出

导出全部在浏览器里完成，通过 `modern-screenshot` 将每张卡片导出为 2160×2880 的高清 PNG，再由 `JSZip` 按发布顺序编号打包成 ZIP，实测 11 张卡片不到 2 秒即可完成。

![整组高清导出](https://pic.yupi.icu/pine/01-12-export-zip.png)



## 功能梳理

该项目功能完整，涵盖文章导入、卡片渲染、测高和分页、导出、AI 初稿、修版 Agent、MCP 接入、在线编辑、AI 封面图、用户认证和部署 11 大模块，完整覆盖真实 AI 内容生产工具的业务链路。

![项目功能模块图](https://pic.yupi.icu/pine/01-15-feature-map.png)



## 项目收获

本项目紧跟 AI 内容生产与外部 AI 工具接入趋势，用 TypeScript 一套语言打通 NestJS 后端 + Prisma + React 编辑台 + 修版 Agent + MCP 服务，不到一周即可学完。

从这个项目中你可以学到：

- 如何用 pnpm workspace 组织 monorepo，让编辑台、后端和 MCP 服务共用一套类型和校验规则？
- 如何用 NestJS + Prisma 搭建后端，实现 JWT 登录认证和统一接口规范？
- 如何设计卡片内容模型，为什么不让 AI 直接输出 HTML？
- 如何用 CSS 变量实现多套主题，让编辑台、缩略图、手机预览和导出共用一套渲染组件？
- 如何在浏览器里实现屏幕外真实测高组件、原子组防拆页和贪心装箱分页？
- 如何用 modern-screenshot 和 JSZip 在浏览器内完成高清导出与打包？
- 如何用 OpenAI 兼容协议接入大模型，结合结构化输出（JSON mode）拿到可直接渲染的数据？
- 如何用代码规则清洗 AI 输出，并通过章节对账与追问补写解决漏写和编造问题？
- 如何设计测高驱动的修版 Agent，利用打分和回退机制防止越改越差？
- 如何开发 MCP 服务和测高桥，让 Codex、Claude、Cursor 直接调用你的应用？
- 如何实现卡片原地编辑、撤销重做、AI 批注和 Gemini 封面生图？
- 如何用 Docker 和 docker-compose 把项目一键部署到云服务器？

这个项目特别适合：

- 想学 AI 应用开发、但不想只做一个简单聊天框的同学
- 想做一个技术有深度、面试能聊出工程细节的 TypeScript 全栈项目
- 想系统掌握 Agent 工程化和 MCP 服务落地的开发者
- 平时写公众号、博客，想高效同步成小红书图文的创作者



## 核心业务流程

项目的核心业务主线非常清晰：导入长文 → AI 写初稿（清洗 + 章节对账）→ 浏览器真实测高排版 → 修版 Agent 逐轮提交补丁并重测打分 → 人工在线精修 → 浏览器内一键导出。外部 AI 工具也可通过 MCP 服务接入同一条流程。

![核心业务流程图](https://pic.yupi.icu/pine/01-14-business-flow.png)



## 技术选型

本项目采用全 TypeScript 技术栈，核心原因有两个：一是测高只能在浏览器里做，内容模型与排版规则必须用 TypeScript 实现，前后端和 MCP 共用 `packages/shared` 可彻底消除字段不一致；二是项目聚焦大模型接口调用与 MCP 开发，OpenAI 和 MCP 均有成熟的官方 TypeScript SDK。

![技术栈一览](https://pic.yupi.icu/pine/01-13-tech-stack.png)

编辑台：React 19 + TypeScript、Vite 6、React Router 7、Zustand 状态管理、自研屏幕外测高与装箱分页引擎、modern-screenshot 浏览器截图、JSZip 打包导出

后端：NestJS 11、Prisma 6 ORM、PostgreSQL 16、JWT + bcryptjs 认证、markdown-it Markdown 解析

AI 与 MCP：OpenAI SDK（兼容协议，默认接入 DeepSeek）、结构化输出（JSON mode）、修版 Agent 与 Function Calling、MCP TypeScript SDK + zod、Gemini AI 封面生图

工程与部署：pnpm workspace monorepo、tsup 构建共享包、esbuild 单文件打包 MCP 服务、Docker + docker-compose 部署



## 架构设计

架构上，本项目由三个应用和一个共享包组成：

1. 编辑台 `apps/web`：运行在浏览器里的 React 应用，负责卡片渲染、真实测高分页、排版体检、修版 Agent 循环调度、在线编辑与导出。
2. 后端 `apps/server`：NestJS 服务，负责用户认证、文章导入与配图转存、卡片稿与提示词库存储，以及调用 AI 模型和 Gemini 生图。修版时后端无状态「单步执行」，数据落在 PostgreSQL 四张核心表中。
3. MCP 服务 `apps/mcp`：通过 stdio 与外部 AI 工具通信，封装 8 个标准工具并复用后端接口与浏览器测高桥。
4. 共享包 `packages/shared`：沉淀卡片内容模型、主题、平台规格常量、补丁格式与文案腔调检查，由三端共享。

![系统架构设计图](https://pic.yupi.icu/pine/01-16-architecture.png)

完整视频教程 + 文字教程（预计 5 ~ 7 天学完）：https://www.codefather.cn/course/2128800099994701826

如果你对 Python 生态的同类 AI 内容生产与 Agent 工程项目感兴趣，也可以搭配学习本分类中的《LangChain + LangGraph - AI 智能 PPT 生成器项目实战》和「AI 智能体和平台」分类中的《LangChain + LangGraph - AI 修图智能体项目实战》。



## 推荐资源

1）鱼皮 AI 导航网站：[AI 资源大全、最新 AI 资讯、免费 AI 教程](https://ai.codefather.cn)

2）编程导航学习圈：[学习路线、编程教程、实战项目、求职宝典、交流答疑](https://www.codefather.cn)

3）程序员面试八股文：[实习/校招/社招高频考点、企业真题解析](https://www.mianshiya.com)

4）程序员写简历神器：[专业模板、丰富例句、直通面试](https://www.laoyujianli.com)

5）1 对 1 模拟面试：[实习/校招/社招面试拿 Offer 必备](https://ai.mianshiya.com)
