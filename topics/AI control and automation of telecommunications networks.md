---
type: topic
title: "AI control and automation of telecommunications networks"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI control and automation of telecommunications networks

**Scope.** AI and automated authority over telecom configuration, remediation, power and physical radio adjustment: deployed systems, pilots, architecture proposals and permission boundaries. [[AI control and programming of industrial systems]] covers plant/grid control; [[Telecom supplier assurance and source-to-binary correspondence]] covers supplier assurance, and [[Gas and telecommunications during prolonged blackouts]] covers outage endurance.

**Read this first.** This topic organizes the library source notes and preserves their edition, reading and attribution limits. Original publications were not newly rechecked in this organizing pass.

## Overview

- **Operators report bounded live actuation.** Telekom reports production remediation, SKT describes command execution with approval of dangerous commands, and Vodafone reports a single-site antenna pilot. [Geelen 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Deutsche%20Telekom%20-%20RAN%20Guardian%20production%20and%20MINDR%20plans%202026.md) [SKT 2024 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/SK%20Telecom%20-%20Deployed%20AI%20Orchestrator%20and%20dangerous-command%20approval%202024.md) [Vodafone 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20-%20Autonomous%20antenna%20adjustment%20live%20pilot%20July%202026.md)
- **Permission choices differ across designs.** Ericsson requires preferred-remedy approval in one architecture; the Vodafone/Google guide distinguishes high-stakes approval from lower-level loops; Nokia advocates bounded actuation without per-event approval. [Ericsson 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Ericsson%20-%20Human%20approval%20before%20agentic%20actuation%20June%202026.md) [Implementation guide 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20Google%20Cloud%20-%20Self-optimizing%20autonomous%20network%20implementation%20guide%202026.md) [Nokia governance 2026 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Nokia%20-%20Glass%20Box%20governance%20of%20autonomous%20changes%202026.md)
- **L4 counts often describe selected processes, self-assessment or plans.** China Mobile, TM Forum and regional survey records do not establish independently verified whole-carrier autonomy. [Taaffe 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/China%20Mobile%20-%20TM%20Forum%20NOC%20self-assessment%20case%20study%202025.md) [Webb 2025 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/TM%20Forum%20-%20Regional%20autonomous-network%20survey%202025.md)
- **Recovery safeguards are frequently recommendations.** GCOT and the implementation guide prescribe intervention and fallback, without proving carrier implementation or measured rollback reliability. [GCOT 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/GCOT%20-%20Security%20and%20resilience%20principles%20for%206G%202026.md) [Implementation guide 2026 f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20Google%20Cloud%20-%20Self-optimizing%20autonomous%20network%20implementation%20guide%202026.md)

## Facts

### Reported production authority and narrow pilots

- Vodafone's Tenorio reports over 70 million autonomous network configuration changes in 2025 and a current Autonomous Network pilot whose agents can change configuration, reset elements or raise tickets. The total is not a measured LLM-agent count, and human-escalation thresholds remain unspecified. [Tenorio 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Verizon%20-%20Automated%20changes%20and%20agent%20pilot%20June%202026.md)

- China Mobile's 2024 annual results claim production-scale network large-model applications and L4 in some scenarios, including automatic network configuration. The March 2025 corporate report establishes neither independent certification nor whole-network autonomy. [China Mobile 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/China%20Mobile%20-%20Selected%20L4%20scenarios%20in%202024%20annual%20results.md)

- TM Forum reports China Mobile's September 2025 L4 status as operator self-assessment under ANL and says provincial solutions were being replicated nationwide. These are reported rollout claims, without independently verified whole-network coverage. [Taaffe 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/China%20Mobile%20-%20TM%20Forum%20NOC%20self-assessment%20case%20study%202025.md)

- Vodafone says it launched AI-driven Adaptive Power Backup in Greece in November 2025, with Turkey a trial and other markets planned for 2026. It describes autonomously sleeping nonessential equipment while preserving emergency/voice/SMS channels, without scenario-level measured extension effects. [Vodafone 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20-%20Adaptive%20Power%20Backup%20deployed%20in%20Greece%202025.md)

