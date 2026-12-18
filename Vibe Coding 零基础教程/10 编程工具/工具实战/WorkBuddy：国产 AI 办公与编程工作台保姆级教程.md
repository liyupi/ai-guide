# WorkBuddy：国产 AI 办公与编程工作台保姆级教程

> 国内直连免折腾、内置限时免费模型，从 Word / Excel / PPT 办公到纯前端小工具开发与微信遥控电脑



你好，我是程序员鱼皮。

很多职场人或在校大学生平时并不写重度代码，每天最折磨人的其实是整理杂乱文件夹、写 Word 方案、清洗带公式的 Excel 表格、做复盘 PPT，或者顺手做个解决重复劳动的小工具。而国外 AI 工具动辄需要折腾网络环境和海外信用卡，光是登录就能劝退一大半人。

腾讯推出的 **WorkBuddy** 正是冲着这个痛点来的。它定位为面向全场景的「AI 办公与轻量开发工作台」，国内直连、微信扫码即用，不仅内置多款国产主力大模型并提供限时 **0 积分免费用** 的模型，还能直接召唤「专家团」协同出策划案，甚至出门在外拿手机微信遥控电脑干活。

![官网首页](https://pic.yupi.icu/1/workbuddy-guide-01_hero_homepage-2d61cdc3.png)

先看一眼这篇教程里用 WorkBuddy 跑出来的 4 份真实实战成果：

![实战成果预览](https://pic.yupi.icu/1/workbuddy-guide-02_hero_showcase_2x2-54bd6cb9.png)

下面我用 5 个部分带你从安装、零代码职场办公、从 0 开发轻量网页工具，一路玩转到专家团、自建技能、定时任务和手机微信遥控：

![学习路线图](https://pic.yupi.icu/1/workbuddy-guide-03_wb01_roadmap-8547561b.png)



## 一、认识 WorkBuddy 和安装上手



### 1、多端形态和核心定位

不要把 **WorkBuddy** 和腾讯家的另一款编程工具 **CodeBuddy** 搞混。两者账号体系和积分互通：CodeBuddy 偏向给程序员用的编辑器和命令行，WorkBuddy 则是面向所有职场人和零基础新手的「AI 办公工作台」，可以直接操作本地授权文件夹，交付现成的 Word、Excel、PPT 或网页应用。

它在多端覆盖上做得很全，桌面端支持 Mac、Windows、国产 Linux 和鸿蒙电脑，手机端支持 iOS、Android、鸿蒙和微信小程序，也支持网页端免安装在线使用：

![多端下载入口](https://pic.yupi.icu/1/workbuddy-guide-04_download_platforms-45e4aa2d.png)



### 2、下载安装和套餐选择

搜索进入腾讯 WorkBuddy 国内官网下载对应安装包，双击安装后微信扫码或腾讯云账号直接登录，无任何网络和海外卡门槛。

来看看官方个人版定价体系（采用「免费体验 + 按积分计量」模式）：

![套餐定价页面](https://pic.yupi.icu/1/workbuddy-guide-05_pricing_plans-146e77a7.png)

1）**体验版免费**：每月自带 500 基础积分，足够新手零成本尝鲜和轻度办公。

2）**标准版（连续包月 70 元 / 月，4,000 积分）**：适合日常办公主力。

3）**高级版 / 旗舰版（140 元起）**：额度大幅提升，Buddy One VIP 额外打包腾讯会议和腾讯文档会员。

4）**企业版**：按席位收费，个人用户忽略即可。

建议新手先用免费体验版 + 限时免费模型，真觉得每天能省时间再考虑升级。



### 3、认识主界面与推荐设置

主界面是清爽的中文工作台：最左侧为功能导航栏，中间上方是办公场景快捷入口，输入框下方用来绑定本地文件夹和切换权限，右下角用来切换 AI 模型。

![主界面导览](https://pic.yupi.icu/1/workbuddy-guide-06_main_ui_annotated-660957f5.png)

顺手进左下角「设置 → 通用」，开启「允许锁屏运行」和「运行时防止系统休眠」，后面配置微信远程控制时会用到：

![通用设置页面](https://pic.yupi.icu/1/workbuddy-guide-08_settings_general-aee49850.png)



### 4、模型选择和省积分技巧

输入框右下角的模型下拉菜单内置了一整排国产主力大模型，包括混元 Hy4、DeepSeek V4、智谱 GLM-5、Kimi K3 和 MiniMax 等，每个模型都标清了积分消耗倍率：

![模型选择器](https://pic.yupi.icu/1/workbuddy-guide-07_model_selector-0afdda05.png)

新手记住三条选型口诀就行：

1）日常办公与轻量开发首选限时免费的 **`Hy4 flash`**，实测写 Word、洗 Excel、做 PPT 甚至写纯前端小工具都能稳稳接住。

2）不确定任务复杂度时，直接用顶部三档智能调度（快速 0.15x、均衡 0.50x、极致 1.00x）。

3）重度用户可留意「夜间折扣」模型，或在底部配置自定义 API / 本地模型。



## 二、零基础 AI 办公实战

这一章一行代码不写，用 3 个职场高频场景带你上手。



### 1、一键生成可实时编辑的 Word 方案

软件原生预装了 Word、Excel、PPT 和 PDF 办公四件套技能。不绑定本地文件夹，选好免费的 `Hy4 flash`，直接发需求：

```plain
我们团队正在给 20 位非技术岗同事挑选日常 AI 办公助手，需要把「纯网页聊天机器人」和「能操作本地文件的桌面 AI Agent」做个对比说明。请你帮我直接生成一份排版美观、带对比表格和落地建议的中文 Word 文档（.docx），主题叫《团队引入桌面 AI 办公助手评估方案》，写好后给出核心摘要。
```

几分钟后，WorkBuddy 直接交付了一份 10 页、2,800 多字的规范 Word 文档，并在右侧展开内置 Word 预览和编辑器，不用切去 Office 或 WPS 就能直接看大纲、改文字、分享或存云端，而且用免费模型 0 积分消耗：

![Word 实时预览](https://pic.yupi.icu/1/workbuddy-guide-09_case1_word_preview-ff48b23f.png)



### 2、一键整理杂乱文件、清洗报销表并做汇报 PPT

我在本地准备了一个装有 9 份杂乱活动资料的 `q3-event-pack` 文件夹，并在报销流水里故意埋了日期格式错乱、分类带空格和一笔 320 元重复报销的坑。

在输入框下方点「选择分组 → 选择本地文件夹」绑定工作目录：

![绑定本地文件夹](https://pic.yupi.icu/1/workbuddy-guide-10_select_folder-8a5cd3c9.png)

发送「三合一」指令：

```plain
这个文件夹里堆了我刚办完一场线下沙龙攒下的 9 份杂乱资料，有微信场地沟通记录、没清洗的报销流水、嘉宾排期、问卷反馈和会议纪要草稿。请你帮我一次性办妥三件事：
1. 把这 9 份原始文件按主题归类整理到清晰的中文子目录里，确保原始内容零丢失；
2. 认真清洗「活动报销流水_未清洗.csv」，统一日期和分类格式、帮我核对里面有没有异常或重复报销项，然后生成一份带真实求和公式和分类统计的 Excel 账单汇总表（.xlsx）；
3. 综合所有素材里的预算、问卷评分和现场突发复盘，在当前目录生成一份 6 页高颜值的中文复盘汇报 PPT（.pptx），方便我下午直接拿去给团队开复盘会。
```

约 7 分钟后三项全部交付：

1）9 份杂乱资料被整齐归档进 6 个编号中文目录，原始文件零丢失：

![文件分类归档](https://pic.yupi.icu/1/workbuddy-guide-11_case2_folder_tree-433cc73e.png)

2）《活动报销汇总表.xlsx》建好了三个工作表、写了 69 个真实自动重算公式，并精准揪出了 320 元重复报销 `BX-009` 整行标红：

![Excel 清洗标红](https://pic.yupi.icu/1/workbuddy-guide-12_case2_excel_cleaned-466397e5.png)

3）《复盘汇报》PPT 采用深海蓝商务配色配柱状图，点击文字块还可「AI 编辑」微调（个别句子略有 AI 味，顺手改几秒钟即可使用）：

![PPT 汇报预览](https://pic.yupi.icu/1/workbuddy-guide-13_case2_ppt_preview-5f4e142a.png)



### 3、四重安全护栏与敏感保护

点开输入框底部「默认权限」可切换权限，WorkBuddy 提供了四重安全护栏：

![权限模式切换](https://pic.yupi.icu/1/workbuddy-guide-14_permission_menu-d7f3af1a.png)

![四重安全护栏](https://pic.yupi.icu/1/workbuddy-guide-15_wb02_security_layers-bbd8e0ab.png)

在「设置 → 安全中心」里默认开启了「删除保护（优先进回收站）」和「自动备份（每轮留快照可回滚）」。注意：存放核心合同或财务数据的目录建议手动在「文件安全」里加保护规则。

![安全中心界面](https://pic.yupi.icu/1/workbuddy-guide-17_security_center-dce1d6ef.png)

最实用的是「敏感保护」：实测让它读取含模拟密钥的 `.env` 文件时，AI 会立刻刹停弹出安全拦截卡，点击「允许加密访问」后会在本地加密成密文再送给模型分析，明文全程不出网：

![敏感保护拦截](https://pic.yupi.icu/1/workbuddy-guide-16_sensitive_guard_popup-12d3c945.png)



### 4、积分用量监控与省分技巧

进「设置 → 套餐与积分」可查用量（本篇 6 大实战全跑完因主力用免费 `Hy4 flash`，总计只花了 1.46 积分）。另外建议在「设置 → 智能体」打开「经济模式」自动压缩长对话；只想纯聊天不改文件时切到「仅问答 Ask」模式：

![积分用量面板](https://pic.yupi.icu/1/workbuddy-guide-18_plan_credits_usage-b45934ae.png)

![开启经济模式](https://pic.yupi.icu/1/workbuddy-guide-18b_economy_mode-439ea1b4.png)



## 三、轻量应用实战：从 0 做职场效率工坊

哪怕没学过编程，也能用 WorkBuddy 十几分钟做一个双击即用的单文件纯前端小工具 —— **「鱼皮职场周报与标题工坊（WorkSpark）」**，包含「周报提炼器（含精力占比环形图与导出 PNG）」和「爆款标题灵感库（5 套公式生成 10 条标题 + 收藏夹 + 自检清单）」两大功能：

![标题工坊演示](https://pic.yupi.icu/1/workbuddy-guide-20_workspark_teaser_titles-02e90526.png)



### 1、开启计划模式对齐需求

新建空文件夹 `workspark` 绑定到 WorkBuddy，点输入框左下角「+ → 模式」打开 **「计划 Plan」** 开关，让 AI 先对齐方案再写代码：

![开启计划模式](https://pic.yupi.icu/1/workbuddy-guide-21_plan_mode_toggle-93a9a3f6.png)

发送需求：

```plain
请帮我用纯前端（HTML + CSS + 原生 JavaScript，无需安装后端依赖，双击打开就能用）从零开发一个高颜值的职场效率小工具，名字叫「鱼皮职场周报与标题工坊（WorkSpark）」。
核心功能包括：
1. 顶部清爽的双模式切换工作台：「周报提炼器」和「爆款标题灵感库」；
2. 「周报提炼器」支持左侧粘贴本周零散流水账（内置 3 套一键填充示例：职场运营周报、程序员研发周报、自媒体创作周报），支持切换 3 种风格（老板爱看的结果导向版、STAR 绩效亮点版、极简群发汇报版），右侧实时生成结构化周报，并配一张精美的「本周精力分配占比环形图」，支持一键复制 Markdown 和一键导出高清 PNG 汇报卡片；
3. 「爆款标题灵感库」支持输入任意工作汇报或文章主题，自动套用 5 套爆款公式（痛点反差、数字清单、真实避坑、保姆级攻略、情绪共鸣）一键生成 10 条可直接改写的中文标题，支持按平台（公众号/小红书/知乎）筛选、点击收藏到右侧灵感夹，并内置点击率自检清单；
4. 整体视觉采用清新明亮的现代商务白搭配翠绿与深海蓝点缀，卡片圆角留白舒适、零外部 CDN 依赖（离线也能秒开），同时兼容电脑端和手机端浏览。
请先给我出一份清晰的实施计划，等我确认后再动手写代码。
```

WorkBuddy 弹出 4 道交互选择题，直接点选推荐项提交即可：

![计划模式选择题](https://pic.yupi.icu/1/workbuddy-guide-22_plan_questions-03255fc7.png)



### 2、审阅计划、自动开发与细节调优

答完选择题后，右侧展开《实施计划》，点确认开工。约 4 分钟单文件 `index.html` 就写好了，可在右侧直接实时预览：

![实施计划审查](https://pic.yupi.icu/1/workbuddy-guide-23_plan_blueprint-253fb4ed.png)

初版预览后发现两处小细节可以优化，直接用大白话提修改需求，并顺手让它初始化 Git 仓库方便审查变更和随时回退：

```plain
我刚刚预览体验了一下，整体颜值很赞！帮我顺手优化两个小细节，顺便把当前项目先初始化成 Git 仓库并先提交一版初稿，再做下面两处改动，方便我在「查看变更」里对比差异：
1. 优化「爆款标题灵感库」的主题短语提炼逻辑，当我输入较长主题（比如「用 AI 办公助手 3 分钟整理杂乱报销单和做复盘 PPT」）时，不要把数字和后面的量词生硬截断；
2. 把周报提炼器右侧的「本周精力分配占比环形图」放到结构化周报正文上面、排版更紧凑一些，让首屏一打开就能同时看到环形图和周报内容。
```

两分钟后优化完成，成品效果清爽实用，点右侧「查看变更」可以逐行核对 Diff，改乱了随时一句话让 AI 回退：

![周报工坊成品](https://pic.yupi.icu/1/workbuddy-guide-24_workspark_final_report-d1a6977d.png)

![文件变更审查](https://pic.yupi.icu/1/workbuddy-guide-25_diff_review-7ca71543.png)



## 四、核心办公效率能力

WorkBuddy 真正的效率外挂，在于「专家」、「技能」、「连接器」，加上「资料库与自动记忆」和「定时任务」。先用一张图分清前三个概念：

![三件套概念图](https://pic.yupi.icu/1/workbuddy-guide-26_wb03_agent_trio-e83fc4c5.png)



### 1、召唤专家和专家团协作

左侧「专家·技能·连接器」内置了按行业封装好的专家。切换到「专家团」，主理人会把复杂任务拆给策划、文案、设计等多位专家接力协作：

![专家市场界面](https://pic.yupi.icu/1/workbuddy-guide-27_experts_market-cd1ff25d.png)

比如召唤「内容创作专家团」给刚才做的职场工坊出上线推广方案，主理人自动调度策划与文案接力，不到 4 分钟交付了一份 16.6 KB 的双平台落地推广方案：

![专家团协作](https://pic.yupi.icu/1/workbuddy-guide-27b_expert_team_process-e207e122.png)

![专家团协同交付](https://pic.yupi.icu/1/workbuddy-guide-28_expert_team_collab-f6333da6.png)



### 2、连接器和自建专属技能

「连接器」原生覆盖国内主流办公软件 —— QQ 邮箱、腾讯文档、腾讯会议、企业微信、飞书、钉钉、WPS 均可点一下授权直连：

![连接器全家桶](https://pic.yupi.icu/1/workbuddy-guide-29_skills_connectors-220fa9b8.png)

你还可以把高频套路封装成专属 Skill（保存在 `.workbuddy/skills/<技能名>/SKILL.md`）。比如创建一个把带吐槽的流水账自动改写成高情商大群周报的技能并现场试跑：

```plain
请帮我在当前项目中创建一个专属办公技能（Skill），保存在 .workbuddy/skills/weekly-report-polisher/SKILL.md 中。这个技能专门帮职场人把带内部名字或吐槽情绪的流水账，改写成可以直接发进公司大群的高情商专业周报，规则包含：
1. 自动把具体人名、吐槽情绪替换成中性专业的职场表达；
2. 提炼成「本周核心产出（3 条量化结果）」「关键风险与卡点」「下周优先级计划」三个固定模块；
3. 整体控制在 220 字以内，老板 15 秒就能扫完。
创建好技能文件后，请立即严格按照这个技能规范，把下面这段碎碎念改写成成品周报并直接展示给我看：
「这周差点累死，帮客户张总改了 4 遍活动方案终于定了，报销单里还揪出阿哲重报的 320 块钱，线下沙龙来了 68 人评分 4.67 还算稳，就是场地 Wi-Fi 烂得要死下周得换离线包，顺便还得把下期深圳场赞助合同谈下来。」
```

![自建专属技能](https://pic.yupi.icu/1/workbuddy-guide-30_custom_skill_live-5110984b.png)



### 3、资料库与自动记忆

AI 生成的满意文档点右上角云朵可一键存进资料库或同步到腾讯文档 / ima / 乐享知识库，下次新开任务敲 `@` 就能直接引用；在「设置 → 记忆与进化」开启自动记忆后，系统每晚会自动提炼你的工作习惯（不消耗积分），随时可编辑或重置：

![一键同步知识库](https://pic.yupi.icu/1/workbuddy-guide-31_library_sync-332e395b.png)

![资料库主界面](https://pic.yupi.icu/1/workbuddy-guide-32_library_home-5a7f6186.png)

![记忆与进化设置](https://pic.yupi.icu/1/workbuddy-guide-33_memory_evolution-bf467f3e.png)



### 4、定时任务

进左侧「定时任务」可直接套用 12 个内置模板或新建自定义任务（注意新建时把权限从默认的红色「允许完全访问」切回「默认权限」，提示词里只写干什么不重复写时间），保存后点「立即运行」即可试跑：

![定时任务模板](https://pic.yupi.icu/1/workbuddy-guide-33b_cron_templates-a400c604.png)

![定时任务配置](https://pic.yupi.icu/1/workbuddy-guide-34_cron_form_safe-bf3dacbc.png)

![定时早报成果](https://pic.yupi.icu/1/workbuddy-guide-35_cron_live_result-304c44c2.png)



## 五、进阶玩法速览

1）**手机微信远程遥控电脑**：进「设置 → 助理」绑定「微信助理」或微信小程序，出门前确认开启锁屏运行、防休眠和远程连接，在外直接微信发句话就能遥控电脑干活并回传结果。

![微信远程遥控](https://pic.yupi.icu/1/workbuddy-guide-37_wb04_remote_workflow-f86a661e.png)

![远程通道配置](https://pic.yupi.icu/1/workbuddy-guide-38_remote_channels-b1381814.png)

2）**内置浏览器自动查资料**：预装 `agent-browser` 和 `playwright-cli` 技能，一句话即可访问公开网页做竞品调研或整理对比表：

![浏览器调研成果](https://pic.yupi.icu/1/workbuddy-guide-39_browser_auto_result-7ea6a283.png)

3）**自定义 API 与本地离线模型**：在「设置 → 模型」可可视化接入自定义厂商 API / Coding Plan，或启用内置本地模型引擎保证敏感数据不出本机：

![自定义与本地模型](https://pic.yupi.icu/1/workbuddy-guide-40_custom_local_models-a1119dac.png)

4）**打通腾讯生态与 CodeBuddy**：左侧「发现」聚合邮箱、腾讯文档、ima、乐享知识库，开启全应用检索后可跨应用查资料；程序员的账号积分、Skills 和 MCP 配置还能和专业编程工具 CodeBuddy 打通。

![腾讯生态聚合](https://pic.yupi.icu/1/workbuddy-guide-41_discover_ecosystem-04a9c4a1.png)



## 写在最后

一整套实操跑下来，WorkBuddy 精准踩中了国内职场人和零基础新手的刚需：免魔法、微信扫码即用、自带 Office 实时预览编辑、深度打通国内办公软件与微信远程遥控，四重安全护栏也做得够扎实，加上限时 0 积分免费的 `Hy4 flash`，入门门槛极低。

客观来说，跟国外最顶尖的旗舰模型和工作台相比，目前国产默认模型在写长文档时的 AI 味和复杂工程上限还有提升空间。但对于日常办公提效、做轻量前端小工具和零基础体验 AI Agent 来说，已经非常够用。

如果你还想对比其他国产桌面工作台，可以继续阅读本目录下的《Qoder：国产 AI 桌面应用保姆级教程》和《ZCode：AI 办公工作台实测》；想对比海外多智能体工作台，可以阅读《Antigravity：Google 多智能体工作台保姆级教程》。
