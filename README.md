<div align="center">

# 工匠 · jjh-python667

**人工智能专业大一学生 · 可审计 AI 工作流 · 确定性跑团桌面端 · Rust 多环境隔离 · 三维交互 Web 作品集**

*First-year AI Undergraduate · Auditable AI Workflows · Deterministic TRPG Desktop · Systems Isolation · Interactive 3D Web*

[![3D Portfolio](https://img.shields.io/badge/3D_Portfolio-jjhbuilds.com-9A6B1F?style=flat-square)](https://jjhbuilds.com/)
[![TRPG Chronicle](https://img.shields.io/badge/TRPG_Chronicle-v2.0.0_Desktop-8C5A2B?style=flat-square)](https://github.com/jjh-python667/tavern-chronicle)
[![GitHub Pages](https://img.shields.io/badge/Pages_Mirror-jjh--python667.github.io-2F4858?style=flat-square)](https://jjh-python667.github.io/)
[![429 Replay](https://img.shields.io/badge/429_Replay-Interactive_Demo-B45309?style=flat-square)](https://jjh-python667.github.io/jjh-builds-platform-public/?scenario=fallback&step=3)
[![Public Repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fjjh-python667&query=%24.public_repos&label=public%20repos&style=flat-square&color=374151)](https://github.com/jjh-python667?tab=repositories)
[![GitHub Stars](https://img.shields.io/github/stars/jjh-python667?style=flat-square&color=9A6B1F)](https://github.com/jjh-python667?tab=repositories)
[![GitHub Followers](https://img.shields.io/github/followers/jjh-python667?style=flat-square&color=2F4858)](https://github.com/jjh-python667?tab=followers)

[三维典藏书作品集](https://jjhbuilds.com/) · [跑团编年史案例](https://jjh-python667.github.io/projects/tavern-chronicle.html) · [Pages 镜像](https://jjh-python667.github.io/) · [JJH Builds 案例与算例](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [429 换路回放](https://jjh-python667.github.io/jjh-builds-platform-public/?scenario=fallback&step=3) · [隔离架构沙盘](https://jjh-python667.github.io/projects/isolation-architecture.html) · [平台结构树](https://jjh-python667.github.io/projects/platform-tree.html) · [项目网络](https://jjh-python667.github.io/projects/network.html)

</div>

---

## 近期发布 · Latest releases

**2026-12-19** · 为准备期末考试，我把制卡、模拟考和错题复习串了起来。讲义里的公式可以做成闪卡，模拟考答错的题会回到错题本，下一轮复习还能接着上次的进度。

| 版本 | 可以直接试什么 | 验证记录 |
| :--- | :--- | :--- |
| [AI 期末冲刺工作台 v1.0.0](https://github.com/jjh-python667/ai-finals-workbench/releases/tag/v1.0.0) | 用 24 张起步卡试一次 FSRS-5 复习，离线查看公式和分步推导。 | [Node 22 / 24 各 44 项](https://github.com/jjh-python667/ai-finals-workbench/actions/runs/50479120814) |
| [AIStudyPlugins v1.1.0](https://github.com/jjh-python667/AIStudyPlugins/releases/tag/v1.1.0) | 从讲义提取候选卡，导出 Anki TSV，或直接同步到工作台。 | [4 个插件、6 个 MCP 工具](https://github.com/jjh-python667/AIStudyPlugins/actions/runs/50479128606) |
| [tg-comic-dl v1.0.0](https://github.com/jjh-python667/tg-comic-dl/releases/tag/v1.0.0) | 不登录 Telegram 也能用示例包体验封面墙和内置阅读器。 | [Python 3.9 / 3.11 各 204 项，UI 4 项](https://github.com/jjh-python667/tg-comic-dl/actions/runs/50483878705) |

[个人成长记录](https://jjh-python667.github.io/#growth) · [历次交付](https://jjh-python667.github.io/#updates) · [主页更新日志](https://github.com/jjh-python667/jjh-python667/blob/main/CHANGELOG.md)

---

## 关于我 · About Me

我是人工智能专业的大一学生，专注于**可追踪、可复核的 AI 工作流、确定性互动软件与系统原型**。目前投入最多的是 **跑团编年史（TRPG Chronicle）确定性桌面端与联机跑团引擎**、**JJH Builds 本地 AI 工作平台**、**12-Crate Rust 多环境隔离与 VM 快照原型**，以及首页采用 Three.js 手工三维纸雕典藏书的个人作品集。我习惯先理清状态机、隔离边界和核对口径，再借助 AI 编程助手完成实现、本地测试与迭代；公开仓库里的内容均经过脱敏，并尽量附带可复现的测试或合成回放。

I am a first-year undergraduate majoring in AI, building **auditable AI workflows**, **deterministic interactive desktop apps**, **process/VM isolation prototypes**, and **interactive 3D web products**. My current work centers on **TRPG Chronicle** (a Tauri v2 + React 19 + Fastify + `node:sqlite` event-sourced CoC 7e & D&D 5e tabletop with seat-scoped Fog of War and LAN/mobile multiplayer), **JJH Builds** (a local AI control plane linked end-to-end by a single `trace_id`), a **12-crate Rust multi-environment isolation prototype**, live **Cloudflare Workers + D1** web apps, and a **Three.js 3D interactive archive book portfolio**. Next, I plan to deepen my foundations in **C / C++**, **algorithms**, and **NumPy**.

---

## 主项目核心闭环 · JJH Builds Architecture

一次任务从 Studio 发起时签发唯一 `trace_id`，串联独立审批与检查点续跑、六因子路由与 429 短冷却换路、`usage_source = official` 用量回执、7D→10D 证据驱动能力雷达，以及发布前的源码构建指纹核验：

```mermaid
flowchart LR
  S["Studio 工作台 · 签发 trace_id"] --> C["控制面 · 状态机 / 独立审批 / 检查点"]
  C --> R["六因子路由 · 遇 429 切备用并短冷却"]
  C --> W["Worker / 隔离执行节点"]
  R --> E["独立回执 · usage_source = official"]
  W --> E
  E --> D["证据雷达 7D→10D & 编年快照"]
  F["源码构建指纹 · 发布预检"] --> C
  D --> S
```

---

## 精选代表作 · Featured Works

### 一、旗舰平台与系统原型 · Flagship & Systems

| 项目 | 核心方向与已验证能力 | 入口 |
| :--- | :--- | :--- |
| **[跑团编年史 · TRPG Chronicle `v2.0.0`](https://github.com/jjh-python667/tavern-chronicle)**<br>`TypeScript · Tauri v2 · React 19 · Fastify · node:sqlite` | 面向 CoC 7e 与 D&D 5e 的确定性事件溯源桌面端与手机扫码联机跑团软件：内置**新手 2 分钟 4 拍冷开场**（零 API Key 离线即玩）与 2×2 实时胜率引导；联机支持**房主单端配模型/全桌免装免 Key 扫码共享**与 `403` 密钥隔离（真人 KP 默认零模型消耗），服务端权威裁决全部骰点/理智/法术位/推理与命运卡，AI 仅提议意图与写旁白；含全路径战争迷雾、WS 断线补拉与幂等、AI 隐形导演动态难度、道具/推理板/活态 NPC/神谕与结团海报闭环、**31 个可玩世界 + 2 部 AI 旗舰剧场**（《第十三件拍品》《白昼溺亡于第四站台》）、**12 套带动态交互门与服务端暗门隔离的 VTT 战图**、**36 幅复古水彩插画**与**三层动态背景**；通过 **315 项测试**（core `163` + server `152`）、**300 局模拟**及 **16 套 Edge 回归**。 | [作品集展示与截图](https://jjh-python667.github.io/projects/tavern-chronicle.html) · [新手与机制详解](https://jjh-python667.github.io/projects/tavern-chronicle.html#beginner) · [源码与说明](https://github.com/jjh-python667/tavern-chronicle) · [架构不变量](https://github.com/jjh-python667/tavern-chronicle/blob/main/docs/ARCHITECTURE.md) · [v2.0.0 发布说明](https://github.com/jjh-python667/tavern-chronicle/blob/main/RELEASE_NOTES_V200.md) |
| **[JJH Builds 平台](https://github.com/jjh-python667/jjh-builds-platform-public)**<br>`Python · TypeScript · SQLite` | 本地 AI 工作平台与控制面脱敏公开版：单 `trace_id` 闭环、独立审批与检查点续跑、六因子路由评分与 429 冷却恢复窗口、官方用量回执、7D→10D 动态雷达与构建指纹；附 6 个可独立打包模块与 4 种合成工作回放。 | [公开源码](https://github.com/jjh-python667/jjh-builds-platform-public) · [429 回放](https://jjh-python667.github.io/jjh-builds-platform-public/?scenario=fallback&step=3) · [案例与 5 算例](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [独立短示例](https://github.com/jjh-python667/platform-module-examples) |
| **[JJH Browser & 隔离执行流水线](https://jjh-python667.github.io/projects/isolation-architecture.html)**<br>`Rust · Win32 · VM · SQLite` | 12-Crate Rust 多环境隔离原型：基于 Win32 JobObject、独占 Profile 锁与 AES-GCM 凭证保护构建 L1 进程沙箱，叠加 L2 虚拟机快照边界与 L3 单舱熔断调度状态机；公开脱敏架构专题与交互沙盘。 | [源码](https://github.com/jjh-python667/jjh-browser-v1-m1) · [架构专题与沙盘](https://jjh-python667.github.io/projects/isolation-architecture.html) |
| **[三维典藏书作品集](https://github.com/jjh-python667/jjh-python667.github.io)**<br>`Three.js · WebGL · GSAP · Node.js` | 桌面端五章实时三维纸雕古籍开场（金丝步步锦、429 穿窗微缩展厅、三层隔离拉签、手账抽卡、宝塔日晷）、动态光绸背景与多档 GPU 自适应帧率；移动端与减少动态自动零 WebGL 回退；含 7 项自动化 QA 门禁与每日巡检。 | [主站体验](https://jjhbuilds.com/) · [Pages 镜像](https://jjh-python667.github.io/) · [源码](https://github.com/jjh-python667/jjh-python667.github.io) |

### 二、线上边缘产品 · Live Edge Products

| 项目 | 核心方向与已验证能力 | 入口 |
| :--- | :--- | :--- |
| **[全球羊毛情报中心 · Deal Hunter](https://github.com/jjh-python667/dealhunter)**<br>`TypeScript · Cloudflare Workers · D1 · RSS` | 边缘公开优惠门户（门户首页、AI/云频道、完整看板、快照缓存与可选 GitHub 登录同步）；原文未写明的条件一律标「待核实」不补造，通过 **181 项本地测试** 与 **33 项浏览器验收**。 | [线上门户](https://dealhunter.gongjiangcai.workers.dev/) · [源码](https://github.com/jjh-python667/dealhunter) · [介绍](https://jjh-python667.github.io/projects/dealhunter.html) |
| **[资讯台 · Newsdesk](https://github.com/jjh-python667/newsdesk)**<br>`JavaScript · Cloudflare Workers · D1 · Access` | 个人 RSS 聚合与阅读台，25 源定时采集与健康诊断，Cloudflare Access RS256 鉴权保护，独立于 Deal Hunter；完成 **26 项本地回归测试**。 | [源码](https://github.com/jjh-python667/newsdesk) · [介绍](https://jjh-python667.github.io/projects/newsdesk.html) |

### 三、本地 AI Agent 工具 · Local Agents

| 项目 | 核心方向与已验证能力 | 入口 |
| :--- | :--- | :--- |
| **[案头 · ANTOU Office Agent `v3.2`](https://github.com/jjh-python667/antou-office-agent)**<br>`Python · SQLite · openpyxl · python-docx` | 仅监听 `127.0.0.1` 的本地办公 Agent：7 家模型预设、流式输出、保守上下文预算、任务取消与本机会话历史，使用 `Decimal` 汇总金额并校验生成 Excel / Word；**47 项本地测试通过**。 | [源码](https://github.com/jjh-python667/antou-office-agent) · [介绍](https://jjh-python667.github.io/projects/antou-office-agent.html) |
| **[学习搭子 · Personal Learning Agent `v0.4.0`](https://github.com/jjh-python667/personal-learning-agent)**<br>`Python · FastAPI · SQLite · QQ Bot` | 上传 PDF / DOCX / TXT / MD 按「讲解 → 出题 → 答题 → 续学」分块精学，支持管理员网页邀请与多用户隔离及可选官方 QQ 机器人；**51 项本地测试通过**。 | [源码](https://github.com/jjh-python667/personal-learning-agent) · [介绍](https://jjh-python667.github.io/projects/personal-learning-agent.html) · [免登录示例](https://jjh-python667.github.io/agent.html) |

---

## 全项目演进时间轴与理性难度总览 · Full Timeline & Honest Difficulty

```mermaid
flowchart LR
  P1["Phase 1 · 2026-10~11初 · 起步与基础练习 · L1.0-1.5"] --> P2["Phase 2 · 2026-11上 · 本地 Agent 与集成 · L2.0-2.8"]
  P2 --> P3["Phase 3 · 2026-11中 · 边缘全栈产品上线 · L2.5-3.0"]
  P3 --> P4["Phase 4 · 2026-12 · 控制面 / 3D WebGL / 隔离原型 / 跑团桌面端 · L3.5"]
  P4 -.-> P5["下一阶段目标 · L4.0+ 生产级系统与底层深化"]
```

> **理性难度标尺（满分 5.0，按通用软件工程标准保守自评，不虚标）：**
> - **`1.0 – 1.5 / 5`**（入门基础）：单文件/教材练习、概念笔记或主页信息整理。
> - **`2.0 – 2.5 / 5`**（单模块 / 小型应用）：独立可测组件、轻量集成或功能边界清晰的单体 Web/Agent 原型。
> - **`2.8 – 3.5 / 5`**（中型全栈 / 复杂原型）：多模块联动、边缘缓存与鉴权、状态机对账控制面、实时 WebGL 渲染调优或 OS 级隔离原型。
> - **`4.0 – 5.0 / 5`**（生产级高并发 / 分布式或安全审计级基础设施）：**当前大一阶段尚无项目达到此档，留作后续工程成长目标。** 多数项目代码与测试在 AI 编程助手协作下完成实现与验证，评分已按真实复杂度和未完成验证项客观压低。

截至 2026-12-19，共收录 **20 个公开仓库**和 **1 项隔离架构展陈专题**。时间轴按项目进展排列，难度栏的「—」表示暂未自评。

| 时间 | 项目 | 核心总结（做什么与现况） | 理性难度 | 客观评分依据与边界 |
| :--- | :--- | :--- | :--- | :--- |
| `2026-10-12` | **[python-learning](https://github.com/jjh-python667/python-learning)** | 大一 Python 自学起点仓，目前仅收录 `hello.py` 与基础规范配置。 | `★☆☆☆☆`<br>`1.0 / 5` | 单文件打印练习，零外部依赖，记录最原始起点。 |
| `2026-11-01` | **[grokbot-workflow-notes](https://github.com/jjh-python667/grokbot-workflow-notes)** | 连续对话、异步任务、例程与多角色边界的 Markdown 概念笔记。 | `★☆☆☆☆`<br>`1.0 / 5` | 纯文档梳理，不含可执行代码与自动化测试，重点在概念与脱敏边界。 |
| `2026-11-01` | **[star-wars-mini](https://github.com/jjh-python667/star-wars-mini)** | Pygame 纵向射击入门练习，补齐暂停、失焦保护、原子写高分与 30 项回归测试。 | `★☆☆☆☆`<br>`1.5 / 5` | 参考教材的单机游戏循环练习；加分点在边界修复与跨平台无头 CI 测试。 |
| `2026-11-02` | **[jjh-python667](https://github.com/jjh-python667/jjh-python667)** | GitHub 个人主页仓库，统一聚合自我介绍、架构图与全项目时间轴。 | `★☆☆☆☆`<br>`1.0 / 5` | 文档与信息架构呈现，不含运行代码。 |
| `2026-11-02`<br>→ `11-05` | **[personal-learning-agent](https://github.com/jjh-python667/personal-learning-agent)**<br>`v0.4.0` | FastAPI + SQLite 个人学习 Agent：文档解析、分块精学状态机、网页邀请多用户隔离与可选 QQ 桥接（51 项测试）。 | `★★☆☆☆`<br>`2.5 / 5` | 涵盖鉴权、游标防误推进与文件提取；检索为关键词非向量，公网 HTTPS 与真机联调待补。 |
| `2026-11-04` | **[yujiang-deepseek](https://github.com/jjh-python667/yujiang-deepseek)** | 本机 DeepSeek 多渠道接入部署笔记，公开 2 项独立 MIT 组件（OneBot 账号校验、B 站只读收件箱）。 | `★★☆☆☆`<br>`2.0 / 5` | 公开部分为两项轻量轮询/守卫组件与运维记录，主工作台与语音/生图服务留在本机。 |
| `2026-11-09` | **[antou-office-agent](https://github.com/jjh-python667/antou-office-agent)**<br>`v3.2` | 仅监听 `127.0.0.1` 的本地办公 Agent：7 家模型流式适配、上下文预算、`Decimal` 表格汇总与回读校验（47 项测试）。 | `★★★☆☆`<br>`2.8 / 5` | SSE 流解析、多厂商协议差异、金额精度与重启中断恢复较细致；单机单任务原型，无分布式复杂度。 |
| `2026-11-09` | **[newsdesk](https://github.com/jjh-python667/newsdesk)** | Cloudflare Workers + D1 私人 RSS 阅读台：25 源并发采集、URL 去重、Access RS256 验签（26 项回归）。 | `★★☆☆☆`<br>`2.5 / 5` | 边缘全栈单 Worker 应用，涉及 RS256 校验与 Service Binding 拆分采集；仅面向个人低并发。 |
| `2026-11-10`<br>→ `11-15` | **[dealhunter](https://github.com/jjh-python667/dealhunter)** | Cloudflare Workers + D1 公开优惠门户：多频道、D1 gzip 快照缓存、可选 GitHub OAuth 同步与防刷反馈（181 项测试 + 33 项浏览器验收）。 | `★★★☆☆`<br>`3.0 / 5` | 真正公网上线的边缘全栈产品，涉及缓存分层失效、防刷限流与较完备测试矩阵；体量属中小型站点。 |
| `2026-12-01` | **[platform-module-examples](https://github.com/jjh-python667/platform-module-examples)** | 从主平台抽离的 7D→10D 雷达投影（Node.js，6 项测试）与源码字节构建指纹（Python，3 项测试）中文短示例。 | `★★☆☆☆`<br>`2.0 / 5` | 两个精炼自包含模块，设计思路清晰且 1 分钟可复现，整体规模较小。 |
| `2026-12-01`<br>→ `12-06` | **[jjh-builds-platform-public](https://github.com/jjh-python667/jjh-builds-platform-public)** | 本地 AI 工作平台脱敏公开版：单 `trace_id` 状态机、独立审批与检查点、六因子路由与 429 恢复窗口、官方回执、动态雷达、构建指纹与 4 种回放。 | `★★★☆☆`<br>`3.5 / 5` | **当前架构联动最复杂项**：涵盖事务/幂等/乐观锁与容错选路；仍属单机控制面原型，未经公网高并发实战。 |
| `2026-11-09`<br>→ `12-19` | **[jjh-python667.github.io](https://github.com/jjh-python667/jjh-python667.github.io)** | 个人三维典藏书作品集：五章 WebGL 纸雕翻书、自定义着色器、GPU 分档与帧率调优（首帧/翻页卡顿压降）、零 WebGL 降级、收录 10 项精选作品与《跑团编年史 v2.0.0》详尽案例/实机截图、7 项 QA 门禁与每日巡检。 | `★★★☆☆`<br>`3.5 / 5` | 静态站骨架不复杂，真正难点在 Three.js 几何/着色器编排与真实帧率排障；无后端业务状态。 |
| `2026-12-05`<br>*(专题展陈)* | **[JJH Browser & 隔离流水线](https://jjh-python667.github.io/projects/isolation-architecture.html)** | 12-Crate Rust 多环境隔离原型（Win32 JobObject、独占 Profile 锁、AES-GCM 凭证保护）与 VM 快照边界，目前公开脱敏架构专题与交互沙盘。 | `★★★☆☆`<br>`3.5 / 5` | 触及 Windows 进程隔离原语与多层故障边界，门槛高于常规 Web 应用；[Rust 原型源码](https://github.com/jjh-python667/jjh-browser-v1-m1)已公开，专题页展示合成场景。 |
| `2026-12-10`<br>→ `12-16` | **[tavern-chronicle](https://github.com/jjh-python667/tavern-chronicle)** | 跑团编年史 `v2.0.0`（[作品集案例](https://jjh-python667.github.io/projects/tavern-chronicle.html) · Tauri v2 + React 19 + Fastify + `node:sqlite`）：CoC 7e / D&D 5e 确定性事件溯源桌面与局域网联机跑团端，含席位级战争迷雾、WS 增量补拉、31 个可玩世界 + 2 部 AI 旗舰剧场、12 张带服务端暗门隔离交互门的 VTT 战图、36 幅水彩插画、场景探索点与三层动态背景（315 项测试 + 300 局模拟 + 16 套 Edge 回归）。 | `★★★☆☆`<br>`3.5 / 5` | 事件溯源重放、分支隔离/锁骰、暗门/盲区受众过滤与 Sidecar 桌面封装链路完整；属单房主局域网/隧道桌游端，真机触屏、耳机听感与长时多人联机压测待补。 |
| `2026-12-18` | **[day1-gradebook](https://github.com/jjh-python667/day1-gradebook)** | 用 Python 实现成绩册，练习为类编写单元测试。 | — | 仅用标准库，可直接运行 `unittest`。 |
| `2026-12-18` | **[account-hub](https://github.com/jjh-python667/account-hub)** | 在本机查看多个 AI 平台的账号和额度。 | — | 本机面板依赖 Windows UI Automation。 |
| `2026-12-18` | **[jjh-browser-v1-m1](https://github.com/jjh-python667/jjh-browser-v1-m1)** | 公开 JJH Browser 的 12 个 Rust crate，展示如何管理不同浏览器环境和伴随进程。 | — | 用 Win32 作业对象管理进程树，用独占锁避免重复打开同一份配置。 |
| `2026-12-18` | **[sys-compress-pack](https://github.com/jjh-python667/sys-compress-pack)** | 用 Python 标准库审计工作区、检索记录、压缩归档和回滚。 | — | 默认在独立目录中运行，支持先做只读检查。 |
| `2026-12-18`<br>→ `12-19` | **[AIStudyPlugins](https://github.com/jjh-python667/AIStudyPlugins)** | `v1.1.0` 将资料提取、制卡和错题管理接入 MCP。 | — | 并发测试中保留 24 条错题、25 张卡及原有复习进度。 |
| `2026-12-19` | **[ai-finals-workbench](https://github.com/jjh-python667/ai-finals-workbench)** | `v1.0.0` 在本机串联复习调度、限时模拟考和错题回顾。 | — | 用 Edge 验证五个视图、两种屏幕宽度和千条记录的搜索。 |
| `2026-12-19` | **[tg-comic-dl](https://github.com/jjh-python667/tg-comic-dl)** | `v1.0.0` 支持按限额下载，按封面浏览，并在浏览器里阅读漫画、小说或观看视频。 | — | 局域网只读。Windows 与 Ubuntu 均通过自动化检查。 |

---

## 工程原则与技术栈 · Engineering Principles & Focus

- **先写核对口径，再写功能：** 区分状态机推进、回执来源与演示数据，不把模拟结果当实机验收。
- **边界透明与隐私脱敏：** 所有公开仓库均剥离真实密钥、生产数据库与个人配置，明确写清已知限制。
- **小步验证、自动化看门：** 优先为关键路径补齐单测、回归检查、构建门禁或定时站点巡检。

| 维度 | 内容 |
| :--- | :--- |
| **当前主力实践** | `Python` · `TypeScript / JavaScript` · `Tauri v2 / Rust (桌面与进程隔离原型)` · `React 19` · `Fastify / WebSocket` · `SQLite` · `FastAPI` · `Cloudflare Workers & D1` · `Three.js / WebGL` · `GSAP` · `GitHub Actions` |
| **下一阶段学习** | `C / C++` · `算法与数据结构` · `NumPy / 科学计算基础` · `Rust 系统并发与快照隔离深化` |

---

<div align="center">

欢迎在对应项目仓库的 **Issues** 中交流技术细节，或通过 [作品集 · 实习与合作入口](https://jjhbuilds.com/#about) 联系我。

*Questions, code feedback, and collaboration ideas are always welcome via repository Issues or [jjhbuilds.com/#about](https://jjhbuilds.com/#about).*

</div>
