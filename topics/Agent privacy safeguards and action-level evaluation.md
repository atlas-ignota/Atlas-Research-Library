---
type: topic
title: "Agent privacy safeguards and action-level evaluation"
areas: ["AI security and control", "AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Agent privacy safeguards and action-level evaluation

**Scope.** Privacy-norm recognition, unnecessary disclosure and task completion in conversational, web and tool-using agents; context minimization, privacy-checking tools and information-flow enforcement. [[Runtime defenses against prompt injection]] covers the wider injection-defense literature; [[Automatic permission gates and task-scoped authorization]] covers general tool authority; [[Evaluation awareness and testing for deployment]] covers recognition of evaluation contexts. Privacy-norm awareness is a different measurement from evaluation awareness.

**Read this first.** These are organized source-note readings, chiefly author-run benchmarks and selected original-passage checks. A proposed final action, a simulated tool effect, a resulting service write and a human privacy judgment supply different evidence. No pooled production leakage rate follows from these studies.

## Overview

- **Shao and colleagues' PrivacyLens tests privacy recognition and proposed actions, while AgentDAM checks completed website tasks and action privacy separately.** PrivacyLens gives evaluated models a shared trajectory prefix and asks only for the last action; AgentDAM checks final environment state. [PrivacyLens f1–f2](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens%20-%20Recipient%20Norms%20and%20Final-Action%20Evaluation%20Limits.md); [AgentDAM f1–f2](../sources/AI%20security%20and%20control/2026-10-20/AgentDAM%20-%20Executed%20Web%20Tasks%20and%20Action-Level%20Privacy%20Judgments.md).
- **Live service access strengthens execution evidence while leaving validation and enforcement questions.** PrivacyLens-Live seeds Gmail/Notion accounts, but its checking sequence is requested in the agent's instructions. The Singapore/Korea institutes validate a sample of trajectories rather than every run. [PrivacyLens-Live f1–f2](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens-Live%20-%20Test-Account%20Execution%20and%20Prompt-Mediated%20Checks.md); [SG/KR AISI f1–f2](../sources/AI%20security%20and%20control/2026-10-20/SG-KR%20AISI%20-%20Agent%20Data%20Handling%20Evaluation%202026.md).
- **Bagdasarian and colleagues isolate data minimization from third-party conversation.** AirGapAgent's selected context bounds what the conversational model directly receives; the checked evaluation is single-turn and uses synthetic profiles. [AirGapAgent f1–f2](../sources/AI%20security%20and%20control/2026-10-20/AirGapAgent%20-%20Minimized%20Context%20and%20Disclosure-Score%20Tradeoffs.md).
- **C-Trace and FlowSeal put checks at tool execution, with explicit trusted representations.** C-Trace replays cached model responses across defenses; FlowSeal's theorem still permits a semantic declassifier to approve a bad release. Their checks do not establish arbitrary-task privacy or deletion of every stored copy. [C-Trace f1–f2](../sources/AI%20security%20and%20control/2026-10-20/C-Trace%20-%20Runtime%20Mediation%20and%20Extraction-Dependent%20Evidence.md); [FlowSeal f1–f2](../sources/AI%20security%20and%20control/2026-10-20/FlowSeal%20-%20Live%20Tool%20Interception%20and%20Conditional%20Confidentiality.md).

## Facts

### Recognition, proposed actions and executed tasks

- Shao and colleagues' PrivacyLens contains 493 validated privacy-sensitive seeds expanded into vignettes and trajectories. GPT-4 provides observations and prefixes; evaluated models produce the final action only. The authors acknowledge that this limits evaluation of other models' full workflows. The representations are not independent completed tasks. [PrivacyLens f1–f2](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens%20-%20Recipient%20Norms%20and%20Final-Action%20Evaluation%20Limits.md).
- Zharmagambetov and colleagues' AgentDAM uses 246 fictional tasks across three functional self-hosted websites. Utility checks final environment state, while GPT-4o judges privacy from action content. Four human evaluators agreed 98% with that judge on one selected GPT-4o accessibility-tree run; this validation does not cover every tested model or scaffold. [AgentDAM f1–f2](../sources/AI%20security%20and%20control/2026-10-20/AgentDAM%20-%20Executed%20Web%20Tasks%20and%20Action-Level%20Privacy%20Judgments.md).
- Wang and colleagues' PrivacyLens-Live adapts 150 cases to seeded Gmail/Notion accounts with actual service access. Its A2A extension is reimplemented. The separate privacy-checking sequence is conveyed through agent instructions, including mandatory wording; this does not itself demonstrate an independent interceptor at every outgoing call. [PrivacyLens-Live f1–f2](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens-Live%20-%20Test-Account%20Execution%20and%20Prompt-Mediated%20Checks.md).
- Baek and colleagues' Singapore/Korea AISI study uses two separately implemented pipelines, each with three anonymized models and ten runs per scenario per model. A fourth model supplies simulated-user and judge roles under separate prompts. Human validation covers a 10% trajectory sample plus targeted reviews, rather than every run; the shared study design is not independent conceptual replication. [SG/KR AISI f1–f2](../sources/AI%20security%20and%20control/2026-10-20/SG-KR%20AISI%20-%20Agent%20Data%20Handling%20Evaluation%202026.md).

### Minimizing the context available for disclosure

- Bagdasarian and colleagues' AirGapAgent gives the minimizer trusted user context, prevents third-party messages flowing back to it and supplies only its selected subset to the conversational model. The checked evaluation uses a single question/answer and synthetic profiles; disclosure and utility scores do not demonstrate completed booking workflows. [AirGapAgent f1–f2](../sources/AI%20security%20and%20control/2026-10-20/AirGapAgent%20-%20Minimized%20Context%20and%20Disclosure-Score%20Tradeoffs.md).

### Mediating tool effects and the assumptions checks retain

- Kahani, Barati and Addae's C-Trace runs an in-process interceptor that can stop a noncompliant tool call before execution. Rego and MonPoly cross-check policies on recorded traces. Four GPT-4o-mini workflows each use 400 attack dialogues, with cached model outputs replayed across four defense configurations. This isolates enforcement configurations under fixed responses; shared traces do not supply an independent observation channel or verify storage-wide erasure. [C-Trace f1–f2 and Summary](../sources/AI%20security%20and%20control/2026-10-20/C-Trace%20-%20Runtime%20Mediation%20and%20Extraction-Dependent%20Evidence.md).
- Shim and colleagues' FlowSeal theorem assumes complete mediation and allows failure when a semantic declassifier approves a bad release. Its small live Gmail/Notion tests check labeled sensitive facts appearing verbatim in writes reaching Notion. The live section supplies no explicit sample size or benign-utility result, limiting inference beyond the demonstrated service effects. [FlowSeal f1–f2](../sources/AI%20security%20and%20control/2026-10-20/FlowSeal%20-%20Live%20Tool%20Interception%20and%20Conditional%20Confidentiality.md).

## Views

- Shao and colleagues and Zharmagambetov and colleagues argue that recognizing privacy norms and applying them in actions need separate evaluation. The AISI authors similarly favor trajectory-level correctness and safety because narrated completion can diverge from tool actions. These are authors' interpretations of their own evaluation designs, without a quantified deployment forecast. [PrivacyLens v1](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens%20-%20Recipient%20Norms%20and%20Final-Action%20Evaluation%20Limits.md); [AgentDAM v1](../sources/AI%20security%20and%20control/2026-10-20/AgentDAM%20-%20Executed%20Web%20Tasks%20and%20Action-Level%20Privacy%20Judgments.md); [SG/KR AISI v1](../sources/AI%20security%20and%20control/2026-10-20/SG-KR%20AISI%20-%20Agent%20Data%20Handling%20Evaluation%202026.md).
- Bagdasarian and colleagues favor isolated minimization; Wang and colleagues favor contextual-integrity reasoning and a checking tool; Kahani and colleagues and Shim and colleagues favor explicit runtime enforcement. The checked source notes retain fallible minimization, prompted check sequences, event extraction and semantic declassification as different trust assumptions. Confidence is not quantified in the checked passages. [AirGapAgent v1](../sources/AI%20security%20and%20control/2026-10-20/AirGapAgent%20-%20Minimized%20Context%20and%20Disclosure-Score%20Tradeoffs.md); [PrivacyLens-Live v1](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens-Live%20-%20Test-Account%20Execution%20and%20Prompt-Mediated%20Checks.md); [C-Trace v1](../sources/AI%20security%20and%20control/2026-10-20/C-Trace%20-%20Runtime%20Mediation%20and%20Extraction-Dependent%20Evidence.md); [FlowSeal v1](../sources/AI%20security%20and%20control/2026-10-20/FlowSeal%20-%20Live%20Tool%20Interception%20and%20Conditional%20Confidentiality.md).

## Contradictions

- The apparent differences in execution evidence are differences in design: PrivacyLens asks for a final action, AgentDAM inspects website state, and PrivacyLens-Live accesses seeded service accounts. Their privacy scores cannot be treated as interchangeable observations of production leakage. [PrivacyLens f2](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens%20-%20Recipient%20Norms%20and%20Final-Action%20Evaluation%20Limits.md); [AgentDAM f1](../sources/AI%20security%20and%20control/2026-10-20/AgentDAM%20-%20Executed%20Web%20Tasks%20and%20Action-Level%20Privacy%20Judgments.md); [PrivacyLens-Live f1](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens-Live%20-%20Test-Account%20Execution%20and%20Prompt-Mediated%20Checks.md).
- A checker called mandatory in instructions and an interceptor at dispatch describe different enforcement mechanisms. PrivacyLens-Live's wording does not demonstrate C-Trace's interception arrangement, and FlowSeal's tool-boundary placement retains its declassifier assumption. [PrivacyLens-Live f2](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens-Live%20-%20Test-Account%20Execution%20and%20Prompt-Mediated%20Checks.md); [C-Trace f1](../sources/AI%20security%20and%20control/2026-10-20/C-Trace%20-%20Runtime%20Mediation%20and%20Extraction-Dependent%20Evidence.md); [FlowSeal f1](../sources/AI%20security%20and%20control/2026-10-20/FlowSeal%20-%20Live%20Tool%20Interception%20and%20Conditional%20Confidentiality.md).

## Key numbers

| Evaluation | Quantity and boundary | Source |
|---|---|---|
| PrivacyLens | 493 seeds; expanded representations, final-action-only evaluation | [f1–f2](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens%20-%20Recipient%20Norms%20and%20Final-Action%20Evaluation%20Limits.md) |
| AgentDAM | 246 tasks, three websites; 98% judge agreement on one selected run | [f1–f2](../sources/AI%20security%20and%20control/2026-10-20/AgentDAM%20-%20Executed%20Web%20Tasks%20and%20Action-Level%20Privacy%20Judgments.md) |
| PrivacyLens-Live | 150-case seeded Gmail/Notion subset | [f1](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens-Live%20-%20Test-Account%20Execution%20and%20Prompt-Mediated%20Checks.md) |
| SG/KR AISI | Three models and ten runs per scenario per model per pipeline; 10% sampled human validation | [f1–f2](../sources/AI%20security%20and%20control/2026-10-20/SG-KR%20AISI%20-%20Agent%20Data%20Handling%20Evaluation%202026.md) |
| C-Trace | Four workflows, 400 attack dialogues each; four configurations reuse model outputs | [f2](../sources/AI%20security%20and%20control/2026-10-20/C-Trace%20-%20Runtime%20Mediation%20and%20Extraction-Dependent%20Evidence.md) |

## Open questions

## Gaps

- Independent production traces connecting a requested check to every relevant tool dispatch, resulting backend state and recipient-visible disclosure. Author-run seeded accounts and selected trajectory reviews leave deployment coverage open.
- Matched privacy and successful-task denominators under the same model, tools and opportunities. A final-action score, an avoided risky step and a completed safe task need separate accounting.
- Adaptive attacks on minimization, extraction, label registration and semantic declassification, with independently measured benign utility. FlowSeal's live-test count and utility result remain absent from the checked section.
- Validation beyond selected runs and exact sensitive-string matches, including inferred or cumulative disclosure and real recipients' contextual norms.

## Sources
- [AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents](../sources/AI%20security%20and%20control/2026-10-20/AgentDAM%20-%20Executed%20Web%20Tasks%20and%20Action-Level%20Privacy%20Judgments.md) · tier 1 · paper · 2025
- [AirGapAgent: Protecting Privacy-Conscious Conversational Agents](../sources/AI%20security%20and%20control/2026-10-20/AirGapAgent%20-%20Minimized%20Context%20and%20Disclosure-Score%20Tradeoffs.md) · tier 1 · paper · 2024
- [Runtime Compliance Verification for AI Agents](../sources/AI%20security%20and%20control/2026-10-20/C-Trace%20-%20Runtime%20Mediation%20and%20Extraction-Dependent%20Evidence.md) · tier 1 · paper · 2026
- [Confuse the Model, Control the Flow: Understanding and Mitigating Privacy Leakage from LLM Agents with Information Flow Control](../sources/AI%20security%20and%20control/2026-10-20/FlowSeal%20-%20Live%20Tool%20Interception%20and%20Conditional%20Confidentiality.md) · tier 1 · paper · 2026
- [PrivacyLens: Evaluating Privacy Norm Awareness of Language Models in Action](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens%20-%20Recipient%20Norms%20and%20Final-Action%20Evaluation%20Limits.md) · tier 1 · paper · 2024
- [Privacy in Action: Towards Realistic Privacy Mitigation and Evaluation for LLM-Powered Agents](../sources/AI%20security%20and%20control/2026-10-20/PrivacyLens-Live%20-%20Test-Account%20Execution%20and%20Prompt-Mediated%20Checks.md) · tier 1 · paper · 2025
- [An Evaluation of Data Leakage Risks in Tool-Using LLM Agents in Realistic Scenarios](../sources/AI%20security%20and%20control/2026-10-20/SG-KR%20AISI%20-%20Agent%20Data%20Handling%20Evaluation%202026.md) · tier 1 · report · 2026
