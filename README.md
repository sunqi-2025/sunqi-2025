[English](#en) | [简体中文](#zh-cn)

<a id="en"></a>
### Hi, I'm Sun Qi

> **QA & AI Testing Engineer** · Building zero-dependency Agent Skills, precision testing CLIs, and security guardrails for software engineering workflows.

I have 4+ years of software testing and quality engineering experience in cybersecurity product lines, covering release acceptance, multi-database compatibility testing, high-concurrency load testing, API & code security review, and production error-log diagnostics. Recently, I have focused on testing and evaluating LLM and AI Agent applications, building practical Agent Skills and MCP tools for testing, operations, and security auditing.

---

### Open-Source Projects

| Repository | Positioning | Highlights |
| :--- | :--- | :--- |
| **[agent-skill-eval-kit](https://github.com/sunqi-2025/agent-skill-eval-kit)** | Agent Skill static security auditor & 5-gate evaluation rubric (`SKILL.md` Auditor & 5-Gate Rubric) | Zero-dependency Python CLI · Bilingual (EN/ZH) · P0/P1 security gates · CI-driven |
| **[git-diff-test-scope](https://github.com/sunqi-2025/git-diff-test-scope)** | Offline Git diff impact analyzer & `P0/P1/P2` regression scope planner | Spring / FastAPI / Flask / Express / NestJS routes & DB tables · Blind-spot reminders |
| **[har-to-jmx-lite](https://github.com/sunqi-2025/har-to-jmx-lite)** | Browser HAR capture to redacted API docs & JMeter 5.6 `.jmx` test plans | Auto noise filtering · Credential redaction & parameterization · 417 mitigation · XML/leak checks |

---

### Focus Areas

- **Release Acceptance & Change-Impact Review**: Checking affected APIs, database tables, and permission boundaries against code changes before release; verifying release packages, images, and schema migration scripts; running deployment smoke tests and multi-round regression in Kubernetes test environments.
- **Database Compatibility & Load Testing**: SQL compatibility checks, persistence verification, and JMeter stepped/soak load testing across DM8, OceanBase, GoldenDB, openGauss, PanWeiDB, MySQL, and PostgreSQL.
- **API Contract & Security Testing**: Automation and contract checks with Playwright, JMeter, Pytest, Postman, and HAR captures; combining Semgrep static scanning to investigate auth bypass, SQL injection, plaintext credentials, and weak configs, with manual false-positive verification before filing issues.
- **LLM & Agent Skill Evaluation**: Testing multi-turn tool calls (MCP) parameter passing, output accuracy, and edge/error branches, pairing deterministic scripts with an independent judge mechanism to control false positives.

### Tech Stack

`Python` · `Shell/Bash` · `TypeScript` · `Docker` · `Kubernetes` · `Linux` · `Playwright` · `JMeter` · `Pytest` · `Postman` · `Semgrep` · `MySQL` · `PostgreSQL` · `DM8` · `OceanBase` · `GoldenDB` · `openGauss` · `Agent Skill` · `MCP`

---

### 5 Things I Check When Evaluating Workflow Skills

1. **Clear trigger boundaries**: Positive requests match reliably without hijacking unrelated instructions.
2. **Deterministic steps in scripts**: Counting, scanning, contract assertions, and parsing run in code instead of relying on model guesses.
3. **Large logs saved to disk first**: Persist hundreds or thousands of lines of output to files and return summaries rather than blowing up the context window.
4. **Safety guardrails locked in code**: Enforce read-only rules, environment allowlists, write-protection checks, and credential redaction in code rather than prompts alone.
5. **Graceful handling of errors and dirty data**: Report 4xx/5xx errors, empty responses, or missing parameters honestly as blocked instead of fabricating a pass.

---

<a id="zh-cn"></a>

### 你好，我是 Sun Qi

> **QA & AI Testing Engineer** · Building zero-dependency Agent Skills, precision testing CLIs, and security guardrails for software engineering workflows.

在网络安全软件产线做了四年多测试与质量工程，日常主要负责安全运营类产品的发版验收、多数据库兼容测试、高并发性能压测、接口与代码安全排查，以及线上故障日志定位。近阶段重点负责大模型与智能体应用的测试和评测工作，持续沉淀面向测试、运维和安全审计的工程化 Agent Skill 与 MCP 工具。

---

### 公开项目 / Open-Source Projects

| 项目 / Repository | 定位 | 特点 |
| :--- | :--- | :--- |
| **[agent-skill-eval-kit](https://github.com/sunqi-2025/agent-skill-eval-kit)** | Agent Skill 静态安全自检与五项评测口径 (`SKILL.md` Auditor & 5-Gate Rubric) | 零依赖 Python CLI · 中英双语 · P0/P1 安全门禁 · CI 驱动 |
| **[har-to-jmx-lite](https://github.com/sunqi-2025/har-to-jmx-lite)** | 浏览器 HAR 抓包转脱敏接口文档与 JMeter 5.6 `.jmx` 测试计划 | 自动降噪 · 凭据脱敏与参数化 · 417 规避 · XML/防泄露校验 |
| **[git-diff-test-scope](https://github.com/sunqi-2025/git-diff-test-scope)** | 离线 Git Diff 精准影响面分析与 P0/P1/P2 回归范围规划器 | Spring / FastAPI / Flask / Express / NestJS 路由 & 库表提取 · 盲区提醒 |

---

### 主要关注方向

- **发布验收与变更影响核查**：提测前对照代码改动看波及的接口、物理表和权限边界，核对发版介质、镜像及库表变更脚本，在 Kubernetes 测试环境完成部署冒烟与多轮回归。
- **信创数据库适配与性能压测**：熟悉达梦 DM8、OceanBase、GoldenDB、openGauss、磐维、MySQL、PostgreSQL 等数据库的 SQL 兼容、数据落盘核对与 JMeter 阶梯/长稳压测排查。
- **接口契约与安全测试**：常用 Playwright、JMeter、Pytest、Postman、HAR 抓包做自动化与契约校验，结合 Semgrep 静态扫描排查越权、SQL 注入、明文凭据与弱配置，先人工去误报再提单。
- **大模型与 Agent Skill 评测**：重点测试多轮工具调用（MCP）参数透传、输出准确性与异常分支表现，用确定性脚本 + 独立裁判机制控制 AI 测试误报。

### 常用技术栈

`Python` · `Shell/Bash` · `TypeScript` · `Docker` · `Kubernetes` · `Linux` · `Playwright` · `JMeter` · `Pytest` · `Postman` · `Semgrep` · `MySQL` · `PostgreSQL` · `达梦 DM8` · `OceanBase` · `GoldenDB` · `openGauss` · `Agent Skill` · `MCP`

---

### 平时评测工作流 Skill 主要看 5 件事

1. **触发边界清不清楚**：正向需求能稳定命中，无关指令不会被乱抢。
2. **确定性步骤有没有写进脚本**：计数、扫描、契约断言和格式解析由代码跑准，不留给模型靠猜。
3. **长日志有没有先落盘**：几百上千行输出先写文件再返摘要，不把对话上下文撑爆。
4. **安全护栏有没有锁死在代码层**：只读约束、环境白名单、防误写拦截和凭据脱敏不单靠提示词嘱咐。
5. **异常和脏数据能不能兜住底**：遇到 4xx/5xx、空返回或参数缺失如实报阻塞，不顺着正常流程编造「已通过」。
