<div align="center">

# 工匠 · jjh-python667

**人工智能专业大一学生 · 可审计 AI 工作流 · Rust 多环境隔离 · 三维交互 Web 作品集**

*First-year AI Undergraduate · Auditable AI Workflows · Systems Isolation · Interactive 3D Web*

[![3D Portfolio](https://img.shields.io/badge/3D_Portfolio-jjhbuilds.com-9A6B1F?style=flat-square)](https://jjhbuilds.com/)
[![GitHub Pages](https://img.shields.io/badge/Pages_Mirror-jjh--python667.github.io-2F4858?style=flat-square)](https://jjh-python667.github.io/)
[![429 Replay](https://img.shields.io/badge/429_Replay-Interactive_Demo-B45309?style=flat-square)](https://jjh-python667.github.io/jjh-builds-platform-public/?scenario=fallback&step=3)
[![Public Repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fjjh-python667&query=%24.public_repos&label=public%20repos&style=flat-square&color=374151)](https://github.com/jjh-python667?tab=repositories)
[![GitHub Stars](https://img.shields.io/github/stars/jjh-python667?style=flat-square&color=9A6B1F)](https://github.com/jjh-python667?tab=repositories)
[![GitHub Followers](https://img.shields.io/github/followers/jjh-python667?style=flat-square&color=2F4858)](https://github.com/jjh-python667?tab=followers)

[三维典藏书作品集](https://jjhbuilds.com/) · [Pages 镜像](https://jjh-python667.github.io/) · [JJH Builds 案例与算例](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [429 换路回放](https://jjh-python667.github.io/jjh-builds-platform-public/?scenario=fallback&step=3) · [隔离架构沙盘](https://jjh-python667.github.io/projects/isolation-architecture.html) · [平台结构树](https://jjh-python667.github.io/projects/platform-tree.html) · [项目网络](https://jjh-python667.github.io/projects/network.html)

</div>

---

## 关于我 · About Me

我是人工智能专业的大一学生，专注于**可追踪、可复核的 AI 工作流与系统原型**。目前投入最多的是 **JJH Builds 本地 AI 工作平台**、**12-Crate Rust 多环境隔离与 VM 快照原型**，以及首页采用 Three.js 手工三维纸雕典藏书的个人作品集。我习惯先理清状态机、隔离边界和核对口径，再借助 AI 编程助手完成实现、本地测试与迭代；公开仓库里的内容均经过脱敏，并尽量附带可复现的测试或合成回放。

I am a first-year undergraduate majoring in AI, building **auditable AI workflows**, **process/VM isolation prototypes**, and **interactive web products**. My current work centers on **JJH Builds** (a local AI control plane linked end-to-end by a single `trace_id`), a **12-crate Rust multi-environment isolation prototype**, live **Cloudflare Workers + D1** web apps, and a **Three.js 3D interactive archive book portfolio**. Next, I plan to deepen my foundations in **C / C++**, **algorithms**, and **NumPy**.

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

## 精选作品 · Featured Works

### 一、旗舰平台与系统原型 · Flagship & Systems

| 项目 | 核心方向与已验证能力 | 入口 |
| :--- | :--- | :--- |
| **[JJH Builds 平台](https://github.com/jjh-python667/jjh-builds-platform-public)**<br>`Python · TypeScript · SQLite` | 本地 AI 工作平台与控制面脱敏公开版：单 `trace_id` 闭环、独立审批与检查点续跑、六因子路由评分与 429 冷却恢复窗口、官方用量回执、7D→10D 动态雷达与构建指纹；附 6 个可独立打包模块与 4 种合成工作回放。 | [公开源码](https://github.com/jjh-python667/jjh-builds-platform-public) · [429 回放](https://jjh-python667.github.io/jjh-builds-platform-public/?scenario=fallback&step=3) · [案例与 5 算例](https://jjh-python667.github.io/projects/jjh-builds-platform.html) · [独立短示例](https://github.com/jjh-python667/platform-module-examples) |
| **[JJH Browser & 隔离执行流水线](https://jjh-python667.github.io/projects/isolation-architecture.html)**<br>`Rust · Win32 · VM · SQLite` | 12-Crate Rust 多环境隔离原型：基于 Win32 JobObject、独占 Profile 锁与 AES-GCM 凭证保护构建 L1 进程沙箱，叠加 L2 虚拟机快照边界与 L3 单舱熔断调度状态机；公开脱敏架构专题与交互沙盘。 | [架构专题与沙盘](https://jjh-python667.github.io/projects/isolation-architecture.html) |
| **[三维典藏书作品集](https://github.com/jjh-python667/jjh-python667.github.io)**<br>`Three.js · WebGL · GSAP · Node.js` | 桌面端五章实时三维纸雕古籍开场（金丝步步锦、429 穿窗微缩展厅、三层隔离拉签、手账抽卡、宝塔日晷）、动态光绸背景与多档 GPU 自适应帧率；移动端与减少动态自动零 WebGL 回退；含 7 项自动化 QA 门禁与每日巡检。 | [主站体验](https://jjhbuilds.com/) · [Pages 镜像](https://jjh-python667.github.io/) · [源码](https://github.com/jjh-python667/jjh-python667.github.io) |

### 二、线上边缘产品 · Live Edge Products

| 项目 | 核心方向与已验证能力 | 入口 |
| :--- | :--- | :--- |
| **[全球羊毛情报中心 · Deal Hunter](https://github.com/jjh-python667/dealhunter)**<br>`TypeScript · Cloudflare Workers · D1 · RSS` | 边缘公开优惠门户（门户首页、AI/云频道、完整看板、快照缓存与可选 GitHub 登录同步）；原文未写明的条件一律标「待核实」不补造，通过 **143 项本地测试** 与 **33 项浏览器验收**。 | [线上门户](https://dealhunter.gongjiangcai.workers.dev/) · [源码](https://github.com/jjh-python667/dealhunter) · [介绍](https://jjh-python667.github.io/projects/dealhunter.html) |
| **[资讯台 · Newsdesk](https://github.com/jjh-python667/newsdesk)**<br>`JavaScript · Cloudflare Workers · D1 · Access` | 个人 RSS 聚合与阅读台，25 源定时采集与健康诊断，Cloudflare Access RS256 鉴权保护，独立于 Deal Hunter；新版前端完成 **24 项本地模拟接口回归**。 | [源码](https://github.com/jjh-python667/newsdesk) · [介绍](https://jjh-python667.github.io/projects/newsdesk.html) |

### 三、本地 AI Agent 工具 · Local Agents

| 项目 | 核心方向与已验证能力 | 入口 |
| :--- | :--- | :--- |
| **[案头 · ANTOU Office Agent `v3.2`](https://github.com/jjh-python667/antou-office-agent)**<br>`Python · SQLite · openpyxl · python-docx` | 仅监听 `127.0.0.1` 的本地办公 Agent：7 家模型预设、流式输出、保守上下文预算、任务取消与本机会话历史，使用 `Decimal` 汇总金额并校验生成 Excel / Word；**47 项本地测试通过**。 | [源码](https://github.com/jjh-python667/antou-office-agent) · [介绍](https://jjh-python667.github.io/projects/antou-office-agent.html) |
| **[学习搭子 · Personal Learning Agent `v0.4.0`](https://github.com/jjh-python667/personal-learning-agent)**<br>`Python · FastAPI · SQLite · QQ Bot` | 上传 PDF / DOCX / TXT / MD 按「讲解 → 出题 → 答题 → 续学」分块精学，支持管理员网页邀请与多用户隔离及可选官方 QQ 机器人；**51 项本地测试通过**。 | [源码](https://github.com/jjh-python667/personal-learning-agent) · [介绍](https://jjh-python667.github.io/projects/personal-learning-agent.html) · [免登录示例](https://jjh-python667.github.io/agent.html) |

<details>
<summary><strong>展开查看全部配套示例、入门练习与技术笔记（其余 5 个公开仓库）</strong></summary>

| 仓库 | 类型 | 说明 | 链接 |
| :--- | :--- | :--- | :--- |
| **[platform-module-examples](https://github.com/jjh-python667/platform-module-examples)** | 独立示例 | JJH Builds 7D→10D 动态能力雷达（Node.js 22.18+，6 项测试）与后端源码构建指纹（Python 3.11+，3 项测试）中文短示例。 | [源码](https://github.com/jjh-python667/platform-module-examples) |
| **[star-wars-mini](https://github.com/jjh-python667/star-wars-mini)** | 入门练习 | Python / Pygame 纵向射击练习，补齐暂停、窗口失焦保护与原子最高分保存，**30 项回归测试**通过。 | [源码](https://github.com/jjh-python667/star-wars-mini) · [介绍](https://jjh-python667.github.io/projects/star-wars-mini.html) |
| **[grokbot-workflow-notes](https://github.com/jjh-python667/grokbot-workflow-notes)** | 概念笔记 | 连续对话、异步任务、定时例程与多角色协作边界笔记，不含产品源码与密钥。 | [源码](https://github.com/jjh-python667/grokbot-workflow-notes) · [介绍](https://jjh-python667.github.io/projects/grokbot-workflow-notes.html) |
| **[yujiang-deepseek](https://github.com/jjh-python667/yujiang-deepseek)** | 部署记录 | 「大肥鱼 · 雨酱」本机 DeepSeek 接入记录，公开 2 项独立可测 MIT 集成组件（OneBot 账号校验、B 站只读收件箱）。 | [源码](https://github.com/jjh-python667/yujiang-deepseek) · [介绍](https://jjh-python667.github.io/projects/yujiang-deepseek.html) |
| **[python-learning](https://github.com/jjh-python667/python-learning)** | 早期笔记 | 大一 Python 入门起点仓库（当前仅收录 `hello.py`，未写代码不标已完成）。 | [源码](https://github.com/jjh-python667/python-learning) |

</details>

---

## 工程原则与技术栈 · Engineering Principles & Focus

- **先写核对口径，再写功能：** 区分状态机推进、回执来源与演示数据，不把模拟结果当实机验收。
- **边界透明与隐私脱敏：** 所有公开仓库均剥离真实密钥、生产数据库与个人配置，明确写清已知限制。
- **小步验证、自动化看门：** 优先为关键路径补齐单测、回归检查、构建门禁或定时站点巡检。

| 维度 | 内容 |
| :--- | :--- |
| **当前主力实践** | `Python` · `TypeScript / JavaScript` · `Rust (进程/沙箱原型)` · `SQLite` · `FastAPI` · `Cloudflare Workers & D1` · `Three.js / WebGL` · `GSAP` · `GitHub Actions` |
| **下一阶段学习** | `C / C++` · `算法与数据结构` · `NumPy / 科学计算基础` · `Rust 系统并发与快照隔离深化` |

---

## 近期交付记录 · Recent Highlights

| 日期 | 里程碑 |
| :--- | :--- |
| **2026-12-07** | 深度优化三维典藏书首屏加载与翻页帧率稳定性（HTTP/2 静态加速、异步着色器预热、双峰阴影着色器精简、非首章机关按需构建）。 |
| **2026-12-06** | 三维典藏书 5 章机关全部成型（手账抽卡、宝塔日晷、429 穿窗光隧）并补齐命令板同源检索与 7 项自动化 QA 门禁。 |
| **2026-12-05** | 公开 [JJH Browser（Rust）与三层隔离执行流水线](https://jjh-python667.github.io/projects/isolation-architecture.html) 脱敏架构专题与交互沙盘。 |
| **2026-12-01** | 发布 [JJH Builds](https://github.com/jjh-python667/jjh-builds-platform-public) 4 种合成工作回放、主题化中文原理/架构文档、5 个算法算例及 [独立模块示例](https://github.com/jjh-python667/platform-module-examples)。 |
| **2026-11-15** | Deal Hunter 门户与可选 GitHub 登录同步上线；学习搭子 `v0.4.0` 与案头 `v3.2` 完成本地回归测试。 |

---

<div align="center">

欢迎在对应项目仓库的 **Issues** 中交流技术细节，或通过 [作品集 · 实习与合作入口](https://jjhbuilds.com/#about) 联系我。

*Questions, code feedback, and collaboration ideas are always welcome via repository Issues or [jjhbuilds.com/#about](https://jjhbuilds.com/#about).*

</div>
