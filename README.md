# Hi, I'm Caspian 👋

**Java · AI Platforms · AI Agents · Enterprise Systems**<br>
I build AI platforms and agent systems that are runnable, testable, and explainable.

把复杂系统做成可运行、可测试、可解释的项目；关注能力治理、可靠执行和可验证的工程证据。

🧱 **Latest: [AI Capability Platform](https://github.com/HH112-ux/AI-Capability-Platform)** — an AI capability middle platform for multi-product delivery. The `v0.2` release candidate is merged to `main`; production hardening and release evidence are still in progress.<br>
🚀 **[打开 AgentHub 产品介绍页](https://hh112-ux.github.io/AgentHub/)** — 产品概览、运行流程与架构演示，纯静态托管在 GitHub Pages。

---

## 🚀 Featured Projects

| Project | What it does | Stack |
| --- | --- | --- |
| **[AI-Capability-Platform](https://github.com/HH112-ux/AI-Capability-Platform)** | **AI capability middle platform** for multi-product delivery: versioned capabilities and bindings, durable runs, budget ledger, lease-based workers, hybrid retrieval with citations, tool approvals, and evaluation gates.<br>面向多产品的 AI 能力中台：能力版本与应用绑定、持久化 Run、预算账本、租约 Worker、带引用的混合检索、工具审批与评测门禁 | Java 21 · Spring Boot · PostgreSQL · Spring AI |
| **[AgentHub](https://github.com/HH112-ux/AgentHub)** | **Enterprise multi-agent platform** with Hub-and-Spoke routing, RAG, MCP, human approvals, and end-to-end audit trails.<br>企业级多智能体业务平台：意图路由、RAG、MCP、人工审批与全链路审计 | Java 21 · Spring Boot · AgentScope · Vue 3 |
| **[little-agent](https://github.com/HH112-ux/little-agent)** | **Minimal Java agent** for tool calling, conversation memory, and reproducible tests.<br>最小可用 Java Agent：工具调用、会话记忆与可复现测试 | Java 21 · Spring Boot · SQLite |
| **[Industrial-Application](https://github.com/HH112-ux/Industrial-Application)** | **Discrete-manufacturing MES** for MQTT telemetry, BOM readiness, work-order state machines, and QC put-away.<br>离散制造 MES：MQTT 接入、BOM 齐套、工单状态机与质检入库 | Spring Boot 3 · MyBatis-Plus · MySQL · Vue |
| **[lesson-platform](https://github.com/HH112-ux/lesson-platform)** | **Microservice course-commerce platform** with outbox-based reliable events and web/admin/mini-program clients.<br>微服务课程交易与学习平台：outbox 可靠事件与多端支持 | Spring Cloud · Redis · MinIO · Vue |
| **[campus-psychological-agent](https://github.com/HH112-ux/campus-psychological-agent)** | **Campus mental-health companion mini-program** with SSE, emotion-aware support, crisis escalation, and encrypted memory.<br>校园心理陪伴小程序：SSE、情绪识别、危机转介与加密记忆 | FastAPI · MongoDB · 智谱 GLM |

## 📚 Selected Engineering Notes

- [AI Capability Platform 发布就绪与 Go/No-Go](https://github.com/HH112-ux/AI-Capability-Platform/blob/main/docs/release-readiness.md) — 能力版本与绑定、租约 Worker、知识 ACL、解析隔离、备份恢复与生产发布阻断项
- [AgentHub 架构设计稿](https://github.com/HH112-ux/AgentHub/blob/main/docs/superpowers/specs/2026-11-20-agenthub-decomposition-design.md) — 多智能体分层架构、权限与审计边界、HITL 流程和契约冻结
- [lesson-platform 工程方案](https://github.com/HH112-ux/lesson-platform/blob/develop/docs/engineering-plan.md) — 微服务边界、事务 outbox、死信重放与故障演练设计
- [campus-psychological-agent 危机响应 SOP](https://github.com/HH112-ux/campus-psychological-agent/blob/main/docs/crisis-response-sop.md) — 确定性危机拦截、人工转介、响应 SLA 与隐私红线

## 🕒 Now

_Last updated: 2026-12-22_

- **AI-Capability-Platform** — `v0.2` 发布候选已合入 `main`；继续打磨生产准入：目标 IdP、容量与稳定性、生产监控接入、备份恢复和供应链证据
- **AgentHub / little-agent** — 打磨可靠 Agent 闭环：编排、MCP、评估可观测性与可复现测试
- **Engineering signal** — 可运行文档、明确发布边界、PR + CI 门禁、CodeQL 与依赖更新
- **Focus** — AI capability platforms · reliable agents · MCP · evaluation & observability · production-ready Java backends

## 🛠 How I Build

- **Runnable first** — quick starts, reproducible tests, and explicit limits
- **Bounded capabilities** — versioned contracts, least privilege, budgets, and clear failure modes
- **Evidence over claims** — test reports, backup/restore drills, fault injection, and honest release boundaries
- **Docs as part of the product** — architecture decisions and runbooks stay in the repo

---

## 📬 Open To

- AI platform / AI application / Java backend engineering roles
- 欢迎交流 AI 能力中台、Agent 系统、MCP 集成与可落地的后端架构
- Contact: [1986132486@qq.com](mailto:1986132486@qq.com)
