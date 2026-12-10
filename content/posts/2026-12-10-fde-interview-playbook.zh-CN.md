---
title: "FDE Interview Playbook：企业级 AI 工程面试学习路线"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "zh-CN"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-interview-playbook"
slug: "fde-interview-playbook-zh"
series: "fde-interview"
seriesOrder: 0
excerpt: "FDE Interview Playbook：企业级 AI 工程面试学习路线"
draft: false
---

从企业需求出发，逐层学习 AI 系统落地：需求、架构、检索、智能体、评估、生产工程、编码和客户沟通。本专题是原创练习课程，不是任何公司的官方面试题库。第一系列已完成六篇，其他章节是待撰写路线图。

## Series 01 · 企业级 AI 基础

### 1.1 FDE 职责与客户需求

- [1.1.1 FDE 是什么：从 Demo 到生产系统](/blog/fde-role-zh)
- [1.1.2 客户需求拆解：从模糊目标到验收指标](/blog/fde-discovery-zh)

### 1.2 企业级 AI 全局架构

- [1.2.1 企业级 AI 系统：从入口到模型与工具](/blog/fde-enterprise-architecture-zh)
- [1.2.2 Workflow 还是 Agent：控制流与信任边界](/blog/fde-workflow-boundaries-zh)

### 1.3 模型选型与技术决策

- [1.3.1 模型选型：质量、成本和延迟的三角关系](/blog/fde-model-selection-zh)
- [1.3.2 Prompt、RAG、Fine-tuning：到底该选哪个？](/blog/fde-rag-or-finetune-zh)


## Series 02 · 检索增强与企业搜索

### 2.1 数据接入与文档处理

- Parsing & chunking (计划)
- Index freshness & ACL (计划)

### 2.2 向量与混合检索

- Embedding & ANN (计划)
- Hybrid retrieval & reranking (计划)

### 2.3 高级 RAG

- Query rewriting & decomposition (计划)
- Retrieval and groundedness evaluation (计划)


## Series 03 · 智能体工程

### 3.1 工具调用

- Function schemas (计划)
- Tool errors & retries (计划)

### 3.2 规划与状态

- Planning loops (计划)
- Memory & durable state (计划)

### 3.3 多智能体与 MCP

- Orchestration patterns (计划)
- MCP boundaries (计划)

### 3.4 可靠性与安全

- Approval & idempotency (计划)
- Prompt injection & sandboxing (计划)


## Series 04 · 评估与优化

### 4.1 数据集与指标

- Golden sets & slices (计划)
- Offline vs online evaluation (计划)

### 4.2 智能体评估

- LLM judges (计划)
- Trajectory and outcome evals (计划)

### 4.3 优化

- Latency budgets (计划)
- Cost & routing (计划)


## Series 05 · 生产系统

### 5.1 API 与云

- API contracts (计划)
- Queues and deployment (计划)

### 5.2 可观测性

- Trace design (计划)
- Incident debugging (计划)

### 5.3 安全

- IAM & tenant isolation (计划)
- Privacy & data retention (计划)

### 5.4 交付

- CI/CD & eval gates (计划)
- Canary & rollback (计划)


## Series 06 · 代码与原型

### 6.1 Python 与算法

- Data structures (计划)
- Streaming & data processing (计划)

### 6.2 异步与集成

- Concurrency & backpressure (计划)
- API reliability (计划)

### 6.3 辅助编程

- Rapid prototyping (计划)
- Testing & code review (计划)


## Series 07 · 系统设计案例

### 7.1 客服 Agent

- Requirements & architecture (计划)
- Failure cases & launch (计划)

### 7.2 企业知识助手

- RAG architecture (计划)
- ACL & evaluation (计划)

### 7.3 数据 Agent

- Schema retrieval (计划)
- Read-only execution & evaluation (计划)

### 7.4 多模态文档

- Parsing and extraction (计划)
- Quality and review (计划)


## Series 08 · 客户工程与模拟面试

### 8.1 需求与 ROI

- Stakeholder discovery (计划)
- Pilot economics (计划)

### 8.2 技术领导力

- Trade-off narratives (计划)
- Conflict & ownership (计划)

### 8.3 模拟面试

- RRK technical mock (计划)
- Customer role-play & feedback (计划)

## 参考资料

- [Google Cloud RAG reference architectures](https://docs.cloud.google.com/architecture/rag-reference-architectures)
- [OpenAI practical guide to building AI agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)
- [Google Cloud generative AI security practices](https://docs.cloud.google.com/docs/security/genai-security-bps)

