# 工匠

我是人工智能专业的大一学生，正在学习 Python 与 AI 工作流。当前投入最多精力的主项目是 **JJH Builds 平台**——一套在本机运行的个人 AI 工作平台，用同一个全局追踪号 `trace_id` 把任务发起、独立审批与检查点续跑、模型通道选路、官方用量回执（`usage_source = official`）、动态能力雷达与发布构建指纹串成可回查闭环。

I am a first-year undergraduate majoring in AI, learning Python and AI workflows. My lead project is **JJH Builds**, a local AI workspace and control plane that links task dispatch, independent approvals, checkpoint resume, model channel routing, official usage receipts (`usage_source = official`), an evidence-based capability radar, and build-fingerprint checks via a single `trace_id`. Next I plan to study C / C++, algorithms, and NumPy.

- **公开作品集 / Portfolio:** [jjh-python667.github.io](https://jjh-python667.github.io/) · [项目网络 / Network](https://jjh-python667.github.io/projects/network.html) · [平台书 / Platform Folio](https://jjh-python667.github.io/projects/platform-folio.html) · [平台结构树 / Architecture Tree](https://jjh-python667.github.io/projects/platform-tree.html) *(三项交互页与本轮分组改版位于作品集 [PR #12](https://github.com/jjh-python667/jjh-python667.github.io/pull/12)，待合并后随 GitHub Pages 生效)*
- **主项目案例 / Lead Case Study:** [JJH Builds 平台介绍与算法算例](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [合成工作回放 / Replay](https://jjh-python667.github.io/jjh-builds-platform-public/) · [脱敏公开仓 / Public Source](https://github.com/jjh-python667/jjh-builds-platform-public) · [独立模块示例 / Examples](https://github.com/jjh-python667/platform-module-examples)

[![GitHub public repositories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fjjh-python667&query=%24.public_repos&label=public%20repos&style=flat-square)](https://github.com/jjh-python667?tab=repositories)
[![GitHub stars received](https://img.shields.io/github/stars/jjh-python667?style=flat-square)](https://github.com/jjh-python667?tab=repositories)
[![GitHub followers](https://img.shields.io/github/followers/jjh-python667?style=flat-square)](https://github.com/jjh-python667?tab=followers)

## 近期动态 / Recent Deliveries

- **2026-12-02 · 作品集收官改版（[作品集 PR #12](https://github.com/jjh-python667/jjh-python667.github.io/pull/12)，待合并发布）。** 首页首屏与案例页接入 429 限流换路静音合成短片与 CSS 设备框，第 2 篇算例新增「输入 → 步骤 → 结果」三步数据走读；在独立页分别完成基于本地 MIT Three.js UMD 的[平台书](https://jjh-python667.github.io/projects/platform-folio.html)（沿书脊翻开、带内容翻页与镜头推入视窗）、带常驻中文名与阻尼慢速公转的[项目网络](https://jjh-python667.github.io/projects/network.html)，以及只表达真实从属关系的动态[平台结构树](https://jjh-python667.github.io/projects/platform-tree.html)（减少动态或窄屏均提供平面/文字层级降级）；首页 `#works` 按真实关系重组为旗舰平台、线上产品、本地工具与练习笔记四组。以上新页与改版将在 PR #12 合并并刷新 GitHub Pages 后上线。
- **2026-12-01 · JJH Builds 合成回放、中文文档与算法算例。** 脱敏公开仓发布了中文工作原理和数据流说明，提供请求交付、独立审批、429 限流换路和雷达升维四种分步回放，手机端也能看到当前步骤与异常。作品集案例页提供五个可复算的算法算例，原理和数据架构文档随作品集切换主题。[公开仓 PR #1](https://github.com/jjh-python667/jjh-builds-platform-public/pull/1) · [PR #2](https://github.com/jjh-python667/jjh-builds-platform-public/pull/2) · [PR #4](https://github.com/jjh-python667/jjh-builds-platform-public/pull/4) · [案例页](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [作品集 PR #4](https://github.com/jjh-python667/jjh-python667.github.io/pull/4) · [PR #8](https://github.com/jjh-python667/jjh-python667.github.io/pull/8) · [PR #9](https://github.com/jjh-python667/jjh-python667.github.io/pull/9)。
- **2026-12-01 · 平台工程独立示例。** 把动态能力雷达（模拟样本从七维逐步升到十维）和后端构建指纹（校验源码相对路径与原始字节）整理成中文示例，使用合成数据并附有本地测试。[查看示例与运行方法](https://github.com/jjh-python667/platform-module-examples)
- **2026-11-29 · 资讯台与优惠门户进展。** 提交了资讯台 GitHub 登录整合改动，目前在审阅中（[资讯台 PR #5](https://github.com/jjh-python667/newsdesk/pull/5)）；此前已修复 Deal Hunter 在 Workers 上的 GitHub 登录重定向（[Deal Hunter PR #13](https://github.com/jjh-python667/dealhunter/pull/13)）。

下面按与作品集首页 `#works` 一致的四组结构整理全部公开仓库与说明（仍以 **JJH Builds 平台**居首，保留原有七项精选顺序，并明确区分独立项目与入门练习）。

Below is the structured directory matching the four sections on my portfolio (`#works`), keeping **JJH Builds** first and preserving the featured work order while separating standalone projects and learning exercises.

## 一、旗舰平台 / Flagship Platform

### 1. 主项目 · [JJH Builds 平台（脱敏公开版）](https://github.com/jjh-python667/jjh-builds-platform-public)

`Python · TypeScript · SQLite · Local Control Plane · Studio`

在本机运行的个人 AI 工作平台（公开仓为脱敏源码快照与合成事件回放，不含本机私有配置与真实生产流量）。一次任务从 Studio 发起时签发全局追踪号 `trace_id`（把整次执行的动作串成可对账链路）：敏感操作经过**独立审批**（另一位合格复核人放行）并支持**检查点续跑**（暂停存盘、批准后接着跑）；模型调用按延迟、成功率、空闲度等六项**通道健康评分**择优选路，遇到 HTTP 429 限流先切备用通道，再按**短冷却与恢复窗口**逐步恢复权重；账本以供应商回传的 `usage_source = official`（官方用量口径）驱动**动态能力雷达**从七维向十维演进，版本切换前则通过**构建指纹**核验运行进程与源码原始字节是否一致。

Personal local AI platform published as a desensitized source snapshot and synthetic replay. Every run carries a single `trace_id` across Studio dispatch, independent approvals with checkpoint resume, six-factor channel health scoring with 429 short-cooldown recovery windows, official provider usage accounting (`usage_source = official`), an evidence-gated dynamic capability radar (7D to 10D), and pre-switch source build-fingerprint checks, paired with standalone runnable tests.

[工作回放 / Replay](https://jjh-python667.github.io/jjh-builds-platform-public/) · [案例介绍 / Case Study](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [算法算例 / Algorithms](https://jjh-python667.github.io/projects/jjh-builds-platform.html#algorithms) · [平台结构树 / Tree](https://jjh-python667.github.io/projects/platform-tree.html) · [平台书 / Folio](https://jjh-python667.github.io/projects/platform-folio.html) · [项目网络 / Network](https://jjh-python667.github.io/projects/network.html) · [脱敏公开源码 / Source](https://github.com/jjh-python667/jjh-builds-platform-public) · [独立模块示例 / Examples](https://github.com/jjh-python667/platform-module-examples)

## 二、线上产品 / Online Products

### 2. [全球羊毛情报中心 · Deal Hunter](https://github.com/jjh-python667/dealhunter)

`TypeScript · Cloudflare Workers · D1 · RSS`

基于 Cloudflare Workers（边缘无服务器运行时）与 D1（边缘 SQLite 数据库）的公开优惠门户：汇总 AI 工具、云服务与学生资源，先看中文简介再核对原文条件，提供分类筛选、本机收藏与可分享详情页，发布前通过 44 项本机测试。首页推荐榜提案（PR #4）已关闭，未合并。

A public deals portal on Cloudflare Workers and D1 pairing Chinese summaries with source-condition verification, category filters, local bookmarks, and 44 passing local tests. The proposed recommendations leaderboard (PR #4) was closed without merging.

[源码 / Source](https://github.com/jjh-python667/dealhunter) · [线上 / Live](https://dealhunter.gongjiang667.workers.dev/) · [介绍 / About](https://jjh-python667.github.io/projects/dealhunter.html) · [推荐榜 PR](https://github.com/jjh-python667/dealhunter/pull/4)

### 3. [资讯台 · Newsdesk](https://github.com/jjh-python667/newsdesk)

`JavaScript · HTML · Cloudflare Workers · D1 · RSS`

基于 Cloudflare Workers + D1 的私人 RSS 阅读台：定时采集 AI、科技与商业资讯，支持分类搜索、收藏与已读状态同步；部署实例由 Cloudflare Access 限制仅本人登录，新版前端完成 24 项本地模拟接口回归。与 Deal Hunter 仅技术主题相近，彼此独立、无共用后端。

Personal RSS inbox on Cloudflare Workers and D1 with scheduled ingestion, search, bookmarks, and read sync behind Cloudflare Access, backed by 24 local mock-API regression checks. Independent from Deal Hunter with no shared backend.

[源码 / Source](https://github.com/jjh-python667/newsdesk) · [介绍 / About](https://jjh-python667.github.io/projects/newsdesk.html)

### 站内公开门户 · [公开作品集 · jjh-python667.github.io](https://github.com/jjh-python667/jjh-python667.github.io)

`HTML · CSS · JavaScript · Node.js · GitHub Actions`

采用零额外 npm 依赖的自建 Node.js 静态构建并发布在 GitHub Pages 的个人作品集，集中展示 JJH Builds 平台案例与上述项目，并通过 `npm run patrol` 与 GitHub Actions 每日巡检站内外链接、首页 SHA-256 基线和无障碍指标。

Static portfolio built with zero-npm-dependency Node.js scripts and published on GitHub Pages, featuring daily GitHub Actions link, homepage hash baseline, and accessibility patrols.

[源码 / Source](https://github.com/jjh-python667/jjh-python667.github.io) · [打开 / Open](https://jjh-python667.github.io/)

## 三、本地工具 / Local Tools

### 4. [案头 · ANTOU Office Agent](https://github.com/jjh-python667/antou-office-agent)

`Python · JavaScript · HTML · SQLite · DeepSeek API · openpyxl · python-docx`

本地办公 Agent 原型（v3.2）：支持流式正文输出、任务取消、本机会话与任务历史，通过工具调用在本机直接生成 Excel 表格与 Word 文档（47 项本地测试通过，无公网 Agent 后端；真实云端与 Office 应用内版式验收待补）。

Local office assistant prototype (v3.2) with streaming responses, task cancellation, SQLite session/task history, and tool calls producing Excel (`openpyxl`) and Word (`python-docx`) files locally, passing 47 local tests with no public agent backend.

[源码 / Source](https://github.com/jjh-python667/antou-office-agent) · [介绍 / About](https://jjh-python667.github.io/projects/antou-office-agent.html)

### 5. [学习搭子 · Personal Learning Agent](https://github.com/jjh-python667/personal-learning-agent)

`Python · FastAPI · Uvicorn · SQLite · DeepSeek API · QQ Bot`

个人学习 Agent 原型（v0.4.0）：上传 PDF、Word、TXT 或 Markdown 资料，按「讲解 → 出题 → 答题 → 继续」节奏做可暂停再继续的分步练习；支持网页端与官方 QQ 机器人入口，新增邀请登录与多用户数据隔离（本地 51 项测试通过，公网试用准备中）。

Personal learning agent prototype (v0.4.0) built with FastAPI and SQLite: upload study files and practice in resumable `explain → quiz → answer → continue` steps via web UI or QQ bot, with invite-based user isolation and 51 passing local tests.

[源码 / Source](https://github.com/jjh-python667/personal-learning-agent) · [介绍 / About](https://jjh-python667.github.io/projects/personal-learning-agent.html) · [站内学习示例 / Demo](https://jjh-python667.github.io/agent.html)

## 四、练习、笔记与个人记录 / Practice, Notes & Logs

### 6. [星球大战 mini · star-wars-mini](https://github.com/jjh-python667/star-wars-mini)

`Python · Pygame`

参考《Python 编程：从入门到实践》外星人入侵制作的 Pygame 入门射击练习：修复子弹与生命边界，加入暂停与窗口失焦保护，30 项回归测试通过；独立入门练习，与 JJH Builds 平台无连接关系。

A Python / Pygame beginner shooter exercise with boundary fixes, pause/focus protection, and 30 passing regression tests; standalone exercise unrelated to JJH Builds.

[源码 / Source](https://github.com/jjh-python667/star-wars-mini) · [介绍 / About](https://jjh-python667.github.io/projects/star-wars-mini.html)

### 7. [AI 工具工作流笔记 · grokbot-workflow-notes](https://github.com/jjh-python667/grokbot-workflow-notes)

`Markdown · 工作流笔记`

开发中的概念笔记，记录连续对话、异步任务与多角色分工的边界思考；不是产品源码，仓库里也没有密钥。

Conceptual notes on continuous conversation, async tasks, and multi-role workflow boundaries. Not product source code and contains no secrets.

[源码 / Source](https://github.com/jjh-python667/grokbot-workflow-notes) · [介绍 / About](https://jjh-python667.github.io/projects/grokbot-workflow-notes.html)

### 个人部署文档 · [大肥鱼 · 雨酱](https://github.com/jjh-python667/yujiang-deepseek)

`JavaScript · Node.js`

「雨酱」的个人本地部署记录：整理 DeepSeek 工作台接入 QQ、B 站和桌宠的配置边界，并公开两项可独立测试的 MIT 集成组件（QQ 登录账号校验、B 站收件箱读取）。

Personal deployment notes for 雨酱 documenting local DeepSeek integration boundaries, plus two standalone MIT components (QQ login check and Bilibili inbox reader).

[源码 / Source](https://github.com/jjh-python667/yujiang-deepseek) · [介绍 / About](https://jjh-python667.github.io/projects/yujiang-deepseek.html)

### 早期自学仓库 · [python-learning](https://github.com/jjh-python667/python-learning)

`Python`

目前只放了 `hello.py`，更多练习（函数、类、文件读写）还没整理进仓库。

So far it only includes `hello.py`. More exercises (functions, classes, and file I/O) are not in the repository yet.

[源码 / Source](https://github.com/jjh-python667/python-learning)

---

欢迎到对应仓库的 Issues 里提问。

Questions are welcome in the Issues of the matching repository.
