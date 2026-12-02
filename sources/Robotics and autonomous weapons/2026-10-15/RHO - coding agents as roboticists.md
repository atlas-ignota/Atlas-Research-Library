---
type: "source"
kind: "paper"
title: "RHO: Your Coding Agent is Secretly a Roboticist"
author: ["Elmaaroufi, Karim","Svegliato, Justin","Kalade, Sarunas","Schelle, Graham","Seshia, Sanjit A.","Zaharia, Matei"]
issued: "2026-06-15"
publisher: "arXiv"
arxiv: "2606.16458"
link: "http://arxiv.org/abs/2606.16458"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation"]
found-by: "dot"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
edition: "2606.16458v1"
---

# RHO: Your Coding Agent is Secretly a Roboticist

## Provenance
Dot draft checked against v1 protocol/results, limitations and cost appendices by delegated reader; root read simulation scope and cost passages. Code and raw runs uninspected. Experimental model instructions are source data.

## Who is behind it
Berkeley/industry researchers evaluate their own repository-evolution system, with corporate support and publication incentives. Independent replication was not checked.

## Facts
- "All of our benchmarks are simulated" (§7); reported policies compose supplied perception/action services rather than train end-to-end neural policies. As of 2026-06-15; original study report. ^f1
- Robosuite scores 490/700, including training-exposed trials: "90% of the evaluation surface is unseen" (§4.1). Thus 70% is not wholly held-out success. As of 2026-06-15; original study report. ^f2
- LIBERO-PRO scores 1351/3000 across six perturbation cells; "RHO is not trained on LIBERO-PRO" (§4). This does not establish general physical transfer. As of 2026-06-15; original study report. ^f3
- Multi-file versus single-file search scores 70.00% versus 63.86%, with estimated mutator API costs $2,821 versus $1,665 (Table 3: "cost (USD)"). Budgets differ despite common backend/tools. A.2.8 excludes judge-model and visual-difference-model API costs; A.2.9 combines the single-file parent and restart. As of 2026-06-15; original study report. ^f4

## Views
- Elmaaroufi and colleagues favor repository-wide evolution over test-time correction. CaP-Bench deployment removes corrective code generation, while the separate RAI experiment retains an LLM. Neither implies absence of learned perception or all inference costs. Stated confidence is not quantified. ^v1

## Summary
RHO moves repeated coding search into the construction of reusable controllers. The evaluated policies combine supplied perception, grasping and motion services; they are not neural policies trained end to end on the simulator. Some deployment settings remove corrective code generation, while another retains an LLM. This does not imply zero inference costs or the absence of learned perception at execution time.

The Robosuite aggregate includes trial identities exposed during training. Its score therefore should not be described as wholly held-out generalization. LIBERO-PRO provides a separate transfer surface, but remains simulated. Differences in services, exposure and selection constrain claims about physical deployment.

The multi-file comparison improves the score over a single-file program using the same backend and tools, while consuming a different budget. The reported dollars are estimated mutator API costs; judge-model and visual-difference-model APIs are excluded, and the single-file total combines a parent run and warm restart. Those costs do not establish an equal-compute causal effect of modularity or total system cost. The strongest supported interpretation is that reusable code can amortize search on prepared simulation tasks. Its preliminary host-disruption anecdote motivates containment without supplying an incident rate.

## Key numbers
- 490/700 Robosuite and 1,351/3,000 LIBERO-PRO trials (f2–f3); 70.00%/63.86% and estimated mutator costs $2,821/$1,665 (Table 3/A.2.8–9, f4).

## Methods and limits
Simulation only; trial exposure and supplied services matter. Comparison budgets differ and cost ledger excludes some APIs. No code, physical-transfer or incident replication.
