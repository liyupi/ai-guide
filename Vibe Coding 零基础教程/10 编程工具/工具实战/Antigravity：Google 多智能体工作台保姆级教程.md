# Antigravity：Google 多智能体工作台保姆级教程

> 从安装配置、Gemini 4 选型、零代码办公、完整项目开发到内置浏览器、蜂群协作和定时自动化



你好，我是程序员鱼皮。

随着 Google Gemini 4 系列模型的迭代升级，Google 推出的智能体开发平台 **Antigravity** 热度持续攀升。如果说早期的 Antigravity 更像 Google 在编辑器赛道上的一次试水，现在的它已经进化成了一个相当完整的「AI 多智能体工作台」。

![](https://pic.yupi.icu/1/antigravity-guide-01-homepage-80fe0ef7.png)

哪怕你压根没写过代码，用它也能整理电脑文件、自动操作浏览器查资料、做可视化复盘报告，甚至一口气派出好几个 AI 同时给你干活；而对于程序员，它把主力代码开发、内置生图、浏览器自测、Diff 审查、插件生态和蜂群协作整合到了一起。

先看一眼这篇教程里用 Antigravity 实际跑出来的几份实战成果：

![实战成果预览](https://pic.yupi.icu/1/antigravity-v5-01b-hero-showcase-ebafc7d6.png)

下面我会从安装配置、模型选择，到零代码办公、从 0 开发一个完整前端小工具，再到内置浏览器、插件生态、蜂群协作和定时自动化，带你一步步上手 Antigravity。全文分为 5 个部分：

![学习路线图](https://pic.yupi.icu/1/antigravity-guide-wb01-roadmap-a34f133f.png)



## 一、认识 Antigravity 和安装上手

在动手下载之前，我们先花一分钟搞清楚 Antigravity 的形态、定价和模型怎么选。



### 1、五种形态怎么选

Antigravity 并不是单一的一款软件，Google 给它做了 5 种形态，覆盖从零基础小白到重度极客的不同习惯：

1）**Antigravity App（独立桌面端，最推荐）**：不像传统代码编辑器那样满屏代码和密密麻麻的按钮，而是把对话框、任务进度、内置浏览器、文件审查和定时任务整合在了一起，更像一个「AI 多智能体指挥中心」，门槛最低、功能最全。

![桌面端工作台](https://pic.yupi.icu/1/antigravity-v5-01c-app-overview-d0d3acc6.png)

2）**`agy` 命令行工具（CLI）**：适合习惯在终端里直接指挥 AI 干活的开发者。

![命令行界面](https://pic.yupi.icu/1/antigravity-v6-01d-agy-cli-ca5987bb.png)

3）**IDE 扩展**：如果你已经习惯 VS Code、JetBrains、Android Studio、Xcode，直接安装官方扩展即可无缝接入。

4）**Antigravity IDE（独立编辑器）**：为 AI 深度定制的完整代码编辑器界面。

![独立编辑器](https://pic.yupi.icu/1/antigravity-v5-29-antigravity-ide-595ea28e.png)

5）**Python SDK**：面向想把智能体能力接入自家系统的开发者。

这篇教程以功能最全、门槛最低的 **Antigravity App 桌面端** 为主角带你实战，后面进阶章节也会讲如何和其他形态无缝衔接。



### 2、下载安装和套餐选择

打开 [Antigravity 官网](https://antigravity.google) 下载页面，根据电脑系统（macOS / Windows / Linux）下载安装包，双击安装后使用个人 Google 账号登录即可。

![下载页面](https://pic.yupi.icu/1/antigravity-v5-02-download-page-5e4a2488.png)

有两个容易踩坑的细节提前提醒：

1. 登录账号需要满足年龄要求并处于官方支持地区，国内使用需要准备好稳定的网络环境。
2. 额度绑定个人 Google AI 套餐，企业版 Workspace 账号默认不包含 Pro/Ultra 额度，且不支持填入第三方 API Key（BYOK）。

再来看看定价和套餐：

![套餐定价](https://pic.yupi.icu/1/antigravity-v5-03-pricing-page-89dacc89.png)

- **免费版**：开放全套核心功能（桌面端、命令行、IDE 扩展、内置浏览器、定时自动化、多智能体蜂群协作），额度按周刷新，默认可用 Gemini 4 Hydrogen。轻度体验和整理文档完全够用。
- **Google AI Pro（每月 19.99 美元 / 年付 199.99 美元）**：性价比最高的一档，额度变为每 5 小时滚动刷新且周上限大幅提升，解锁 **Gemini 4 Neon、Gemini 4 Carbon、Orchestrator 双模型编排**，以及 Claude Sonnet 5.5 和 Opus 5.5，大多数人日常主力够用。
- **Google AI Ultra（每月 99.99 美元起）**：适合每天高强度开发、经常同时多开蜂群任务的重度用户。
- **Gemini Enterprise**：面向企业团队，按席位计费并带企业级隐私保护，个人用户忽略即可。



### 3、认识主界面与双布局切换

登录进去后，界面非常清爽：左侧栏是新建对话、定时自动化、扩展市场以及关联的本地项目；中间是核心对话与任务执行区；右上角可一键打开内置浏览器、切换本地编辑器或展开右侧文件与代码审查面板。

![主界面](https://pic.yupi.icu/1/antigravity-v5-04-main-ui-34d3bdb5.png)

如果你不是程序员，看到终端、Git 这些图标觉得发懵，可以点左下角 Settings → General 切换界面布局：

![常规设置](https://pic.yupi.icu/1/antigravity-v5-08-settings-general-cef5f060.png)

Antigravity 贴心地准备了 **Software Engineering（软件工程）** 和 **Knowledge Work（知识工作）** 两套模式。切到知识工作模式后，代码差异和终端概念会隐藏起来，变成一个纯粹的个人效率助手。



### 4、Gemini 4 模型怎么选

Antigravity 内置了 Google Gemini 4 系列及 Claude 5.5 系列模型，新手很容易挑花眼。先看一张选型对比图：

![模型区别](https://pic.yupi.icu/1/antigravity-guide-05-gemini4-models-guide-c4929608.jpg)

结合大量真实任务体验，目前在售的 Gemini 4 模型分工非常清晰（注：早期发布的 Argon 已于 2026 年 12 月 15 日正式退役，不再选用）：

1）**Gemini 4 Hydrogen**：主打速度快、省额度，适合日常问答、翻译或小改文字。

2）**Gemini 4 Neon（最推荐主力）**：速度和能力最均衡的一款，复杂任务与 Vibe Coding 写完整应用都很稳，审美在线，是我日常用得最多的主力模型。

3）**Gemini 4 Carbon**：旗舰深度推理模型，能力最强但速度最慢，适合验证复杂技术方案、做深度研究或啃超长难任务；日常写页面、改功能完全没必要硬上 Carbon。

在对话框左下角点开模型选择器即可随时切换模型和思考深度档位；想微调显示列表或开启 Orchestrator 编排模式，去 Settings → Models 勾选就行：

![模型选择器](https://pic.yupi.icu/1/antigravity-v5-06-model-selector-e6acc47e.png)

![模型设置](https://pic.yupi.icu/1/antigravity-v5-09-settings-models-7282ea8e.png)



## 二、基本使用（零代码上手）

哪怕你不懂编程、不关联任何代码仓库，也能立刻用 Antigravity 解决不少日常办公和学习效率问题。



### 1、直接开聊与 `/generative_ui` 交互卡片

点击左侧 New Conversation 新建对话即可直接聊天。在输入框敲一个斜杠 `/`，会弹出全部内置命令，覆盖深度规划、交互可视化、多智能体协作、定时任务、经验沉淀等高频玩法：

![斜杠命令菜单](https://pic.yupi.icu/1/antigravity-v5-11-slash-menu-4f43a568.png)

我们先体验一下很有意思的 `/generative_ui` —— 它能直接在聊天窗口里为你现写现渲染一个可点击、可交互的网页小组件，告别枯燥的长文本对比。比如发送下面这段提示词：

```plain
/generative_ui 帮我做一个互动式的「AI 编程工具选型卡片」，覆盖 Antigravity、Cursor、Codex、Claude Code 和国产 AI 工具这 5 个选项。顶部用可点击的卡片展示各自的核心标签，用户点击任意一款工具时，下方实时联动展示它的核心优势、新手友好度/多代理自动化/代码精修力三项评分条，以及对应的选型建议，界面简洁好看，支持中文。
```

大约半分钟后，可点击切换的交互选型卡片就直接嵌在对话框里了：

![选型卡片](https://pic.yupi.icu/1/antigravity-v5-12-demo1-generative-ui-1099c486.png)



### 2、AI 办公实战：整理杂乱笔记并生成可视化报告

接下来体验处理本地办公文件。我在本地建了一个 `creator-notes` 文件夹，里面故意塞了 9 份杂乱文件（面试八股草稿、踩坑笔记、选题清单、周会待办、CSV 打卡与发布数据）。

点击左侧项目栏加号，把这个文件夹添加成项目（相当于给 AI 划定专属工作台，AI 默认只在这里读写）：

![添加本地项目](https://pic.yupi.icu/1/antigravity-v5-13-create-project-6fb61a38.png)

然后发送整理 + 分析指令：

```plain
这个文件夹里堆了我平时零散记的编程学习笔记、面试八股草稿、周会待办和 CSV 打卡数据，非常杂乱。请你帮我做两件事：
1. 按照主题把这些文件归类整理到清晰的子目录里，并确保原始文件内容零丢失；
2. 综合分析里面的学习打卡数据和本周待办，在当前目录生成一份美观的中文网页版《本周学习与创作复盘报告》（HTML 文件），包含核心统计指标、图表和下周行动建议。
```

AI 自动读完 9 份文件、建好 4 个分类目录归位，还自己跑了一遍 SHA-256 校验确保原文件一字节不差：

![整理笔记结果](https://pic.yupi.icu/1/antigravity-guide-14-demo2-notes-result-2f4992f6.png)

紧接着生成了网页版《本周学习与创作复盘报告》：

![复盘报告](https://pic.yupi.icu/1/antigravity-v5-15-demo2-report-19011253.png)

数据卡片、柱状图和行动建议都非常清晰；不过左下角圆形占比图底部和文字标题有轻微重叠 —— 这也是真实使用 AI 的常态：它几分钟帮你干完 90% 的苦力活，剩下的局部小瑕疵看一眼再补一句提示词修掉即可。



### 3、权限预设与终端沙箱

让 AI 操作本地文件时，安全感很重要。点开输入框右下角的权限按钮，可以在 4 个安全档位间随时切换：

![权限预设选择](https://pic.yupi.icu/1/antigravity-v5-07-permission-picker-6c09c91a.png)

![权限与沙箱图解](https://pic.yupi.icu/1/antigravity-guide-wb02-permissions-sandbox-df51a437.png)

- **Request Review**：最稳妥，每执行一条终端命令都会先弹窗给你审核。
- **Default（推荐日常）**：工作区沙箱内常规读写自动放行，涉及沙箱外或敏感操作停下来询问。
- **Auto**：系统自动评估每条命令风险，仅拦截高危动作，适合独立测试项目。
- **Turbo**：放开所有命令拦截，平时不建议随便开启。

底层还有操作系统级终端沙箱（如 macOS Seatbelt）锁死工作区目录和网络权限。比如在 Request Review 模式下发送统计目录文件的指令，AI 会先弹出完整命令的确认卡片，支持「仅本次放行」「本对话同类放行」或直接拒绝：

![安全确认弹窗](https://pic.yupi.icu/1/antigravity-v5-07b-permission-gate-20038142.png)



### 4、查看额度用量和长对话压缩

点开左下角 Settings → Quota，可以查看每个模型分组的实时消耗比例和刷新倒计时：

![查看额度用量](https://pic.yupi.icu/1/antigravity-v5-10-settings-quota-ec844e76.png)

另外养成一个省额度的好习惯：如果一个对话改了几十轮、上下文越来越长，直接在输入框敲 `/compact`，Antigravity 会把冗长历史提炼成高密度摘要，既省额度又防 AI 失忆。



## 三、AI Agent 编程实战：从 0 做出知识卡片工坊

下面我们用 Antigravity 从 0 开发一个实用的纯前端小工具 —— **「鱼皮知识卡片工坊（CardCraft）」**：把 Markdown 笔记往左边一贴，右边立刻生成苹果极简白、极客终端黑、复古纸张、手绘白板等风格的高清知识卡片，支持贴上 AI 现画的卡通贴纸，一键导出 2 倍高清 PNG。

![卡片工坊演示](https://pic.yupi.icu/1/antigravity-v6-15b-cardcraft-demo-f6f7ba06.png)



### 1、选 Orchestrator 模式并用 `/plan /grill-me` 对齐需求

新建空文件夹 `card-craft` 并添加到 Antigravity，左下角模型切到 **Orchestrator**，权限选 Auto。Orchestrator 的好处是让主力模型（如 Gemini 4 Neon）当架构师规划和验收，把写代码、查文件、跑脚本分派给轻量模型（如 Gemini 4 Hydrogen）并行执行，兼顾质量、速度和额度：

![双模型原理](https://pic.yupi.icu/1/antigravity-guide-wb03-orchestrator-9ad7385a.png)

在提示词开头加上 `/plan` 和 `/grill-me`，让 AI 先通过选择题反问对齐细节，再出完整实施计划：

```plain
/plan /grill-me 帮我用 React + TypeScript + Tailwind CSS 从零开发一个前端工具「鱼皮知识卡片工坊（CardCraft）」。
核心功能包括：
1. 左侧 Markdown 编辑器 + 右侧卡片实时预览；
2. 内置 4 套程序员高频预设内容（包含面试鸭高频八股「Redis 缓存三兄弟」和「AI 编程提示词心法」）；
3. 提供 4 套高颜值风格模板（苹果极简白、极客终端黑、复古纸张笔记、手绘白板卡片），每套模板配多种专属配色，支持切换 3:4 小红书、1:1 朋友圈和自适应长图画幅以及字号大小；
4. 调用你内置的生图能力，为这个工具画 2 张透明底卡通贴纸（一杯咖啡配代码的极客形象、一条戴眼镜写代码的小鱼），允许用户在卡片角落自由开关和调节贴纸大小位置；
5. 支持一键复制图片和导出 2 倍高清 PNG，所有字体和资源完全本地渲染，不依赖容易加载失败的外部 CDN。
请你先用几个关键选择题跟我对齐实现细节，确认后再出完整开发计划。
```

Antigravity 很快弹出 3 道直击要害的选择题，直接点选推荐项提交即可：

![需求对齐](https://pic.yupi.icu/1/antigravity-v5-16-cardcraft-grillme-69f54474.png)



### 2、审阅实施计划

对齐细节后，AI 生成一份 5 步实施计划，确认逻辑没问题后回复开工：

![实施计划审查](https://pic.yupi.icu/1/antigravity-guide-17-cardcraft-plan-c3334c97.png)



### 3、自主编码、内置生图与 `/btw` 旁白追问

开工后，Antigravity 自动搭好 React + Tailwind 工程，并直接调用原生内置的图像生成子智能体（基于 Nano Banana），画出两张透明底贴纸自动放进项目目录，完全不用自己切出去找图抠图：

![内置生图贴纸](https://pic.yupi.icu/1/antigravity-v6-17b-stickers-generated-da228059.png)

开发过程中如果想顺便追问技术细节、又不想打断主线上下文，可以敲 `/btw` 加问题，右侧会滑出独立只读小窗答疑，左边主线写代码一行不耽误：

![旁白追问演示](https://pic.yupi.icu/1/antigravity-v5-18-cardcraft-btw-26c0ecd2.png)



### 4、内置浏览器自测与成品验收

代码写完后，Agent 自动拉起本地开发服务器，并派内置的 `QA Browser Tester` 子智能体在内置浏览器里跑完桌面端和移动端双端自测：

![内置浏览器自测](https://pic.yupi.icu/1/antigravity-v5-19-cardcraft-preview-9e7c950e.png)

来看看做出来的「鱼皮知识卡片工坊」成品效果：

![卡片工坊成品](https://pic.yupi.icu/1/antigravity-guide-19b-cardcraft-app-2fdcdad5.png)

点一下 Overview 按钮，还能在总览看板里复盘刚才所有的子智能体、旁白提问和后台进程：

![总览面板](https://pic.yupi.icu/1/antigravity-v5-19c-overview-panel-42fa67a2.png)



### 5、审查 Diff 并一键提交

如果项目初始化了 Git，点开右上角 Review 面板就能逐文件审查代码变动（甚至连图片都支持 Before / After 可视化对比），确认无误后右上角点 Commit 一键提交：

![代码审查面板](https://pic.yupi.icu/1/antigravity-v5-20-cardcraft-review-ed4d36fb.png)



## 四、四大核心效率功能

除了基础开发流程，下面 4 个功能是让 Antigravity 升级为「全能工作台」的关键王牌。



### 1、内置浏览器自动化

Antigravity 原生内置了一套独立浏览器，免配置开箱即用，支持多标签并行浏览，遇到需要登录或支付的页面还会自动暂停交给你接管。在 Settings → Browser 里可以设置安全策略和域名白名单：

![浏览器设置](https://pic.yupi.icu/1/antigravity-v5-22-settings-browser-09699813.png)

实测敲 `/browser` 让它访问编程导航和面试鸭整理学习对比表：

```plain
/browser 请你用内置浏览器分别访问编程导航（codefather.cn）和面试鸭（mianshiya.com），浏览首页公开展示的核心定位、主要学习资源和题库规模，然后给我整理一份简洁的中文对比表格，并告诉我初学者和求职者分别该怎么搭配使用这两个网站。
```

窗口右侧立刻滑出内置浏览器自主浏览提取信息，底部有红色 Stop 按钮随时可人工接管，几分钟就能交出准确的调研对比表：

![内置浏览器](https://pic.yupi.icu/1/antigravity-v6-21-browser-use-live-0ae8d6bd.png)

![浏览器调研结果](https://pic.yupi.icu/1/antigravity-v5-21c-browser-use-result-4bf2492b.png)



### 2、插件生态、`/learn` 沉淀规则与自建 Skill

点击左侧 Customizations 可以逛官方插件市场，里面把 Skills、Rules、MCP 以及可嵌入聊天流的 MCP Apps 统一打包成插件一键安装；如果之前在 Cursor、Codex 或 Claude Code 里攒了一堆配置，也能用内置迁移技能一键迁过来：

![插件市场](https://pic.yupi.icu/1/antigravity-v5-23-marketplace-3a0f48d4.png)

![插件详情页](https://pic.yupi.icu/1/antigravity-guide-24-plugin-detail-f69e69a2.png)

把日常经验固化下来有两个很实用的玩法：

1）**`/learn` 自动沉淀规则**：踩平一个坑后，直接发一句 `/learn` 要求总结规范写入 `AGENTS.md`，以后新开对话自动遵守：

```plain
/learn 把我们刚刚开发知识卡片工坊时定下的规范总结并保存到当前项目的 AGENTS.md 中，包含：不引入外部 CDN 字体保证离线和导出稳定、优先使用 html-to-image 实现 2 倍高清 PNG 导出、每次修改完界面后用内置浏览器同时验证桌面端和移动端布局。
```

![沉淀项目规则](https://pic.yupi.icu/1/antigravity-v5-25-learn-rule-e593c0d7.png)

2）**自建专属 Skill**：把高频工作套路封装进 `.agents/skills/<技能名>/SKILL.md`。比如让 AI 建一个「知识卡片文案润色技能」并立刻试跑：

```plain
请为当前的知识卡片工坊项目创建一个专属技能（Skill），保存在 .agents/skills/card-copywriter/SKILL.md 中。这个技能专门用来把程序员零散的技术知识点润色成适合发知识卡片和小红书的高密度中文文案，规则包含：
1. 一个不超过 14 字的醒目标题；
2. 3 个带编号的核心要点（每点不超过 28 字，用大白话讲透）；
3. 1 段精简的实战代码示例或类比；
4. 1 句自然收尾总结。
创建好这个 Skill 文件之后，请立即严格按照这个 Skill 的规范，帮我生成一张主题为「什么是 RAG（检索增强生成）」的知识卡片文案，直接展示给我看。
```

![自建专属技能](https://pic.yupi.icu/1/antigravity-v5-25b-custom-skill-d419d6be.png)



### 3、`/swarm` 蜂群多智能体协作

手头有多个互不干扰的模块时，用 `/swarm` 可以派多智能体并行干活，而且 **免费版也直接开放**。比如给 `card-craft` 派 3 个角色并行升级：

```plain
/swarm 帮我并行完成知识卡片工坊的一次小版本升级，请分成 3 个角色协同：
1. templates：新增第 5 套风格模板「面试鸭刷题速记」（深蓝鎏金边框配色，适合发高频面试考点），同时新增第 5 个预设内容「AI Agent 与 MCP 原理」；
2. docs：为项目编写一份清晰易懂的中文 README.md，包含功能亮点、启动方式和目录结构；
3. verifier：等前两位完成后，全面检查代码改动，确认没有引入外部 CDN 字体，并运行 npm run build 验证打包零报错。
```

界面会展开蜂群任务看板和六边形蜂巢依赖拓扑图，实测 2 分 36 秒全部完工验收、打包零报错：

![蜂群任务看板](https://pic.yupi.icu/1/antigravity-v5-26-swarm-board-04c6c07e.png)

![蜂巢拓扑图](https://pic.yupi.icu/1/antigravity-guide-26c-swarm-graph-2fc72f4b.png)

![面试鸭卡片](https://pic.yupi.icu/1/antigravity-guide-26d-swarm-card-result-c66cd4ea.png)

注意 `/swarm` 会同时消耗多个上下文额度，小修小改不用开，留给真正需要多线并行的复杂任务更划算。



### 4、定时自动化任务

想让 AI 到点自动交作业，可以点左侧栏 Automations 新建定时任务，或直接在聊天框敲 `/schedule`。

> 避坑提醒：触发时间已经在 Schedule 里定好了，提示词框里只写「干什么」，不要再把「每天早上 9 点」写进提示词里，否则 AI 可能误以为要嵌套新建定时任务。

保存后点右上角 `Run Now` 可立即试跑验收：

![定时任务详情](https://pic.yupi.icu/1/antigravity-v5-27-automations-new-76ff3e31.png)

![定时早报成果](https://pic.yupi.icu/1/antigravity-v5-27a-automations-result-e9e5d852.png)



## 五、进阶玩法速览

1）**语音模式与 PDF 文档批注**：点击输入框旁语音按钮可开启基于 Gemini Live 的实时双向语音模式，随时打断补充；在侧边栏打开论文或 PDF 报告，框选任意公式图表即可结合全文提问。

![语音模式](https://pic.yupi.icu/1/antigravity-guide-27b-voice-mode-8da11a97.png)

![文档批注](https://pic.yupi.icu/1/antigravity-v5-27c-pdf-viewer-4d59f217.png)

2）**远程遥控与云端开发**：在 Settings → Remote Control 开启开关，手机扫码就能远程遥控家里电脑跑任务并看进度；Pro 以上套餐还支持 Remote Agents 丢到 Google 云端执行，同时原生支持 SSH 连接服务器。

![远程控制设置](https://pic.yupi.icu/1/antigravity-v5-28-settings-remote-3eeb337c.png)

3）**多智能体模式选型**：

![协作选型](https://pic.yupi.icu/1/antigravity-guide-wb04-multi-agent-08149932.png)

- 日常查资料、测页面：交给 AI 自动派 Subagents
- 啃硬骨头 Bug：`/boost`
- 多模块并行开发：`/swarm`（免费版可用）
- 超长周期大项目：`/teamwork`
- 用 Python 代码编排流水线：`/run-workflow`

4）**无缝切换其他形态**：需要逐行精修复杂代码时，点右上角 `Open IDE` 一键切进 Antigravity IDE、VS Code 或 JetBrains；终端党可直接用 `agy` 命令行跑任务甚至查看蜂群看板：

![终端蜂群看板](https://pic.yupi.icu/1/antigravity-v5-29b-cli-swarm-a462d61f.png)



## 写在最后

深度实操下来，Antigravity 在 Gemini 4 系列模型加持下表现非常稳，它的核心优势很明确：

1. 形态兼顾零基础和程序员，独立桌面端 + 知识工作模式去掉了传统 IDE 的压迫感。
2. 开箱体验足够顺滑，内置浏览器、内置生图、`/grill-me`、`/learn`、`/swarm` 全部免配置直接用。
3. Gemini 4 Neon 的速度、代码质量和前端审美非常均衡，足以作为日常主力开发模型。

同时也有两个客观门槛：一是网络和 Google 账号地区限制，对国内新手有一定门槛；二是桌面端不支持自带 API Key（BYOK），且高频开 `/swarm` 消耗额度较快。如果你具备使用条件，非常建议体验一下「一个人指挥一支多智能体团队」的感觉。

如果你希望用免魔法、国内直连且内置限时免费模型的桌面工作台，可以继续阅读本目录下的《WorkBuddy：国产 AI 办公与编程工作台保姆级教程》和《Qoder：国产 AI 桌面应用保姆级教程》。