- AT&T reports a production customer-service update workflow with required human checkpoints, logging and role-based access. Its network-alert agent example is phrased as a possible recommendation/patch-writing workflow, without deployed network-configuration authority. [Markus 2025 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/AT%26T%20-%20Agent%20workflows%20with%20human%20checkpoints%20November%202025.md)

- Deutsche Telekom announced RAN Guardian live in November 2025, with an agent implementing capacity responses such as resource reallocation or configuration changes. Its operator account omits command-level permissions, per-change approvals and rollback policy. [Geelen 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Deutsche%20Telekom%20-%20RAN%20Guardian%20live%20configuration%20agents%202025.md)

- Telekom reports RAN Guardian in German production and over 100 autonomously triggered remediation actions in its first month. MINDR’s broader releases were still planned for later 2026; monitoring 611 carnival sites and adjusting five sites describe different operational scopes. [Geelen 2026 f1–f3; Summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Deutsche%20Telekom%20-%20RAN%20Guardian%20production%20and%20MINDR%20plans%202026.md)

- SK Telecom says its 2024 AI Orchestrator covers its 5G/LTE wireline network and translates scripts into equipment-specific inspection/control commands. Dangerous-command code requires an authorized approver; the release does not disclose detection criteria, other-command approvals or rollback timing, or establish that an LLM selects every change. [SKT 2024 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/SK%20Telecom%20-%20Deployed%20AI%20Orchestrator%20and%20dangerous-command%20approval%202024.md)

- SKT’s June 2026 L4 level remains a goal; Spider detects anomalies and automatically recommends actions. These recommendation claims do not establish Spider’s execution authority or inherit the earlier Orchestrator’s command permissions. [SKT 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/SK%20Telecom%20-%20Level%204%20goal%20and%20Spider%20recommendations%20June%202026.md)

- Vodafone’s Tirana pilot lets an algorithm rotate or tilt one mast’s antenna without human intervention, with physical movement taking 20–30 minutes. It is a narrow live physical-actuation trial, without nationwide deployment, a demonstrated LLM role or disclosed emergency-stop/rollback rules. [Vodafone 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20-%20Autonomous%20antenna%20adjustment%20live%20pilot%20July%202026.md)

### Product releases and proposed actuation architectures

- Huawei's March 2026 AN L4 Phase 2 launch claims millisecond network-element decisions and cross-supplier agent collaboration for fault, energy and experience tasks. The product announcement supplies no installed-customer inventory, action-permission matrix or rollback results. [Huawei 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Huawei%20-%20AN%20L4%20Phase%202%20launch%20March%202026.md)

- Samsung's February 2026 CognitiV description says agents act on networks using their own reasoning and describes digital-twin what-if analysis before changes. It supplies no named production deployment or mandatory approval/rollback gate. [Seol 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Samsung%20-%20CognitiV%20AI%20Agent%20Fabric%20February%202026.md)

- Ericsson’s June 2026 architecture requires human approval of the preferred remedy before an actuation agent invokes automation, MCP or product APIs. It names no production carrier, command allow-list or approval exemptions. [Svensson et al. 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Ericsson%20-%20Human%20approval%20before%20agentic%20actuation%20June%202026.md)

- Nokia’s June 2026 release advertises autonomous Agent Library actions and policy-bounded NSP guidance, alongside NTT DOCOMO AutoPilot trials. Release/trial evidence supplies no named carrier’s routing/core change permissions or rollback procedure. [Nokia 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Nokia%20-%20Agentic%20autonomous-networks%20portfolio%20June%202026.md)

- Vodafone/Google Cloud/TM Forum’s implementation guide illustrates routing changes, core scaling and bearer/session policy actuation. It recommends human approval for high-stakes reconfiguration, scoped MCP tools, digital-twin preflight checks and stable-baseline fallback; these are architecture requirements without a production permission matrix or rollback test. [Naughton et al. 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20Google%20Cloud%20-%20Self-optimizing%20autonomous%20network%20implementation%20guide%202026.md)

