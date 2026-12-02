---
type: "source"
kind: "paper"
title: "PLCWorld: Benchmarking LLM-Generated PLC Programs in Closed-Loop Plant Simulation"
author: ["Kim, Yunji","Lee, Yunseok","Seo, Hyunwoo","Choi, Jaerim","Lee, Woojin"]
issued: "2026-10-02"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.02982"
arxiv: "2610.02982"
tier: 1
bib: "verified"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PLCWorld: task completion and safety violations are separate

**Provenance.** Read the October preprint's main study, limitations, scoring definitions and adaptation details. Found by forward searches from PLC generation studies; bib matched. Table 5 was visually checked on PDF p.8, rather than trusting flattened extraction. PLCWorld - Full text preserves the CC BY 4.0 preprint.

**Who is behind it.** Dongguk University and MOAI technologies authors. Four unnamed practitioners reviewed task specifications; industrial source programs are confidential, limiting inspection. Authors build and grade their own benchmark. The paper discloses generative-AI assistance with writing and minor code edits.

## Facts
- The benchmark contains "100 synthetic tasks and 473 registered task–condition pairs" (abstract, p.1), split between motion control and material handling. Original October 2026 benchmark, with synthetic conditions derived from industrial control relations rather than physical deployments. ^f1
- Task success and constraint violations can coexist: "A case may succeed despite a violation or fail without one." (§3.3, p.6). As of 2026-10; original scoring design. SR uses assigned cases, while SVR excludes cases that never entered plant execution. ^f2
- Direct GPT-5.5 pooled task success is 82.70% easy, 84.09% medium and 25.10% hard (§5.2, p.8). On hard material handling, Table 5 reports 27.87% task success and 32.24% observed safety violations; on hard motion control, 18.06% and 65.19%. The table labels the latter "SVR". Original October results; three independent one-shot generations per task, with each output tested over registered conditions. ^f3
- Four adapted verification workflows have mixed outcomes: for hard motion control the SemaPLC adaptation reports 12.50% success and 85.42% SVR, against matched direct generation at 22.92% and 70.83% (Table 5, p.8). Quote: "SemaPLC" (row label). Original October comparison; the frameworks were adapted to the environment and had different budgets. ^f4
- The common upstream acceptance check is "neither external native compilation nor a framework-specific verification result" (Appendix I, p.35). Original October definition; its Execution Gap must not be described as failure after a formal proof. ^f5

## Views
- Kim and coauthors argue that testing controller outputs against changing plant state reveals failures that code-only checks miss. They explicitly limit their metric to modeled constraints and evaluated conditions, rather than safety certification (§6/Ethics, p.10; Appendix A). ^v1

## Summary
PLCWorld connects a Structured Text runtime to simulated device/workpiece dynamics with sensor feedback. The benchmark tests required completion, event ordering, retained state, interlocks and prohibited actions. It reports task success and observed safety violations separately; missing/unusable programs fail SR and do not enter the SVR denominator.

The strongest model is not uniformly reliable across task groups. GPT-5.5 performs much better on easy than hard cases, while high success can coexist with unsafe simulated actions. The verification frameworks also show mixed results under the authors' adaptations, so the paper does not establish that adding a named workflow reliably improves plant-level safety.

Validation includes practitioner review, reference and alternative implementations, targeted counterexamples, specification/evaluator checks, and cross-runtime tests. The authors nevertheless identify residual runtime differences, confidential grounding materials, unmodeled hazards and untested executions. No physical equipment is controlled. Results concern this frozen benchmark and model/scaffold configurations, not error rates for installed Siemens, Rockwell, Schneider or Beckhoff products.

## Key numbers
- 100 tasks, 473 task-condition pairs (§3.3); 542 targeted counterexamples (abstract/validation).
- GPT-5.5 success 82.70% easy versus 25.10% hard (§5.2).
- GPT-5.5 hard-motion SVR 65.19%; hard-material SVR 32.24% (Table 5).

## Methods and limits
Simulation only; limited industrial source coverage; unequal framework budgets and adaptations. LLM4PLC omits human feedback; Agents4PLC is reconstructed; AutoPLC retrieval changes; SemaPLC uses an adapter (Appendix G.3). Group difficulty comparisons are not a causal experiment isolating dependency scope. No benchmark safety rate establishes physical-plant safety or download authority.
