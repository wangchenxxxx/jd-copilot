# JD Copilot
> 把一份岗位 JD，变成可验收的能力清单 + 差距报告 · 当前进度 W1

## 为什么做这个
找工作时要读几十份 JD，每份都写"参与 RAG 开发、搭建评测"，
但没人告诉你"到底要做到什么程度算会"。
本项目把模糊 JD 解析成可验收的能力项，并对照个人现状给出差距报告。
→ 对应阿里 JD 第 1 条：需求理解与归因。

## 能做什么（规划中，逐周上线）
- [ ] 输入 JD 原文 → 输出结构化能力清单
- [ ] 带出处的问答："这份 JD 要求的评测具体指什么？"
- [ ] 对照个人技能 → 生成差距报告与学习优先级

## 快速开始（W1 环境已可运行）
```bash
git clone https://github.com/wangchenxxxx/jd-copilot.git
cd ai_learning
uv sync
uv run python -c "import requests; print(requests.__version__)"   # 输出 2.34.2
uv run python -m src.api.main   # 服务预计 W4 可用
```
依赖锁定：pyproject.toml / uv.lock / requirements.txt（由 uv export 导出）

## W1 已完成
- Git：init → 三棵树（工作区/暂存区/提交）→ 一次 reset 回滚演练 → push 到远端
- 环境：uv 0.11.29 + Python 3.12.13；requests 2.34.2；uv.lock 锁定精确版本
- 依赖隔离：项目 A 装 2.34.2 / 项目 B 装 2.28.0，同库两版本互不干扰
- HTTP：curl 打出 200 与 404，能按 2xx / 4xx / 5xx 归类责任方
- Linux 排错：200 行模拟日志，grep / tail / ps -W / 管道统计；tail -f 双终端追踪
- 文档：EXPERIMENTS.md（对照实验表）、notes/week-01.md（目标 / 卡点 / 下周计划）

## 技术架构
JD 原文 → 清洗 → 向量化检索 → LLM 解析 → 差距报告（骨架，架构图待补）

### 关键取舍
待补（W15 展开：为什么选 RAG 不选微调等）

### 未完成
功能代码尚未实现；当前交付的是环境、实验记录与目标锁定。

## 评测结果
| 版本 | recall@5 | 答对率 | 单次成本 | 记录 |
|---|---|---|---|---|
| v0.1 | — | — | — | 待测（W8 起填） |

## 实验与博客
- [实验记录 EXPERIMENTS.md](EXPERIMENTS.md)：虚拟环境隔离、HTTP 状态码两组对照
- [学习日志 week-01.md](notes/week-01.md)：W1 目标、卡点、下周计划
- 博客：blog/w01-why-git-first.md、blog/w01-venv-isolation.md（待写）

## 路线图
- [x] W1 环境与目标锁定（Git / uv / curl / Linux 排错 / 依赖隔离）
- [ ] W2–3 数据清洗 + 需求定义
- [ ] W4–5 FastAPI + LLM 调用
- [ ] W6–10 RAG + 评测
- [ ] W11–16 Agent + 上线 + 作品集

## 能力映射（飞书五条职责 · 近期靶子）
| JD 要求 | 对应模块 | 状态 |
|---|---|---|
| 检索、召回、重排 | src/rag/ | 待做（W6–8） |
| 搭建简易评测集 | eval/ | 待做（W8–10） |
| 任务规划、工具调用 | src/agent/ | 待做（W11–12） |
| Prompt 设计调优 | src/llm/ | 待做（W4–5） |
| 接口设计与监控链路 | src/api/ | 待做（W4–5、W13–14） |

终点标尺：阿里集团校招 AI 应用研发工程师六条职责
（需求归因 / 架构设计 / 知识环境 / 核心能力 / 系统迭代 / 性能优化）——W16 逐条验收。
