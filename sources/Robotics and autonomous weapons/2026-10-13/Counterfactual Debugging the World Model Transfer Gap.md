---
type: "source"
kind: "paper"
title: "Counterfactual Debugging the World Model Transfer Gap"
author: ["Li, Mingxuan","Lee, Kai-Zhan","Dennis, Michael","Bareinboim, Elias"]
issued: "2026-05"
publisher: "Columbia CausalAI Laboratory; NeurIPS 2026 forthcoming"
link: "https://mingxuan.me/assets/papers/ctf_debugging.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Counterfactual Debugging the World Model Transfer Gap

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://mingxuan.me/assets/papers/ctf_debugging.pdf). Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Columbia/DeepMind paper; methods/results and limitations read. Author reports NeurIPS acceptance. Public, corporate, foundation and MATS funding. Authors evaluate their own algorithm.

## Facts

- Experiments use a Sim-to-sim protocol, not deployed robots. §4, p6. Exact excerpt checked: "Sim-to-sim protocol" (§4, PDF p6, lines370–375). [Read passage](https://mingxuan.me/assets/papers/ctf_debugging.pdf). As of 2026-05; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Repetitions keep environment seeds held fixed; ten seeds vary coalition sampling. §4, p6. Exact excerpt checked: "environment seeds held fixed" (§4, PDF p6, lines364–369). [Read passage](https://mingxuan.me/assets/papers/ctf_debugging.pdf). As of 2026-05; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Li and colleagues propose causal attribution to distinguish consequential world-model errors from irrelevant discrepancies. Promising diagnostic construction; evidence does not establish real-robot safety or automatic model repair. ^v1

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Recursive Shapley attribution recovers the full designed transfer gap with fewer rollouts than flat attribution and adapted SHAP/LIME. Million-step scaling extends a simple repeated trajectory, not a million-step open-world task.

Experiments use a Sim-to-sim protocol, not deployed robots. §4, p6. 
Repetitions keep environment seeds held fixed; ten seeds vary coalition sampling. §4, p6. 
Million-step demonstration uses a hand-crafted policy and 1–5 planted reward errors. §4.3, p8.

Li and colleagues propose causal attribution to distinguish consequential world-model errors from irrelevant discrepancies. Promising diagnostic construction; evidence does not establish real-robot safety or automatic model repair.

Counterfactual simulation needs queryable dynamics and state restoration. Guarantees assume Markov causal structure, sparse causal steps, bounded interactions and sign consistency; helping and harmful errors can cancel within pruned blocks. Learned latent world models and online intervention remain future work. Repeated sampling seeds do not measure environmental generalization.

Columbia/DeepMind paper; methods/results and limitations read. Author reports NeurIPS acceptance. Public, corporate, foundation and MATS funding. Authors evaluate their own algorithm.

## Key numbers

- Experiments use a Sim-to-sim protocol, not deployed robots. §4, p6. (Checked f1; §4, PDF p6, lines370–375.)
- Repetitions keep environment seeds held fixed; ten seeds vary coalition sampling. §4, p6. (Checked f2; §4, PDF p6, lines364–369.)

## Methods and limits

Counterfactual simulation needs queryable dynamics and state restoration. Guarantees assume Markov causal structure, sparse causal steps, bounded interactions and sign consistency; helping and harmful errors can cancel within pruned blocks. Learned latent world models and online intervention remain future work. Repeated sampling seeds do not measure environmental generalization.

Importer scope: Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** Million-step demonstration uses a hand-crafted policy and 1–5 planted reward errors. §4.3, p8. ^f3

## Source check

Two sampled Facts only; no independent replication.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://mingxuan.me/assets/papers/ctf_debugging.pdf](https://mingxuan.me/assets/papers/ctf_debugging.pdf). The library does not contain a new complete reproduction from this pass.
