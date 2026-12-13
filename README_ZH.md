<div align="center">

# EvoHarness

**电商选品与竞品调研工作台，由可透视、可自进化的 Python Agent Runtime 驱动。**

[![在线演示](https://img.shields.io/badge/在线体验-EvoHarness_Studio-10b981?style=for-the-badge)](https://xqqqskye.github.io/AgentHarness/)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-38bdf8?style=for-the-badge)](https://www.python.org/)
[![双协议兼容](https://img.shields.io/badge/API-OpenAI_%2F_Anthropic-a78bfa?style=for-the-badge)](#快速启动)

[English](README.md) · [简体中文](README_ZH.md) · [在线交互 Demo（免 API Key）](https://xqqqskye.github.io/AgentHarness/)

</div>

---

## 电商选品演示

1. 点击 **家用咖啡机全链路选品**，比较入门、中端和高端 10 款样品，查看榜单、卖点矩阵、原文证据和待验证机会。
2. 点击 **差评反馈触发 Skill 自进化**，查看低星评论规则的版本差异与对话来源。再运行回放评测，对比原版和候选报告。
3. 点击 **基于 Memory 结论撰写 Listing**，从项目调研中提取痛点，生成标题和五点描述草稿。可将选品报告导出为 Markdown。

| 业务步骤 | EvoHarness 实现 |
| --- | --- |
| 查榜单、全网实时搜索、降噪差评避坑、保存报告 | `mcp_servers/ecommerce_mcp.py` 的六个 stdio MCP 工具（`bocha_search.py` / `marketplace_catalog.py` / `woo_catalog.py`） |
| 执行选品与文案工作流 | `.evo/skills/` 内的 `product-research` 和 `listing-writer` |
| 记住价格带和已完成调研 | 操作系统用户级偏好与 `.evo/research/` 项目报告 |
| 对比三档产品 | 子 Agent 根据提供的商品证据分块分析 |
| 持续改进选品方法 | 会话折叠、反馈溯源、Skill 版本和 Replay × Rules 评测 |

## 真实电商数据源与选品看板

从项目根目录运行 `python -m web_server`，打开 [本地工作台](http://127.0.0.1:8765/)。查询结果自动渲染为**品类 KPI 汇总条**（样本数、识别价格带、参考均价）+ **双列电商商品卡片**（价格档、自动提炼卖点标签、详细摘要），并支持一键 **「查差评避坑」「AI 深度拆解」「一键 AI 生成选品报告」**。

| 数据源 | 本地 `.env` 配置 | 能力说明 |
| --- | --- | --- |
| **[博查联网选品（推荐）](https://open.bochaai.com/)** | `EVO_BOCHA_API_KEY`（微信扫码领 1,000 次免费试用） | **覆盖任意中文品类**，实时检索热销榜单、参考价与卖点，并内置优惠券/比价广告降噪的**真实投诉与差评避坑检索**（`web_search` / `search_product_reviews`） |
| **[淘宝 / 天猫联盟](https://pub.alimama.com/)** | `EVO_TAOBAO_APP_KEY`、`EVO_TAOBAO_APP_SECRET`、`EVO_TAOBAO_ADZONE_ID` | 官方推广商品检索（CNY），返回近 30 天销量与预估到手价 |
| **[京东联盟](https://union.jd.com/openplatform)** | `EVO_JD_APP_KEY`、`EVO_JD_APP_SECRET` | 官方推广商品检索（CNY），返回近 30 天引单量与券后价 |
| **[拼多多多多进宝](https://jinbao.pinduoduo.com/)** | `EVO_PDD_CLIENT_ID`、`EVO_PDD_CLIENT_SECRET`、`EVO_PDD_PID` | 官方推广商品检索（CNY），按最低拼团价筛选，保留券面额与销量提示 |
| **WooCommerce / 本地目录** | `EVO_ECOMMERCE_WOO_URL` 或 `EVO_ECOMMERCE_CATALOG` | 支持公开 WooCommerce 店铺 Store API 或本地导入的商品 JSON 目录 |

线上静态 Demo 使用合成数据，无需 API Key 即可完整体验全部流程；Live 模式自动接入电商 MCP，计划模式禁止写入报告，项目选品报告支持跨品类、跨会话自动召回。

---

## 为什么做 EvoHarness？

市面上的 Agent 项目大多走向两个极端：要么是黑盒聊天套壳，要么是几十万行、难以阅读改造的重型框架。

EvoHarness 的定位是一个**精简、透明、可审计的通用 Agentic Harness**，重点解决 Agent 工程化落地中最核心的两个真问题：
1. **长程任务失忆与错误累积** → 通过**三层结构化自主会话记忆折叠**（`episode_memory` / `working_memory` / `tool_memory`）实现状态重组。
2. **经验不可复用、改 Prompt 怕改坏** → 通过**证据驱动的 Skills 自进化 + 在线 Replay & LLM Judge 评测闭环**，让规则沉淀可溯源、可回放、可对比、可回滚。

---

## 核心亮点

- **零重框架依赖的 Agentic Harness**：纯 Python 统一编排模型推理、工具分发、权限检查、上下文压缩与会话持久化，同时兼容 OpenAI-compatible 与 Anthropic-compatible 双协议。
- **严格的 Runtime 权限边界**：模型只提出动作意图，Runtime 负责执行控制，支持 `Plan Mode` 只读规划、危险 Shell 检查、编辑前先读与文件 `mtime` 冲突保护。
- **三层结构化自主记忆折叠**：支持模型主动调用 `compact_context` 或上下文阈值兜底，将长对话折叠为 `episode_memory`（进展与关键事件）、`working_memory`（当前目标、阻塞与下一步）和 `tool_memory`（工具经验与避坑规则）。
- **可审计的 Skills 自进化闭环**：用 **Pending Window** 捕捉下一轮真实用户反馈作为证据，拆分为 **Extractor（仅抽取）** 与 **Maintainer（相似度检索 + `add / merge / discard` 规则兜底）**，写入 `SKILL.md` 时同步记录版本快照（`history/`）、来源溯源（`provenance`）和使用漏斗（`retrieved / relevant / used`）。
- **在线评测与 Champion 晋升台（`/skill-eval`）**：基于历史真实 Provenance 构造 Replay 样本池，从 `SKILL.md` 编译程序化规则与 `llm_binary` 语义规则，对失败规则生成 **Candidate 候选变体**重跑对比，通过门控后记录 Champion 产物（保守模式不自动覆写线上文件）。
- **EvoHarness Studio 玻璃盒工作台**：零前端框架依赖，支持本地 **Live Runtime 模式** 与免 API Key 的 **Interactive Demo 模式**（支持直接部署到 GitHub Pages）。

---

## 总体架构

```text
用户输入
  -> Prompt 构建 / BM25-lite 检索 Skills / 预取 Memory / 初始化 MCP
  -> 调用 OpenAI-compatible 或 Anthropic-compatible 模型
  -> Runtime 权限检查（Plan Mode / 危险命令拦截 / mtime 校验）
  -> 执行内置工具 / Skill (inline|fork) / MCP / 子 Agent
  -> 自主三层会话记忆折叠（episode / working / tool_memory）
  -> Pending Window 等待下一轮用户反馈
  -> Extractor 抽取候选 -> Maintainer 决策 (add / merge / discard)
  -> 落盘 SKILL.md + 版本快照 + Provenance + Usage Stats
  -> /skill-eval（Replay 样本池 + 规则编译 + LLM Judge + Candidate 试跑 + Champion 门控）
```

---

## 长程任务评测与消融实验（665 题）

在 **GAIA（165 题）** 与 **HLE（500 题）** 上以单条轨迹 `Pass@1` 为唯一主指标评测，并对比关闭自主会话记忆折叠的消融结果：

| 评测集 / 配置 | 通过题数 / 总题数 | Pass@1 | 对比变化 |
| :--- | :---: | :---: | :---: |
| **GAIA（全部 · 开启记忆折叠）** | **88 / 165** | **53.3%** | **较 HiRA 基线 +11.2%** |
| GAIA（消融 · 关闭记忆折叠） | — | 44.7% | **下降 8.6 个百分点** |
| GAIA（HiRA 基线） | — | 42.1% | 基线 |
| **HLE（全部 · 500 题）** | **101 / 500** | **20.2%** | **较 HiRA 基线 +6.6%** |
| HLE（HiRA 基线） | — | 13.6% | 基线 |

---

## 快速启动

### 1. 免配置在线体验
直接打开 **[EvoHarness Studio 在线演示](https://xqqqskye.github.io/AgentHarness/)**，无需 API Key 即可体验：
- **选品执行透视**：咖啡机调研、低星差评反馈、记忆驱动的 Listing 三个合成回放剧本；
- **Skill Evolution & Eval Lab**：查看 `SKILL.md`、版本红绿 Diff、对话 Provenance 溯源、Replay × Rules 矩阵与 Champion 对比；
- **Benchmarks**：GAIA / HLE 665 题成绩与消融柱状图。

### 2. 本地运行

```bash
git clone https://github.com/Xqqqskye/AgentHarness.git
cd AgentHarness
python3 -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

在项目根目录创建 `.env`：

```env
# Anthropic-compatible 示例
APIKEY=sk-your-api-key
API=https://your-host/anthropic
MODEL=claude-sonnet-4-6

# 或 OpenAI-compatible 示例
# OPENAI_API_KEY=sk-your-api-key
# OPENAI_BASE_URL=https://your-host/v1
# MODEL=gpt-4o
```

启动 **EvoHarness Studio（Web 玻璃盒工作台）**：

```bash
python -m web_server --port 8765 --no-browser
# 打开 http://127.0.0.1:8765（未配置 API Key 时自动进入 Demo 模式）
```

或启动 **命令行 REPL**：

```bash
python -m agents.main --accept-edits
# 常用命令：/plan、/compact、/skills、/skill-stats、/skill-eval
```
