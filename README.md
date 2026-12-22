# Hi, I'm Caspian 👋

**Java · AI Platforms · AI Agents · Enterprise Systems**<br>
I build AI platforms and agent systems that are runnable, testable, and explainable.

把复杂系统做成可运行、可测试、可解释的项目；关注能力治理、可靠执行和可验证的工程证据。

🧱 **Flagship: [AI Capability Platform v0.3.0](https://github.com/HH112-ux/AI-Capability-Platform/releases/tag/v0.3.0)** — open-source AI capability platform, released 2026-12-22.<br>
🎓 **Flagship: [lesson-platform v0.1.0](https://github.com/HH112-ux/lesson-platform)** — local-runnable course-commerce microservices backend.

---

## 🧱 Core Systems

### [AI-Capability-Platform](https://github.com/HH112-ux/AI-Capability-Platform) · `v0.3.0` · Open source

**Open-source AI capability platform（AI 能力中台）for multi-product delivery.**

- **核心能力**：能力版本与应用绑定、持久化 Run、预算账本、租约 Worker、带引用的混合检索、签名 IdP 撤权同步、工具提案审批与评测门禁。
- **工程证据**：`v0.3.0` 于 2026-12-22 正式开源发布；152 项 Maven 测试、81 项契约测试、WAL/PITR 恢复演练、SBOM 与漏洞门禁。
- **真实边界**：交付通用代码、本地隔离证据与部署模板；目标 IdP、授权语料、容量、监控和正式签名由部署方在自身环境验收。
- **Stack & links**：Java 21 · Spring Boot 4.2 · PostgreSQL · Spring AI · [Release notes](https://github.com/HH112-ux/AI-Capability-Platform/releases/tag/v0.3.0) · [Repository](https://github.com/HH112-ux/AI-Capability-Platform)

### [lesson-platform](https://github.com/HH112-ux/lesson-platform) · `v0.1.0` · Local demo

**课程交易与学习微服务后端：用 outbox 解耦交易和权益。**

- **核心链路**：教师建课与审核、下单、模拟支付、权益发放、播放鉴权、退款回收，以及 Web、运营后台和小程序三端。
- **工程证据**：`entitlement_outbox` 同事务写入、定时中继、指数退避、死信与运营重放；配合故障演练和 pending/failed 指标。
- **真实边界**：`v0.1.0` 是本地可运行初版；当前使用模拟支付，真实支付宝未完成沙箱验证，`lp-ai-service` 与 UGC 仅为模块骨架。
- **Stack & links**：Java 17 · Spring Cloud · Redis · MinIO · Vue · [Engineering plan](https://github.com/HH112-ux/lesson-platform/blob/develop/docs/engineering-plan.md) · [Repository](https://github.com/HH112-ux/lesson-platform)

## 🧩 More Projects

| Project | What it adds | Stack |
| --- | --- | --- |
| **[AgentHub](https://github.com/HH112-ux/AgentHub)**<br>`v0.1.0` · Open source | 企业多智能体治理：Hub-and-Spoke 路由、RAG、MCP、人工审批与六类审计。[产品介绍页](https://hh112-ux.github.io/AgentHub/) | Java 21 · Spring Boot · AgentScope · Vue 3 |
| **[Industrial-Application](https://github.com/HH112-ux/Industrial-Application)**<br>`v1.0.0` · Open source | 离散制造 MES：MQTT 遥测、BOM 齐套、工艺版本化、工单状态机、质检入库与并发控制 | Java 17 · Spring Boot 3.3 · MySQL · Vue |
| **[little-agent](https://github.com/HH112-ux/little-agent)**<br>`v0.1.0` · Open source | 小而有界的 Agent 循环：工具调用上限、SQLite 记忆、重启复用与可追踪轨迹 | Java 21 · Spring Boot 3.5 · SQLite |
| **[campus-psychological-agent](https://github.com/HH112-ux/campus-psychological-agent)**<br>`v0.1.0` · Source-visible · Pre-launch | 校园心理陪伴小程序：SSE、情绪识别、确定性危机转介与加密记忆；尚未提审上线 | FastAPI · MongoDB · 智谱 GLM |

## 🕒 Now

_Last updated: 2026-12-22_

- **AI-Capability-Platform `v0.3.0`** — 稳定开源发布口径，补齐部署示例与可复现演示，持续收集真实使用反馈
- **lesson-platform `v0.1.0`** — 打磨端到端验收与可复现演示；下一阶段优先接入真实 AI 能力，而不是继续堆模块
- **Supporting work** — AgentHub、Industrial MES、little-agent 与心屿作为技术广度补充，保持诚实版本边界
- **Focus** — AI capability platforms · reliable backend systems · evaluation & observability · release-grade evidence

## 🛠 How I Build

- **Runnable first** — quick starts, reproducible tests, and explicit limits
- **Bounded capabilities** — versioned contracts, least privilege, budgets, and clear failure modes
- **Evidence over claims** — test reports, backup/restore drills, fault injection, and honest release boundaries
- **Release with context** — semantic tags, changelogs, SBOMs, and known limitations ship together
- **Docs as part of the product** — architecture decisions and runbooks stay in the repo

---

## 📬 Open To

- AI platform / AI application / Java backend engineering roles
- 欢迎交流 AI 能力中台、Agent 系统、MCP 集成与可落地的后端架构
- Contact: [1986132486@qq.com](mailto:1986132486@qq.com)
