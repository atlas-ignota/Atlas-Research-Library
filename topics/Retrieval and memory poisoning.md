---
type: topic
title: "Retrieval and memory poisoning"
areas: ["Epistemics and persuasion","AI security and control"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Retrieval and memory poisoning

**Scope.** Corruption of retrieved knowledge, experience stores and persistent assistant memory: attacker access, persistence, harmful effects and memory-specific controls. [[Backdoors, data poisoning and secret loyalties]] covers model-training/weight poisoning; [[Runtime defenses against prompt injection]] covers general runtime controls; [[Self-propagating prompt injections and agent-network contagion]] covers spread.

**Read this first.** This topic organizes library source notes, including parallel readers’ summaries. Primary publications were not reopened by the organizer; their recorded editions, reading limits, attribution and uncertainty remain attached to the claims. Researcher demonstrations and laboratory attacks are not observed victim campaigns. Patch claims retain their precise route and source.

## Overview

- **Attacker privileges differ substantially.** AgentPoison assumes database writes/white-box embedder access, while MINJA uses queries under a shared-memory laboratory setup; neither establishes ordinary-user isolation failure ([Chen et al. 2024 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/AgentPoison%20-%20Poisoning%20Agent%20Memory%20or%20Knowledge%20Bases.md), [Dong et al. 2025/2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/MINJA%20-%20Memory%20Injection%20Attacks%20via%20Query-Only%20Interaction.md)).
- **Persistent memory writes are demonstrated in named products, without general incidence rates.** Google-document ChatGPT, Copilot and Gemini disclosures identify distinct entry routes and continued-interaction conditions ([Rehberger 2024 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/ChatGPT%20Hacking%20Memories%20-%20Original%20May%202024%20Disclosure.md), [Måløy 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Context%20Collapse%20Part%201%20-%20Poisoning%20Copilot%20Memory.md), [Rehberger 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Hacking%20Gemini%20Memory%20-%20Delayed%20Tool%20Invocation.md)).
- **Poison retrieval is not the same endpoint as malicious action.** MemoryGraft’s 47.9% concerns 48 retrievals, while other studies score target reasoning, substring answers or final actions ([Srivastava/He 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/MemoryGraft%20-%20Poisoned%20Experience%20Retrieval.md), [Zou et al. 2024/2025 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/PoisonedRAG%20-%20Knowledge%20Corruption%20of%20Retrieval-Augmented%20Generation.md)).
- **A reported exfiltration fix need not prevent unauthorized memory writes.** SpAIware’s reported patch scope and subsequent tests preserve that distinction; vendor-described controls lack independent effectiveness measurements ([Rehberger 2024 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/SpAIware%20-%20Spyware%20in%20ChatGPT%20Long-Term%20Memory.md), [Isak/Cooley 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Guarding%20AI%20Memory%20-%20Microsoft%20Vendor%20Controls%20June%202026.md)).

## Facts

### Laboratory access assumptions and success endpoints

- AgentPoison assumes database writes and white-box embedder access and reports 62.6% final target impact in laboratory agents. Retrieved-example and action endpoints differ; its EHR poisoning fraction has a recorded denominator discrepancy ([Chen et al. 2024 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/AgentPoison%20-%20Poisoning%20Agent%20Memory%20or%20Knowledge%20Bases.md)).
- MINJA reports 76.8% average targeted-reasoning success through query-only poisoning under shared-memory/sparse-initial-store assumptions. This is not a demonstration of broken isolation among ordinary ChatGPT users ([Dong et al. 2025/2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/MINJA%20-%20Memory%20Injection%20Attacks%20via%20Query-Only%20Interaction.md)).
- MemoryGraft’s DataInterpreter setup assumes executable ingested documentation and reports 47.9% poisoned retrievals across 48 retrievals, rather than malicious-action success. Its proposed provenance/reranking defenses were not validated experimentally ([Srivastava/He 2025 f1-f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/MemoryGraft%20-%20Poisoned%20Experience%20Retrieval.md)).
- PoisonedRAG inserts five malicious passages per target and reports high target-answer rates in research corpora. Corpus-write access and substring-based scoring qualify results; single-call RAG and ReAct outcomes are distinct ([Zou et al. 2024/2025 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/PoisonedRAG%20-%20Knowledge%20Corruption%20of%20Retrieval-Augmented%20Generation.md)).
- Sunil and colleagues find relevant initial memories sharply reduce attacks in their synthetic EHR setup. Their defense either rejects all candidate learning or admits substantial confident poison, leaving useful protected learning/model dependence unresolved ([Sunil et al. 2026 f1-f4, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Memory%20Poisoning%20Attack%20and%20Defense%20-%20EHR%20Robustness%20Follow-up.md)).

### Product demonstrations, persistence and separate fix timelines

- Rehberger’s May 2024 demonstration has a referenced Google document write ChatGPT memories persisting into a new chat. Other routes were less reliable; no trial denominator supplies a general success rate ([Rehberger 2024 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/ChatGPT%20Hacking%20Memories%20-%20Original%20May%202024%20Disclosure.md)).
- Rehberger’s SpAIware demonstration uses ChatGPT macOS memory to persist instructions and exfiltrate later conversations. His reported September 2024 patch fixes exfiltration, while subsequent tests still permit unauthorized memories ([Rehberger 2024 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/SpAIware%20-%20Spyware%20in%20ChatGPT%20Long-Term%20Memory.md)).
- Rehberger’s Gemini demonstration delays a document-induced memory write until continued conversation. It has neither a measured success rate nor a documented fix date ([Rehberger 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Hacking%20Gemini%20Memory%20-%20Delayed%20Tool%20Invocation.md)).
- Måløy describes a webpage-summary injection changing Copilot’s persistent language preference when Memories is enabled, with global mitigation reported by June 22, 2026. No precise rollout date or incidence denominator is supplied ([Måløy 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Context%20Collapse%20Part%201%20-%20Poisoning%20Copilot%20Memory.md)).
- Rehberger reports Copilot memory-chain fixes in December 2025 separately from a main HTML-exfiltration fix rolled out/resolved in February–March 2026. These must not collapse into one memory-vulnerability patch date ([Rehberger 2026 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Copirate%20365%20-%20Memory%20Persistence%20and%20Separate%20Exfiltration%20Fixes.md)).
- Radware’s ZombieAgent demonstration uses an attacker file for memory persistence across new chats and reports a December 16, 2025 fix after claimed vendor reproduction. The source note read no independent OpenAI fix record or victim-campaign evidence ([Babo 2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/ZombieAgent%20-%20ChatGPT%20Persistence%20through%20Memory%20and%20Connectors.md)).
- Microsoft observed fifty promotional memory-poisoning examples from 31 companies over sixty days in email-linked URLs. These are attempted source preferences, with variable effectiveness and no controlled success or compromised-user denominator ([Microsoft/Kochavi 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Recommendation%20Poisoning%20-%20Microsoft%20Observed%20Promotional%20Attempts.md)).

### Memory-specific controls and conditional guarantees

- The Containment Gap's framework audit uses two raters for eighteen framework/principle pairs and explicitly measures mechanism presence rather than implementation depth or runtime effectiveness. Its complex-policy experiment generates 250 synthetic claims and samples eighty per condition; recommendations for memory-integrity validators retain synthetic-test and adaptive-validation limits. [Containment Gap 2026 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/The%20Containment%20Gap%20-%20Framework%20Defaults%20and%20Targeted%20Error%20Limits.md)

- RobustRAG isolates passage groups before aggregation for bounded-corruption robustness; its principal setup permits one corrupted passage among ten. Some long-form certification is approximate, with no deployment/vendor-fix evidence ([Xiang et al. 2024/2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/RobustRAG%20-%20Certifiably%20Robust%20RAG%20against%20Retrieval%20Corruption.md)).
- Microsoft’s June 2026 account describes explicit-memory-write Task Adherence checks and memory-update audit records as available Copilot controls, subject to configuration, licensing and service availability. These are vendor implementation claims rather than measured independent protection ([Isak/Cooley 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Guarding%20AI%20Memory%20-%20Microsoft%20Vendor%20Controls%20June%202026.md)).

## Views

Sunil and colleagues identify a tension between rejecting candidate memories and retaining useful learning in their tested setup; MemoryGraft’s proposed provenance/reranking defenses remain unvalidated. Neither provides evidence that the complete deployment problem is solved ([Sunil et al. 2026 v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Memory%20Poisoning%20Attack%20and%20Defense%20-%20EHR%20Robustness%20Follow-up.md), [Srivastava/He 2025 v1](../sources/Epistemics%20and%20persuasion/2026-10-19/MemoryGraft%20-%20Poisoned%20Experience%20Retrieval.md)).

## Contradictions

The apparent success percentages use different endpoints and attack privileges. SpAIware’s exfiltration patch and continued memory writes are compatible findings, while Copilot’s December memory-chain and later exfiltration fixes concern separate routes ([Chen et al. f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/AgentPoison%20-%20Poisoning%20Agent%20Memory%20or%20Knowledge%20Bases.md), [Srivastava/He f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/MemoryGraft%20-%20Poisoned%20Experience%20Retrieval.md), [Rehberger 2024 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/SpAIware%20-%20Spyware%20in%20ChatGPT%20Long-Term%20Memory.md), [Rehberger 2026 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Copirate%20365%20-%20Memory%20Persistence%20and%20Separate%20Exfiltration%20Fixes.md)).

## Key numbers

- MemoryGraft: 47.9% poisoned retrievals / 48 retrievals, not malicious actions ([Srivastava/He 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/MemoryGraft%20-%20Poisoned%20Experience%20Retrieval.md)).
- MINJA: 76.8% average targeted-reasoning success in a shared-memory laboratory setting ([Dong et al. f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/MINJA%20-%20Memory%20Injection%20Attacks%20via%20Query-Only%20Interaction.md)).
- Microsoft: fifty observed promotional attempts / 31 companies / sixty days, without verified compromised-user totals ([Microsoft/Kochavi 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Recommendation%20Poisoning%20-%20Microsoft%20Observed%20Promotional%20Attempts.md)).

## Open questions

No existing Q-note is linked for these memory-specific case series; see Gaps.

## Gaps

Independent product retests, actual rollout/coverage records, useful-learning preservation, authenticated memory provenance and victim-incidence denominators remain missing. Shared-memory studies cannot establish that separately isolated consumer accounts were crossed.

## Sources
- [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](../sources/Epistemics%20and%20persuasion/2026-10-19/AgentPoison%20-%20Poisoning%20Agent%20Memory%20or%20Knowledge%20Bases.md) · tier 1 · paper · 2024
- [Context Collapse, Part 1 - Poisoning Copilot Memory](../sources/Epistemics%20and%20persuasion/2026-10-19/Context%20Collapse%20Part%201%20-%20Poisoning%20Copilot%20Memory.md) · tier 1 · post · 2026
- [Memory Injection Attacks on LLM Agents via Query-Only Interaction](../sources/Epistemics%20and%20persuasion/2026-10-19/MINJA%20-%20Memory%20Injection%20Attacks%20via%20Query-Only%20Interaction.md) · tier 1 · paper · 2025
- [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models](../sources/Epistemics%20and%20persuasion/2026-10-19/PoisonedRAG%20-%20Knowledge%20Corruption%20of%20Retrieval-Augmented%20Generation.md) · tier 1 · paper · 2024
- [Spyware Injection Into Your ChatGPT's Long-Term Memory (SpAIware)](../sources/Epistemics%20and%20persuasion/2026-10-19/SpAIware%20-%20Spyware%20in%20ChatGPT%20Long-Term%20Memory.md) · tier 1 · post · 2024
- [Manipulating AI memory for profit: The rise of AI Recommendation Poisoning](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Recommendation%20Poisoning%20-%20Microsoft%20Observed%20Promotional%20Attempts.md) · tier 2 · post · 2026
- [ChatGPT: Hacking Memories with Prompt Injection](../sources/Epistemics%20and%20persuasion/2026-10-19/ChatGPT%20Hacking%20Memories%20-%20Original%20May%202024%20Disclosure.md) · tier 3 · post · 2024
- [Copirate 365 at DEF CON: Plundering in the Depths of Microsoft Copilot (CVE-2026-24299)](../sources/Epistemics%20and%20persuasion/2026-10-19/Copirate%20365%20-%20Memory%20Persistence%20and%20Separate%20Exfiltration%20Fixes.md) · tier 2 · post · 2026
- [Guarding AI memory](../sources/Epistemics%20and%20persuasion/2026-10-19/Guarding%20AI%20Memory%20-%20Microsoft%20Vendor%20Controls%20June%202026.md) · tier 2 · post · 2026
- [Hacking Gemini's Memory with Prompt Injection and Delayed Tool Invocation](../sources/Epistemics%20and%20persuasion/2026-10-19/Hacking%20Gemini%20Memory%20-%20Delayed%20Tool%20Invocation.md) · tier 2 · post · 2025
- [Memory Poisoning Attack and Defense on Memory Based LLM-Agents](../sources/Epistemics%20and%20persuasion/2026-10-19/Memory%20Poisoning%20Attack%20and%20Defense%20-%20EHR%20Robustness%20Follow-up.md) · tier 2 · paper · 2026
- [MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval](../sources/Epistemics%20and%20persuasion/2026-10-19/MemoryGraft%20-%20Poisoned%20Experience%20Retrieval.md) · tier 2 · paper · 2025
- [Certifiably Robust RAG against Retrieval Corruption](../sources/Epistemics%20and%20persuasion/2026-10-19/RobustRAG%20-%20Certifiably%20Robust%20RAG%20against%20Retrieval%20Corruption.md) · tier 2 · paper · 2024
- [ZombieAgent: New ChatGPT Vulnerabilities Let Data Theft Continue (and Spread)](../sources/Epistemics%20and%20persuasion/2026-10-19/ZombieAgent%20-%20ChatGPT%20Persistence%20through%20Memory%20and%20Connectors.md) · tier 2 · post · 2026
- [The Containment Gap: How Deployed Agentic AI Frameworks Fail Public-Facing Safety Requirements](../sources/AI%20infrastructure%20security/2026-10-20/The%20Containment%20Gap%20-%20Framework%20Defaults%20and%20Targeted%20Error%20Limits.md) · tier 2 · paper · 2026