- ZTE advertises remote control and 21 L4 scenario deployments in March 2026, without a scenario/customer inventory, acceptance method or concrete action/rollback permissions. Its work-order-free operations language is a vendor destination claim. [ZTE 2026 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/ZTE%20-%20AIR%20Net%20and%2021%20L4%20scenarios%20March%202026.md)

### Surveys, permission expectations and policy principles

- TM Forum's June 2026 account repeats a survey of eighty operators in which 20% expected L4 or above by 2027 and 81% targeted it by 2030. Its forty new ANLAV certificates span Levels 2–4 and seventeen providers, so they are not forty L4 deployments. [TM Forum 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/TM%20Forum%20-%20Level%204%20operator%20plans%20and%20validations%20June%202026.md)

- Webb's 2025 regional survey includes 141 individual respondents and excludes China; its L4 column gives 4% now, 23% for 2026 and 85% for 2030. These are self-reports/plans, and the report warns that L4 claims likely cover one domain or process rather than an entire carrier. [Webb 2025 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/TM%20Forum%20-%20Regional%20autonomous-network%20survey%202025.md)

- GCOT’s 2026 6G principles call for agent authorization monitoring, restraints on autonomous actions, recovery after AI failure and continuing human intervention. These are government principles, without binding product permissions or a universal per-change approval rule. [GCOT 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/GCOT%20-%20Security%20and%20resilience%20principles%20for%206G%202026.md)

- HFS/Amdocs surveyed 90 Tier-1 telecom executives, but Exhibit 10 asks about acceptable OSS authority within the next 12 months. Among 28 OSS respondents, 14% wanted approval for all actions, 32% low-risk autonomy, 50% conditional autonomy and 4% full qualified-process autonomy; proven guardrails/rollback are a condition, without validation in this survey. [HFS 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/HFS%20Amdocs%20-%20Telecom%20agent%20autonomy%20permissions%20survey%202026.md)

## Views

- Ericsson's July 2026 proposed architecture assigns some remediation to actuation agents and escalates other actions to humans under policy; legacy hooks can use command-line interfaces. Its independent verification and digital-twin recommendations are design prescriptions rather than an installed permission/rollback audit. [Challita et al. 2026 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Ericsson%20-%20Agentic%20closed-loop%20autonomy%20white%20paper%20July%202026.md)

- GCOT's January 2025 principles expressly call for human oversight/intervention for critical large-scale decisions and discuss kill-switch scenarios, overrides and automated recovery. These are policy recommendations, without evidence of carrier implementation. [GCOT 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/GCOT%20-%20AI%20adoption%20principles%20for%20telecommunications%202025.md)

- Nokia’s Sunay and Mahajan propose observer, advisor and actuator roles, progressing from advisory operation to bounded execution without per-event approval after observability, provenance and rollback validation. Scope, rate and blast-radius constraints are advocated, without implemented carrier thresholds or test results. [Sunay and Mahajan 2026 f1, v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Nokia%20-%20Glass%20Box%20governance%20of%20autonomous%20changes%202026.md)

## Contradictions

## Key numbers

## Open questions

## Gaps

Named deployments seldom publish command allow-lists, escalation thresholds, versioned approval exemptions, rollback tests or verified emergency-stop performance. Configuration-change totals do not identify an LLM’s role.

## Sources
- [Networks that reason and act: Adapting Agentic AI for intent-driven, closed-loop autonomy](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Ericsson%20-%20Agentic%20closed-loop%20autonomy%20white%20paper%20July%202026.md) · tier 1 · report · 2026
- [GCOT Security and Resilience Principles for 6G](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/GCOT%20-%20Security%20and%20resilience%20principles%20for%206G%202026.md) · tier 1 · report · 2026

