---
type: topic
title: "Military and police adaptation of open-weight models"
areas: ["AI infrastructure security","Robotics and autonomous weapons"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Military and police adaptation of open-weight models

**Scope.** Published military and police research, adaptation, procurement and deployment claims involving open-weight model families, together with suppliers' access policies. Keeps patents, prototypes, purchasing requirements and observed use distinct. Neighbours are [[Military AI decision support and human control]], [[Open-weight safeguards and misuse capability]] and [[International AI partnerships and model-access restrictions]].

## Overview

- **Supplier access.** Meta's November 2024 announcement opens Llama access to US defense and national-security agencies and supporting partners, naming hosted and self-managed deployments; its partner examples describe access and applications rather than independent evidence of operational effectiveness. [Clegg 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20-%20Llama%20for%20US%20national%20security%20November%202024.md).
- **Research prototype.** 何瑾月 and colleagues report a PLA-unit ChatGLM2-6B writing prototype using retrieval and prompting; its reported 65.3 score is reviewers' averaged writing-quality rating, with useful drafting assistance but imperfect semantic relevance. [何瑾月 2025 f1, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/PLA%20information-service%20writing%20prototype%20-%20ChatGLM2-6B%20RAG%202025.md).
- **Procurement award.** Shijiazhuang police's procurement award names a China Mobile branch and a batch including a DeepSeek cluster appliance; the award value covers hardware goods and does not measure model effectiveness or the standalone cost of weights. [石家庄市公共资源交易中心 2025 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/Shijiazhuang%20police%20-%20DeepSeek%20hardware%20award%202025.md).
- **Evidence limits.** Baptista and Potkin report tenders referencing DeepSeek and Qwen in military contexts, while cautioning that patents need not represent operational technology; reported developer and ministry nonresponses establish neither consent nor verified deployment. [Baptista 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Reuters%20-%20Chinese%20military%20DeepSeek%20and%20Qwen%20procurement%20review%202025.md).

## Facts

### Research prototypes and patents

- 何瑾月 and colleagues report a PLA-unit ChatGLM2-6B writing prototype using retrieval and prompting; its reported 65.3 score is reviewers' averaged writing-quality rating, with useful drafting assistance but imperfect semantic relevance. [何瑾月 2025 f1, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/PLA%20information-service%20writing%20prototype%20-%20ChatGLM2-6B%20RAG%202025.md).
- 洪万福 and co-applicants disclose Qwen-based military-question-answer adaptation using approximately 200,000 pairs; their patent reports improvements over original LoRA but omits the Qwen version and leaves percentage-versus-percentage-point interpretation unresolved. [洪万福 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Qwen%20military%20fine-tuning%20-%20DataExa%20patent%20CN118780362A.md).

### Procurement and deployment records

- HTX's March 2025 showcase named in-house HomeTeam LLAMA and HomeTeam Qwen prototypes, including a speech-capable demonstration; the agency supplied no base-checkpoint version, while attendees' interest in deployment remained prospective. [Giam 2025 f1, f2, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/HTX%20-%20HomeTeam%20LLAMA%20and%20HomeTeam%20Qwen%20showcase%202025.md).
- Lockheed Martin reports integrating Llama into its on-premises LMText Navigator and broad employee use of that capability; the announcement leaves model version and Llama-specific usage unstated and provides no controlled productivity result or deployed military-personnel denominator. [Lockheed Martin 2024 f1, f2, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/Lockheed%20Martin%20-%20Llama%20in%20LMText%20Navigator%202024.md).
- A May 2026 military procurement notice claims an existing local DeepSeek R1 70B system serves teaching, research and management, while requesting Qwen 3.5 integration in an upgrade; its concurrency statement is claimed capacity rather than a measured load-test result. [军队采购网 2026 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Military%20procurement%20-%20DeepSeek%20teaching-system%20upgrade%20consultation%202026.md).
- Shijiazhuang police's procurement award names a China Mobile branch and a batch including a DeepSeek cluster appliance; the award value covers hardware goods and does not measure model effectiveness or the standalone cost of weights. [石家庄市公共资源交易中心 2025 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/Shijiazhuang%20police%20-%20DeepSeek%20hardware%20award%202025.md).
- TRS's 2024 annual-report summary claims DeepSeek-based products serving defence, military-university and police customers; it names no base-model version, predates R1, and unresolved table alignment prevents firm product-to-client mapping. [拓尔思信息技术股份有限公司 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/TRS%20Tuotian%20-%20DeepSeek%20foundation%20and%20defence%20customers%202024%20report.md).

- Wuhan's First Compulsory Rehabilitation Centre reports completing local DeepSeek R1 deployment in March 2025; the official account gives no parameter size or distillation status and no validated benefit estimate. [武汉市司法局第一强戒所率先实现DeepSeek大模型本地部署 f1](../sources/AI%20infrastructure%20security/2026-10-17/Wuhan%20compulsory%20rehabilitation%20-%20Local%20DeepSeek%20R1%202025.md)

- Yunnan police's April 17, 2026 statement claims deployment of DeepSeek and Qwen for intelligence compilation, investigations and legal advice; versions, sizes and hosting arrangements are unstated. [云南省公安机关推进“四项建设” 培育公安机关新质战斗力 f1](../sources/AI%20infrastructure%20security/2026-10-17/Yunnan%20police%20-%20DeepSeek%20and%20Qwen%20deployment%20statement%202026.md)

### Supplier access policies

- Meta's November 2024 announcement opens Llama access to US defense and national-security agencies and supporting partners, naming hosted and self-managed deployments; its partner examples describe access and applications rather than independent evidence of operational effectiveness. [Clegg 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20-%20Llama%20for%20US%20national%20security%20November%202024.md).
- Meta's September 2025 announcement retrospectively dates Five Eyes national-security availability to late 2024 and extends access to additional named allies and NATO/EU institutions; the retrospective wording does not establish a common November start date for every country. [Kaplan 2025 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20-%20Llama%20national%20security%20access%20for%20allies%202025.md).
- Baptista and Potkin report tenders referencing DeepSeek and Qwen in military contexts, while cautioning that patents need not represent operational technology; reported developer and ministry nonresponses establish neither consent nor verified deployment. [Baptista 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Reuters%20-%20Chinese%20military%20DeepSeek%20and%20Qwen%20procurement%20review%202025.md).
- Pomfret and Pang report Meta's statement that PLA use violated its acceptable-use policy, alongside unverified ChatBIT capabilities and conflicting base-model metadata; the record establishes a licensing objection rather than effective exclusion after release. [Pomfret 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Reuters%20-%20Chinese%20researchers%20ChatBIT%20and%20Meta%20response%202024.md).
- Reuters reports an unnamed US official's allegation that DeepSeek supported military activity beyond public access, but could not independently verify the procurement data; the reported nonresponse concerned privacy and chip acquisition rather than explicitly military-use questions. [Martina 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Reuters%20-%20DeepSeek%20military-support%20allegation%20June%202025.md).

## Views

## Contradictions

## Key numbers

## Open questions

None linked.

## Gaps

The selected publications do not establish battlefield effectiveness, population-wide deployment coverage or compliance with stated supplier restrictions.

## Sources

- [A hi-tech flex!](../sources/AI%20infrastructure%20security/2026-10-17/HTX%20-%20HomeTeam%20LLAMA%20and%20HomeTeam%20Qwen%20showcase%202025.md) · tier 2 · "post" · 2025
- [Exclusive: Chinese researchers develop AI model for military use on back of Meta's Llama](../sources/AI%20infrastructure%20security/2026-10-17/Reuters%20-%20Chinese%20researchers%20ChatBIT%20and%20Meta%20response%202024.md) · tier 2 · "article" · 2024
- [Exclusive: DeepSeek aids China's military and evaded export controls, US official says](../sources/AI%20infrastructure%20security/2026-10-17/Reuters%20-%20DeepSeek%20military-support%20allegation%20June%202025.md) · tier 2 · "article" · 2025
- [Lockheed Martin, Meta Collaborate on Large Language Models for National Security Applications](../sources/AI%20infrastructure%20security/2026-10-17/Lockheed%20Martin%20-%20Llama%20in%20LMText%20Navigator%202024.md) · tier 2 · "post" · 2024
- [Open Source AI Can Help America Lead in AI and Strengthen Global Security](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20-%20Llama%20for%20US%20national%20security%20November%202024.md) · tier 2 · "post" · 2024
- [Robot dogs and AI drone swarms: How China could use DeepSeek for an era of war](../sources/AI%20infrastructure%20security/2026-10-17/Reuters%20-%20Chinese%20military%20DeepSeek%20and%20Qwen%20procurement%20review%202025.md) · tier 2 · "article" · 2025
- [Strengthening US National Security by Making Llama Available to Key Allies](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20-%20Llama%20national%20security%20access%20for%20allies%202025.md) · tier 2 · "post" · 2025
- [一种军事大模型的微调训练方法、装置以及设备 / A fine-tuning training method, device and equipment for a large military model](../sources/AI%20infrastructure%20security/2026-10-17/Qwen%20military%20fine-tuning%20-%20DataExa%20patent%20CN118780362A.md) · tier 2 · "report" · 2024
- [云南省公安机关推进“四项建设” 培育公安机关新质战斗力](../sources/AI%20infrastructure%20security/2026-10-17/Yunnan%20police%20-%20DeepSeek%20and%20Qwen%20deployment%20statement%202026.md) · tier 2 · "webpage" · 2026
- [大语言模型在军队信息服务工作中应用探索](../sources/AI%20infrastructure%20security/2026-10-17/PLA%20information-service%20writing%20prototype%20-%20ChatGLM2-6B%20RAG%202025.md) · tier 2 · "paper" · 2025
- [拓尔思信息技术股份有限公司2024年年度报告摘要](../sources/AI%20infrastructure%20security/2026-10-17/TRS%20Tuotian%20-%20DeepSeek%20foundation%20and%20defence%20customers%202024%20report.md) · tier 2 · "report" · 2025
- [某大模型升级征求意见公告（第一次）](../sources/AI%20infrastructure%20security/2026-10-17/Military%20procurement%20-%20DeepSeek%20teaching-system%20upgrade%20consultation%202026.md) · tier 2 · "webpage" · 2026
- [武汉市司法局第一强戒所率先实现DeepSeek大模型本地部署](../sources/AI%20infrastructure%20security/2026-10-17/Wuhan%20compulsory%20rehabilitation%20-%20Local%20DeepSeek%20R1%202025.md) · tier 2 · "webpage" · 2025
- [石家庄市公安局科技信息化支队采购大模型硬件设备公开招标中标公告](../sources/AI%20infrastructure%20security/2026-10-17/Shijiazhuang%20police%20-%20DeepSeek%20hardware%20award%202025.md) · tier 2 · "webpage" · 2025
