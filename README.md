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
