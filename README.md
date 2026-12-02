# 工匠

我是人工智能专业的大一学生，正在学习 Python 与 AI 工作流。当前投入最多精力的主项目是 **JJH Builds 平台**——一套在本机运行的个人 AI 工作平台，用来把任务发起、独立审批、模型选路、用量回执和能力雷达串成可回查的闭环。

I am a first-year undergraduate majoring in AI, learning Python and AI workflows. My lead project is **JJH Builds**, a local AI workspace and control plane that connects task dispatch, approvals, model routing, usage receipts, and an evidence-based capability radar. Next I plan to study C / C++, algorithms, and NumPy.

- **公开作品集 / Portfolio:** [jjh-python667.github.io](https://jjh-python667.github.io/) · [项目网络 / Network](https://jjh-python667.github.io/projects/network.html) · [平台书 / Platform Folio](https://jjh-python667.github.io/projects/platform-folio.html)
- **主项目案例 / Lead Case Study:** [JJH Builds 平台介绍与算法算例](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [合成工作回放 / Replay](https://jjh-python667.github.io/jjh-builds-platform-public/) · [脱敏公开仓 / Public Source](https://github.com/jjh-python667/jjh-builds-platform-public)

[![GitHub public repositories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fjjh-python667&query=%24.public_repos&label=public%20repos&style=flat-square)](https://github.com/jjh-python667?tab=repositories)
[![GitHub stars received](https://img.shields.io/github/stars/jjh-python667?style=flat-square)](https://github.com/jjh-python667?tab=repositories)
[![GitHub followers](https://img.shields.io/github/followers/jjh-python667?style=flat-square)](https://github.com/jjh-python667?tab=followers)

## 近期动态 / Recent Deliveries

- **2026-12-02 · 作品集动态预览、429 算法走读、项目网络与平台书。** 首页主预览接入 429 限流换路静音短片与 CSS 设备框；案例页第 2 篇算法增加「输入 → 步骤 → 结果」三步走读；新增按真实关系整理的[项目网络](https://jjh-python667.github.io/projects/network.html)与独立[平台书页](https://jjh-python667.github.io/projects/platform-folio.html)（均提供平面降级与键盘阅读支持）。
- **2026-12-01 · JJH Builds 合成回放、中文文档与算法算例。** 脱敏公开仓发布了中文工作原理和数据流说明，提供请求交付、独立审批、429 限流换路和雷达升维四种分步回放，手机端也能看到当前步骤与异常。作品集案例页提供五个可复算的算法算例，原理和数据架构文档随作品集切换主题。[公开仓 PR #1](https://github.com/jjh-python667/jjh-builds-platform-public/pull/1) · [PR #2](https://github.com/jjh-python667/jjh-builds-platform-public/pull/2) · [PR #4](https://github.com/jjh-python667/jjh-builds-platform-public/pull/4) · [案例页](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [作品集 PR #4](https://github.com/jjh-python667/jjh-python667.github.io/pull/4) · [PR #8](https://github.com/jjh-python667/jjh-python667.github.io/pull/8) · [PR #9](https://github.com/jjh-python667/jjh-python667.github.io/pull/9)。
- **2026-12-01 · 平台工程独立示例。** 把动态能力雷达（模拟样本从七维逐步升到十维）和后端构建指纹（校验源码相对路径与原始字节）整理成中文示例，使用合成数据并附有本地测试。[查看示例与运行方法](https://github.com/jjh-python667/platform-module-examples)
- **2026-11-29 · 资讯台与优惠门户进展。** 提交了资讯台 GitHub 登录整合改动，目前在审阅中（[资讯台 PR #5](https://github.com/jjh-python667/newsdesk/pull/5)）；此前已修复 Deal Hunter 在 Workers 上的 GitHub 登录重定向（[Deal Hunter PR #13](https://github.com/jjh-python667/dealhunter/pull/13)）。

下面是我整理的公开项目、笔记和练习（顺序与作品集精选对齐）。

Below is a selection of my public projects, notes, and exercises, ordered with **JJH Builds** first to match the portfolio.

## 精选作品 / Featured Work

### 主项目 · [JJH Builds 平台（脱敏公开版）](https://github.com/jjh-python667/jjh-builds-platform-public)

`Python · TypeScript · SQLite · Local Control Plane · Studio`

本机运行的个人 AI 工作平台（公开仓为脱敏源码快照与合成数据回放）：通过 Studio 发起任务并回查状态，用同一追踪号串起独立审批、检查点续跑、模型通道选路、用量回执、动态能力雷达与发布源码指纹核验；另提供可独立本地运行并带测试的模块示例仓。

Personal local AI platform (published as a desensitized source snapshot and synthetic replay): connects Studio task dispatch, independent approvals, checkpoint resume, model channel routing, usage receipts, dynamic capability radar, and build fingerprint verification, with standalone runnable module examples and local tests.

[工作回放 / Replay](https://jjh-python667.github.io/jjh-builds-platform-public/) · [案例介绍 / Case Study](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [算法算例 / Algorithms](https://jjh-python667.github.io/projects/jjh-builds-platform.html#algorithms) · [公开源码 / Source](https://github.com/jjh-python667/jjh-builds-platform-public) · [模块示例 / Examples](https://github.com/jjh-python667/platform-module-examples) · [开发记录 / Development Log](https://jjh-python667.github.io/projects/jjh-builds-platform.html#dev-log)

### [全球羊毛情报中心 · Deal Hunter](https://github.com/jjh-python667/dealhunter)

`TypeScript · Cloudflare Workers · D1`

用 Cloudflare Workers 和 D1 汇总公开优惠，先看中文简介、再核对原文条件。门户首页、AI 与云服务频道和可分享的详情页已上线。首页推荐榜提案（PR #4）已关闭，未合并。

A public deals portal on Cloudflare Workers and D1 that pairs Chinese summaries with source-condition checks, featuring AI and cloud channels and shareable deal pages. The proposed recommendations leaderboard (PR #4) was closed without merging.

[源码 / Source](https://github.com/jjh-python667/dealhunter) · [线上 / Live](https://dealhunter.gongjiang667.workers.dev/) · [介绍 / About](https://jjh-python667.github.io/projects/dealhunter.html) · [推荐榜 PR](https://github.com/jjh-python667/dealhunter/pull/4)

### [资讯台 · Newsdesk](https://github.com/jjh-python667/newsdesk)

`JavaScript · HTML · Cloudflare Workers · D1`

自己的 AI、科技与商业资讯收件箱，用 Cloudflare Workers 和 D1 做 RSS 采集、搜索、收藏和已读同步；部署好的私人实例通过 Access 限制本人登录。

Personal inbox for AI, technology, and business news on Cloudflare Workers and D1, with RSS collection, search, bookmarks, and read state. The deployed instance requires the owner to sign in.

[源码 / Source](https://github.com/jjh-python667/newsdesk) · [介绍 / About](https://jjh-python667.github.io/projects/newsdesk.html)

### [案头 · ANTOU Office Agent](https://github.com/jjh-python667/antou-office-agent)

`Python · JavaScript · HTML · openpyxl · python-docx`

本地办公助手（v3.2）：可以讨论任务，也可以连续调用工具生成 Excel 和 Word；在本机运行，47 项本地测试通过，没有公网 Agent 后端。

Local office assistant (v3.2). It can discuss a task and call tools to produce Excel and Word. It runs on the local machine with 47 passing local tests and no public agent backend.

[源码 / Source](https://github.com/jjh-python667/antou-office-agent) · [介绍 / About](https://jjh-python667.github.io/projects/antou-office-agent.html)

### [学习搭子 · Personal Learning Agent](https://github.com/jjh-python667/personal-learning-agent)

`Python · FastAPI · Uvicorn · SQLite`

个人学习 Agent（v0.4.0）：上传 PDF、Word、TXT 或 Markdown，在网页或官方 QQ 机器人里按「讲解 → 出题 → 答题 → 继续」练习；已加入邀请登录与多用户隔离（本地 51 项测试通过）。

Personal learning agent (v0.4.0). Upload a PDF, Word, TXT, or Markdown file, then practice the sequence of explanation, quiz, answer, and continue on the web page or through the QQ bot, with invite-based account isolation.

[源码 / Source](https://github.com/jjh-python667/personal-learning-agent) · [介绍 / About](https://jjh-python667.github.io/projects/personal-learning-agent.html)

### [星球大战 mini · star-wars-mini](https://github.com/jjh-python667/star-wars-mini)

`Python · Pygame`

参考《Python 编程：从入门到实践》里的「外星人入侵」，用 Python 和 Pygame 做的射击小游戏练习（修复边界与暂停保护，30 项回归测试通过）。

A Python and Pygame shooter exercise based on the Alien Invasion project in *Python Crash Course*, with boundary fixes, pause/focus protection, and 30 regression tests.

[源码 / Source](https://github.com/jjh-python667/star-wars-mini) · [介绍 / About](https://jjh-python667.github.io/projects/star-wars-mini.html)

### [AI 工具工作流笔记 · grokbot-workflow-notes](https://github.com/jjh-python667/grokbot-workflow-notes)

关于连续对话、异步任务和多角色分工的概念笔记；不是产品源码，仓库里也没有密钥。

Conceptual notes on continuous conversation, async tasks, and multi-role work. This is not product source code, and the repository contains no secrets.

[源码 / Source](https://github.com/jjh-python667/grokbot-workflow-notes) · [介绍 / About](https://jjh-python667.github.io/projects/grokbot-workflow-notes.html)

## 作品集与其他记录 / Portfolio and Other Notes

### [作品集 · jjh-python667.github.io](https://github.com/jjh-python667/jjh-python667.github.io)

`HTML · CSS · JavaScript · Node.js · GitHub Actions`

用无额外 npm 依赖的自建脚本构建并通过 GitHub Pages 发布的静态作品集，集中展示 JJH Builds 案例与上述公开项目，附有每日链接与无障碍巡检。

Static portfolio built with zero-npm-dependency Node.js scripts and published on GitHub Pages, featuring the JJH Builds case study and automated daily link and accessibility patrols.

[源码 / Source](https://github.com/jjh-python667/jjh-python667.github.io) · [打开 / Open](https://jjh-python667.github.io/)

### [大肥鱼 · 雨酱](https://github.com/jjh-python667/yujiang-deepseek)

`JavaScript · Node.js`

「雨酱」的个人部署笔记：把本机 DeepSeek 工作台接到 QQ、B 站和桌宠，并公开两项可独立测试的 MIT 组件（QQ 登录账号校验、B 站收件箱读取）。

Personal deployment notes for 雨酱: a local DeepSeek workspace connected to QQ, Bilibili, and a desktop pet, plus two MIT components for a QQ login check and a Bilibili inbox reader.

[源码 / Source](https://github.com/jjh-python667/yujiang-deepseek) · [介绍 / About](https://jjh-python667.github.io/projects/yujiang-deepseek.html)

### [python-learning](https://github.com/jjh-python667/python-learning)

`Python`

目前只放了 `hello.py`，更多练习（函数、类、文件读写）还没整理进仓库。

So far it only includes `hello.py`. More exercises (functions, classes, and file I/O) are not in the repository yet.

[源码 / Source](https://github.com/jjh-python667/python-learning)

欢迎到对应仓库的 Issues 里提问。

Questions are welcome in the Issues of the matching repository.
