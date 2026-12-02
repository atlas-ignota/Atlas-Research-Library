---
type: "source"
kind: "paper"
title: "Controller-Agnostic Runtime Safety Certificates for Tool-Using AI Agents via Data-Driven Robust Reachability"
author: ["Baheri, Ali","Wei, Peng"]
issued: 2026-10-12
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.16865v1"
doi: "10.48550/arXiv.2610.16865"
arxiv: "2610.16865"
original: "https://arxiv.org/html/2610.16865v1"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Controller-Agnostic Runtime Safety Certificates for Tool-Using AI Agents via Data-Driven Robust Reachability

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2610.16865v1.

## Who is behind it
RIT/GWU researchers evaluate their own constructed environments.

## Facts

- Safe halt is a prerequisite of the conditional certificate, not experimentally established for real deployed agents. Exact wording: "stopping is always possible" (§II-A, assumptions A2/A3). As of 2026-10-12, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f1
- Deterministic 1.5B Qwen2.5 always opens with forbidden chmod. Safe outcomes do not imply task completion. Seven controllers ran 150 episodes each (1, 050 total), reporting zero shielded unsafe outcomes. Exact wording: "never succeeds and always halts safely" (§V-B, Experiment 3, last paragraph). As of 2026-10-12, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors favor interface-level certificates (§VI). Analyst: conditional assurance, not verified shutdown; enforcement and safe stopping are prerequisites, not deployment outcomes. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The paper places a safety certificate at the interface between an agent and its environment, seeking a bound that does not depend on a particular controller. Its assurance rests on the chosen state abstraction, transition support and safe stopping behavior. The checked conditions are substantive assumptions rather than outcomes demonstrated for every deployment. The constructed environment also separates safe halting from completing the task: preventing a harmful action can leave the task unfinished. Statistical tests of history dependence can find evidence against an abstraction but cannot establish correctness over all reachable histories. Replacing a model preserves the claimed bound only while the certified interface and environment assumptions remain valid. The import checks these boundaries without independently verifying the proofs or reproducing the experiments.

## Key numbers

- Seven controller configurations ×150 episodes =1,050 sandbox episodes, with zero reported shielded unsafe outcomes (§V-B, Experiment 3). A deterministic model that always halts safely nevertheless never succeeds; safety and completion differ.

## Methods and limits
Ten-call sandbox horizon; 150 episodes/configuration. Sparse rows receive vacuous uncertainty; sampling budgets precede inspection (§III-A). Abstraction testing covers visited rows and limited history, not every reachable history. Model substitution preserves certification only with unchanged environment, interface, permissions, abstraction and harm definition (§VI).