- [Bringing Agentic Power to Bear Across AT&T’s Entire Business](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/AT%26T%20-%20Agent%20workflows%20with%20human%20checkpoints%20November%202025.md) · tier 2 · post · 2025
- [2024 Annual Results](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/China%20Mobile%20-%20Selected%20L4%20scenarios%20in%202024%20annual%20results.md) · tier 2 · report · 2025
- [China Mobile achieves Level 4 AN in network operation center with intelligent agents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/China%20Mobile%20-%20TM%20Forum%20NOC%20self-assessment%20case%20study%202025.md) · tier 2 · article · 2025
- [Deutsche Telekom: AI agents for mobile network](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Deutsche%20Telekom%20-%20RAN%20Guardian%20live%20configuration%20agents%202025.md) · tier 2 · post · 2025
- [Deutsche Telekom and Google Cloud Collaborate for Superior Network Experience with Agentic AI](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Deutsche%20Telekom%20-%20RAN%20Guardian%20production%20and%20MINDR%20plans%202026.md) · tier 2 · post · 2026
- [From data to decisions: Make agentic AI-driven telecom operations a reality](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Ericsson%20-%20Human%20approval%20before%20agentic%20actuation%20June%202026.md) · tier 2 · post · 2026
- [Global Coalition on Telecommunications: principles on AI adoption in the telecommunications industry](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/GCOT%20-%20AI%20adoption%20principles%20for%20telecommunications%202025.md) · tier 2 · report · 2025
- [Agentic AI forever changes the telco operating model](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/HFS%20Amdocs%20-%20Telecom%20agent%20autonomy%20permissions%20survey%202026.md) · tier 2 · report · 2026
- [Huawei Launches New AN L4 Solution for Higher-level Autonomous Network Deployment](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Huawei%20-%20AN%20L4%20Phase%202%20launch%20March%202026.md) · tier 3 · post · 2026
- [Nokia advances autonomous networks portfolio with upgraded agentic AI capabilities #DTW26](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Nokia%20-%20Agentic%20autonomous-networks%20portfolio%20June%202026.md) · tier 3 · post · 2026
- [The Glass Box Imperative: Governing intent-based automation in AI-Native networks](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Nokia%20-%20Glass%20Box%20governance%20of%20autonomous%20changes%202026.md) · tier 2 · post · 2026
- [The Backbone of Next-Generation Networks Evolution: Virtualization, AI, and Automation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Samsung%20-%20CognitiV%20AI%20Agent%20Fabric%20February%202026.md) · tier 3 · post · 2026
- [SKT, 유선 네트워크 운용관리 자동화한 ‘AI 오케스트레이터’ 개발∙상용화](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/SK%20Telecom%20-%20Deployed%20AI%20Orchestrator%20and%20dangerous-command%20approval%202024.md) · tier 2 · post · 2024
- [SKT, ‘DTW 이그나이트 2026’서 AI 자율 네트워크 청사진 공개](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/SK%20Telecom%20-%20Level%204%20goal%20and%20Spider%20recommendations%20June%202026.md) · tier 3 · post · 2026
- [Autonomous Networks Leadership Forum spotlights Level 4 shift from cost-cutting to revenue growth](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/TM%20Forum%20-%20Level%204%20operator%20plans%20and%20validations%20June%202026.md) · tier 2 · post · 2026
- [A regional guide to autonomous networks progress](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/TM%20Forum%20-%20Regional%20autonomous-network%20survey%202025.md) · tier 2 · report · 2025
- [Architecting autonomy: Network infrastructure for the agentic era](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Verizon%20-%20Automated%20changes%20and%20agent%20pilot%20June%202026.md) · tier 2 · post · 2026
- [Vodafone to boost resilience and extend power backup time at 10,000 plus mobile sites serving emergency services](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20-%20Adaptive%20Power%20Backup%20deployed%20in%20Greece%202025.md) · tier 2 · post · 2025
- [Vodafone trials mobile mast powered with an AI brain and a robotic arm](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20-%20Autonomous%20antenna%20adjustment%20live%20pilot%20July%202026.md) · tier 3 · post · 2026
- [Self-Optimizing Autonomous Networks: An implementation guide](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Vodafone%20Google%20Cloud%20-%20Self-optimizing%20autonomous%20network%20implementation%20guide%202026.md) · tier 2 · report · 2026
- [ZTE and Industry Partners Drive L4 Autonomous Networks at MWC 2026, Pioneering the Era of Agentic AI in Network Operations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/ZTE%20-%20AIR%20Net%20and%2021%20L4%20scenarios%20March%202026.md) · tier 3 · post · 2026