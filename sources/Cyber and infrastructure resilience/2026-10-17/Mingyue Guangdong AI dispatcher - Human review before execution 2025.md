---
type: "source"
kind: "article"
title: "国内首个多智能体协作省级电网AI调度员上线"
author: ["温存","赵雯"]
issued: "2025-06-30"
publisher: "中国电力报 / 中国能源新闻网"
link: "https://www.cpnn.com.cn/news/hy/202506/t20250630_1812544.html"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mingyue AI dispatcher in Guangdong

**Provenance.** Complete original Chinese news article read. Translations below are this lane's. Footer prohibits unauthorized downloading/use: "未经授权，禁止下载使用。" No library full text reproduced.

**Who is behind it.** China Electricity News, published through China Energy Media Group's news site under National Energy Administration supervision. Sector reporting of operator claims, without independently presented control logs.

## Facts
- Mingyue was live in Guangdong's provincial dispatch hall: "正式上线" (paragraph 1: formally launched). As of 2025-06-30; original news account. ^f1
- It combines knowledge graphs, reinforcement learning and large-model fine-tuning (paragraph 2), but the execution gate is "经人工审核后执行调度操作及信息报送" (paragraph 4: dispatch operations and information reporting execute after human review). Same date; original account. ^f2
- Reported daily work includes preparing over 50 dispatch instructions: "拟写调度指令50余项" (paragraph 3). Same date; output workload, not proof of 50 autonomous physical actions. ^f3

## Views
- The report presents multi-agent coordination as increasing dispatchers' capacity and speeding emergencies; confidence and evaluation design are absent. Its claim of avoiding model hallucinations is promotional and unsupported by error data. ^v1

## Summary
Mingyue is described as an operational multi-agent system supporting command drafting, alarms, risk analysis and communications. The explicit human-review requirement is essential to interpreting its execution capability. Claimed faster emergency handling lacks a baseline sample and test protocol.

## Key numbers
- More than 50 instructions prepared daily (paragraph 3); not an actuator-action count.

## Methods and limits
No precise write interface, review granularity, override, numeric envelope or incident record. Automated assistance and reviewed execution are not ungated autonomous dispatch.
