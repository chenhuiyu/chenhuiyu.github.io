---
title: "1.1.2 客户需求拆解：从模糊目标到验收指标"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "zh-CN"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-discovery"
slug: "fde-discovery-zh"
series: "fde-interview"
seriesOrder: 2
excerpt: "1.1.2 客户需求拆解：从模糊目标到验收指标"
draft: false
---

[返回专题目录](/blog/fde-interview-playbook-zh)

![业务目标 → 基线与分组 → 试点门槛 → 上线或停止](/blog/fde/fde-discovery-zh.svg)

图为概念性主流程，不代表特定厂商实现。 [下载可编辑 Excalidraw 源文件](/blog/fde/fde-discovery-zh.excalidraw)

## 客户说：我们需要一个 AI Agent
这不是可执行的需求。首先确认使用人、目前工作流、数据来源、权限边界、错误代价和交付时间。例如客服目标是减少人工处理时间，而非盲目提高机器人拦截率。

## 建立基线与验收协议
假设每月 100,000 个工单，人工平均处理 6 分钟，单小时成本 30 美元。若试点能可靠自动解决 30% 的工单，则理论毛节省为 100000 × 0.3 × 6 / 60 × 30 = 90,000 美元/月。还需扣除模型、基础设施、人工复核及维护成本；固定人力成本未必实际下降。

| 指标 | 示例验收线（需客户确认） |
| --- | --- |
| 合格任务正确解决率 | ≥ 85% |
| 严重越权操作 | 测试集 0 次；生产持续监控 |
| P95 延迟 | ≤ 4 秒（仅查询） |
| 转人工率 | 按问题类型与原基线比较 |

零次观测不是零风险。评估样本需覆盖异常订单、跨租户尝试、政策变更与接口故障；不同风险等级设置不同门槛。

## 面试中的回答结构
先问谁使用、目前成本与失败代价，再定义业务指标、约束和实验设计。试点使用固定样本集与基线对照；正式上线采用小比例灰度和可回滚方案。

**Q: What if the customer cannot define success?**

**A:** I would shadow the current workflow, quantify its baseline, and agree on a measurable pilot with a decision owner. I would propose quality, safety and cost guardrails rather than optimizing a single metric.

练习：设计一组指标，防止机器人通过拒答所有请求来获得虚假的低错误率。

## 延伸阅读

- [官方参考](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)

[下一篇: 1.2.1 企业级 AI 系统：从入口到模型与工具](/blog/fde-enterprise-architecture-zh)
