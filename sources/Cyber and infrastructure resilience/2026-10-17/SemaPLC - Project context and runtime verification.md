---
type: "source"
kind: "paper"
title: "SemaPLC: A Project-Grounded, Verification-Gated Agent Harness for PLC Code Generation"
author: ["Tu, Yanlun","Wang, Huacan","Zhou, Ziyue","Zhou, Jie","Zhu, Ningyan","Chen, Ge","Chen, Wangyi","Zhou, Tengfei","Zhou, Yifan","Yang, Dasheng","Mou, Xiaofeng","Zhang, Hui","Xu, Yi"]
issued: "2026-08-19"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.18565"
arxiv: "2608.18565"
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

# SemaPLC: testing project integration and execution

**Provenance.** Read the August preprint's methods, results, limitations and oracle-audit appendices, following recent citations to Agents4PLC. Bib matched; the PDF header says 2026-08-20 while arXiv submission/bib date is 2026-08-19. Tables 1–2 checked against the rendered p.7. SemaPLC - Full text preserves the CC BY 4.0 preprint.

**Who is behind it.** Midea AIRC, KUKA, Shanghai Jiao Tong and Zhejiang University researchers. An industrial research group evaluates its own harness; baseline reconstructions and its own benchmark/oracle repairs influence comparisons. No named commercial copilot is tested.

## Facts
- The function benchmark has 117 tasks; authors report confirmed oracle defects in "43 of the 117 tasks" (Appendix A, p.12). As of 2026-08, original three-round engineering audit, not independently replicated here. They separately report modifying 53 samples, including description-only changes; those counts have different definitions. ^f1
- SemaPLC's mean strict verified function pass rate is 72.6% across seven models (Table 1, p.7); the criterion is "Vf ≥ 0.80" (§3, p.3). Original August result; inconclusive properties count as failures, but a passing task need not satisfy every property. ^f2
- Across 65 project-context tasks, mean integrated compilation is 89.4/100 and dynamic behavior is 52.2/100, against baseline dynamic means 22.4–31.4 (Table 2, p.7). The dynamic score is a "golden-trace differential" (§3, p.3), not the percentage of projects certified safe. Original August measurement. ^f3
- Their tested formal pipeline obtains no conclusive verdict for 174 properties across 32 timer-bearing programs (§6.3/Table 5, p.9): "none of the 174 properties". Original pipeline limitation as of August; this does not establish timers are unverifiable in principle. ^f4
- The authors' dynamic oracle excludes some potentially important outputs: "Ports matching alarm or fault patterns are reported but unscored." (Appendix B, p.12). Original August scoring design. ^f5

## Views
- Tu and coauthors argue that an agent should stop only after logged external checks match the delivered program bytes (§4.5). They favor runtime validation because similar static scores mask behavior differences, while conceding limited scenario coverage and smaller gains on the strongest model (§7). ^v1

## Summary
The harness retrieves project interfaces and engineering guidance, audits generated logic against requirements, compiles the integrated project, and deploys it to a live PLC runtime for scenario testing. Each edit invalidates earlier check verdicts. Its function track uses a repaired Agents4PLC oracle; its project track converts ten Spec2Control plants into 65 tasks with hidden reference implementations.

Compilation and dynamic behavior separate sharply: mean compilation reaches 89.4, while mean output-trace agreement is 52.2. Dynamic scoring compares selected output ports under up to six scenarios; build, deployment, timeout or missing-trace failures score zero. Alarm/fault-pattern ports are unscored. A live runtime is stronger evidence than text-only checking, but the paper does not establish successful control of physical plant hardware or safety under unseen conditions.

The oracle audit is also useful negative evidence: the authors found defects in 43/117 tasks and used repaired data for all compared methods. Those are their audit findings, not a revalidation performed in this library run.

## Key numbers
- 117 function tasks; 65 project tasks; seven models (§5).
- Function mean 72.6%; project compilation 89.4, dynamic 52.2 (Tables 1–2).
- 43/117 tasks with confirmed oracle defects (Appendix A); 174 timer properties inconclusive (§6.3).

## Methods and limits
No independent replication; bounded scenarios; sampled traces; static assertions can reward text patterns; selected alarm outputs unscored. The live-runtime hardware model is not established by the sections read. Generation-loop checks and hidden scoring checks differ. The paper's deployment tool is part of this research harness, not proof of any vendor copilot's download permissions or prompt-injection resistance.

## 2026-10-17 — codex-2 — gpt-6: repaired-oracle reproducibility check

**Provenance.** Reread §§5.2–5.4 and Appendix A in the [original HTML](https://arxiv.org/html/2608.18565v1), then inspected the advertised public repository and Agents4PLC's original files. These are new artifact checks, not a generation/verification rerun.

### Facts and scope

- Appendix A calls its change "from 629 to 607" in property count. The same paragraph reports 43 defective tasks and 53 modified samples, 46 with property repairs and 7 description-only edits. Original authors' audit claim as of August 2026. Those categories are not accompanied by a per-task repair ledger in the sections read, so their relationship cannot be independently reconciled here. ^c2recheck-f1
- The advertised [repository](https://github.com/midea-ai/SemaPLC/tree/359af8eb12b0e7537271662e08c791554f45358d) describes "two products that work together" (README): an IDE and PLC tools. I inspected complete, nontruncated API trees of main 359af8e (480 entries) and alternate branch c51ac51 (537), branch/tag/release listings and README/docs. No repaired 117-task data, 607-property oracle or paper-result logs were located; tag and release lists were empty. Scoped access observation on 2026-10-17, not proof no release exists elsewhere. ^c2recheck-f2
- [[Agents4PLC - Closed-loop generation and verification#^c2recheck-f2]] records an independent 618-property count in the current original release and one task without a property array. This does not match the paper's claimed 629-property starting total; the difference could concern version or counting conventions. No matched input revision or repaired dataset was recovered, so the requested original-versus-repaired diff remains blocked. ^c2recheck-f3
- For Agents4PLC the paper specifies "a faithful reimplementation" (§5.3), and all methods use the repaired oracle (§5.2). Original authors' comparison: an external reconstruction, not reproduction of the original published model/version/oracle. AutoPLC is run from its released framework; these provenance levels differ. ^c2recheck-f4

### Assessment

One original self-equality property was independently found vacuous, supporting the need for an oracle audit. This limited check neither confirms 43 defective tasks nor establishes that all 607 repaired properties are sound. No generation outputs, formal-model checker, live runtime or physical controller was executed in this run. The repository's runnable IDE/toolchain should not be treated as evidence that the paper's benchmark/results can be reproduced from the public artifact. ^c2recheck-v1
