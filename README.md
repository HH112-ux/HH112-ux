# Hi, I'm Caspian 👋

**Java · AI Platforms · AI Agents · Enterprise Systems**<br>
I build AI platforms and agent systems that are runnable, testable, and explainable.

把复杂系统做成可运行、可测试、可解释的项目；关注能力治理、可靠执行和可验证的工程证据。

🧱 **Latest: [AI Capability Platform v0.3.0](https://github.com/HH112-ux/AI-Capability-Platform/releases/tag/v0.3.0)** — released 2026-12-22 as an open-source AI capability platform: versioned capabilities, durable runs, hybrid RAG with citations, signed IdP revocation sync, and release engineering evidence. 152 Maven tests and 81 contract tests passed; target-environment checks remain with adopters.<br>
🚀 **[打开 AgentHub 产品介绍页](https://hh112-ux.github.io/AgentHub/)** — 产品概览、运行流程与架构演示，纯静态托管在 GitHub Pages。

---

## 🚀 Featured Projects

| Project | What it does | Stack |
| --- | --- | --- |
| **[AI-Capability-Platform](https://github.com/HH112-ux/AI-Capability-Platform)**<br>`v0.3.0` · Open source | **Open-source AI capability platform** for multi-product delivery: versioned capabilities and app bindings, durable runs, budgets, lease-based workers, hybrid retrieval with citations, IdP revocation sync, tool approvals, and evaluation gates.<br>开源通用 AI 能力平台（AI 中台）：能力版本与应用绑定、持久化 Run、预算账本、租约 Worker、带引用的混合检索、IdP 撤权同步、工具审批与评测门禁 | Java 21 · Spring Boot 4.2 · PostgreSQL · Spring AI |
| **[AgentHub](https://github.com/HH112-ux/AgentHub)**<br>`v0.1.0` · Open source | **Enterprise multi-agent platform** with Hub-and-Spoke routing, RAG, MCP, human approvals, and end-to-end audit trails.<br>企业级多智能体业务平台：意图路由、RAG、MCP、人工审批与全链路审计 | Java 21 · Spring Boot · AgentScope · Vue 3 |
| **[little-agent](https://github.com/HH112-ux/little-agent)**<br>`v0.1.0` · Open source | **Minimal Java 21 agent** with a bounded tool loop, SQLite memory, restart reuse, and traceable runs.<br>最小可用 Java Agent：有界工具循环、SQLite 记忆、重启复用与可追踪执行轨迹 | Java 21 · Spring Boot 3.5 · SQLite · Ollama |
| **[Industrial-Application](https://github.com/HH112-ux/Industrial-Application)**<br>`v1.0.0` · Open source | **Discrete-manufacturing MES** for MQTT telemetry, BOM readiness, versioned processes, work-order state machines, and QC put-away.<br>离散制造 MES：MQTT 接入、BOM 齐套、工艺版本化、工单状态机与质检入库 | Java 17 · Spring Boot 3.3 · MyBatis-Plus · MySQL · Vue |
| **[lesson-platform](https://github.com/HH112-ux/lesson-platform)**<br>`v0.1.0` · Local demo | **Microservice course-commerce demo** with outbox delivery, retry/dead-letter fault drills, refunds, and web/admin/mini-program clients.<br>微服务课程交易与学习平台：outbox 可靠事件、重试与死信演练、退款闭环及多端；当前使用本地模拟支付 | Java 17 · Spring Cloud · Redis · MinIO · Vue |
| **[campus-psychological-agent](https://github.com/HH112-ux/campus-psychological-agent)**<br>`v0.1.0` · Source-visible · Pre-launch | **Campus mental-health companion mini-program** with SSE, emotion-aware support, deterministic crisis escalation, and encrypted memory.<br>校园心理陪伴小程序：SSE、情绪识别、确定性危机转介与加密记忆；源码可见、尚未提审上线 | FastAPI · MongoDB · 智谱 GLM |

## 📚 Selected Engineering Notes

- [AI Capability Platform v0.3.0 Release Notes](https://github.com/HH112-ux/AI-Capability-Platform/releases/tag/v0.3.0) — 152 Maven + 81 契约测试、IdP 撤权同步、WAL/PITR、SBOM 与漏洞门禁，以及部署方自验边界
- [AgentHub 架构设计稿](https://github.com/HH112-ux/AgentHub/blob/main/docs/superpowers/specs/2026-11-20-agenthub-decomposition-design.md) — 多智能体分层架构、权限与审计边界、HITL 流程和契约冻结
- [lesson-platform 工程方案](https://github.com/HH112-ux/lesson-platform/blob/develop/docs/engineering-plan.md) — 微服务边界、事务 outbox、死信重放与故障演练设计
- [campus-psychological-agent 危机响应 SOP](https://github.com/HH112-ux/campus-psychological-agent/blob/main/docs/crisis-response-sop.md) — 确定性危机拦截、人工转介、响应 SLA 与隐私红线

## 🕒 Now

_Last updated: 2026-12-22_

- **AI-Capability-Platform `v0.3.0`** — 正式开源发布：152 项 Maven 测试、81 项契约测试、签名 IdP 撤权同步、备份/PITR 演练、SBOM 与漏洞门禁；目标环境项由部署方自验
- **AgentHub / little-agent `v0.1.0`** — 已发布初版：前者聚焦受治理的多智能体协作，后者聚焦小而有界、可复现的 Agent 循环
- **Release hygiene** — 对齐默认分支、Release 与文档口径，并显式保留已知边界：模拟支付、源码可见未上线、部署方自验
- **Focus** — open-source AI capability platforms · reliable agents · evaluation & observability · production-minded Java backends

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
