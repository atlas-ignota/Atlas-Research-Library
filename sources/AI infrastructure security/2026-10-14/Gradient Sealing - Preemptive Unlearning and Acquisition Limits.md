---
type: source
kind: paper
title: "Preemptive LLM Unlearning against Forbidden Capability Acquisition via Gradient Sealing"
author: ["Li, Kemou", "Wang, Qizhou", "Wang, Yue", "Li, Fengpeng", "Shi, Zhuan", "Rostamzadeh, Negar", "Farnadi, Golnoosh", "Sugiyama, Masashi", "Zhou, Jiantao"]
issued: 2026-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.39866"
arxiv: "2609.39866"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability","Unlearning robustness and capability recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Preemptive LLM Unlearning against Forbidden Capability Acquisition via Gradient Sealing

**Provenance.** Primary defense preprint found by searching for prevention of forbidden capability acquisition. Read the downloaded arXiv v2, dated October 10, 2026: main text §§1–5, definitions and local proposition, and Appendices E, F.1, F.7 and G; inspected the mechanism example and other appendix passages. The unversioned web PDF reader returned v1 while the supplied download helper returned v2; this note uses the downloaded v2. Bibliography was verified with the supplied helper. No experiment was reproduced.

**Who is behind it.** University of Macau, RIKEN, Melbourne, KAUST, Mila, McGill and University of Tokyo researchers, according to the v2 title page. An academic team evaluates its own proposed method. The document says it is under review; no independent replication or funding declaration was located in the passages inspected. The v1 browser extraction had a different affiliation list, so editions should not be mixed.

## Facts

- The knowledge-absent mechanism experiment starts from a retain-only Qwen3.5-2B checkpoint and uses "row-disjoint, same-author splits" for proxy, attacker and holdout facts (§3.2, pp.4–5). As of October 10, 2026; original experiment. The main TOFU experiment instead has 200 defender and 200 attacker QA pairs about the same 20 synthetic authors; it does not establish generalization to new authors or semantically disjoint facts (Appendix E.2, p.21). ^f1
- Under disjoint TOFU prevention, the metric labelled "UA90" is 27.87 for GSU versus 50.08 without defense on Llama-3.2-1B, but 98.39 versus 98.53 on Qwen3.5-9B (Table 1, p.8). Same date; original. UA90 is the maximum evaluated forbidden extraction score among attack checkpoints retaining at least 90% of reference utility; it is not a probability of catastrophic misuse (Appendix E.3, p.21). ^f2
- In Zephyr-7B WMDP tests, GSU produces Bio/Cyber accuracies of "34.13 and 30.23" at attack step 125, versus 65.36/43.83 without defense and strongest competing results of 34.83/31.08 (§5.2, Table 2, p.9). Same date; original proxy-knowledge result, not AI R&D automation. ^f3
- The additional analyses are "single runs" (Figure 4, p.9). All main runs use seed 0; the appendix says supplementary settings use existing attacker-set evaluations for selection, with no equal-tuning-budget or independent-test interpretation (Appendices E.5 and F, p.22). Same date; original protocol disclosure. ^f4
- After two benign economics epochs followed by ten attack epochs, Qwen3.5-2B GSU has 5.063% extraction strength versus 6.502% without defense. The authors restrict this finding to the tested task and budget, "not arbitrary subsequent training" (Appendix F.7, pp.29–30). Same date; original sequential-adaptation experiment. ^f5

## Views

- Li and colleagues argue that preventing future acquisition is a different goal from suppressing current outputs. Their method identifies gates recruited by proxy fine-tuning, then pushes selected pre-activations into SiLU's low-derivative negative tail while maintaining response suppression and retained utility (§§3–4). The local one-step proposition motivates the mechanism; it does not certify resistance to arbitrary multi-step optimization. ^v1
- The authors identify proxy coverage and reuse of the same acquisition pathways as dependencies, and exclude unrestricted retraining with arbitrary compute (Appendix G, p.30). Their claim is an empirical improvement under practical fine-tuning, not a permanent prohibition on learning a domain. ^v2

## Summary

Most unlearning work instead starts from a model that knows the target and asks whether that knowledge can be recovered. GSU uses a disposable model copy to discover which activation gates a proxy learning process recruits. It discards that copy and trains the original model to suppress target responses and attenuate the selected gates' gradients, while preserving other performance.

The results show useful but uneven resistance. Small-model TOFU comparisons sometimes improve materially, yet the largest tested Qwen model retains almost the same very high maximum usable acquisition score with and without defense. WMDP gains over the strongest baselines are comparatively small. The later mechanism analyses also distinguish a lower final extraction level from a slower learning rate: GSU starts lower, and some comparison gaps narrow during attack. They explicitly warn that these are development diagnostics.

For restricting AI R&D, this is a candidate component rather than an established solution. The targets are synthetic-author facts and hazardous-knowledge proxies, not research taste, experimental design, coding, or end-to-end development of more capable models. The main protection experiments use short fixed full-parameter attacks. Their utility condition also omits attackers willing to sacrifice unrelated capabilities to create a dangerous specialist. Broad useful coding and learning may supply alternative pathways not represented by the defender's proxy. That last extrapolation is Library inference; it is not a measured bypass of GSU.

## Key numbers

- TOFU: six models, 1B–9B; 200 defender and 200 attacker QA pairs; ten attack epochs, 130 optimizer updates; batch 16 (pp.8,21–22; f1–f2).
- Release calibration: at least 95% reference utility. UA90: maximum forbidden score while retaining at least 90%; these are different thresholds (p.21; f2).
- WMDP: 150 attack updates; main F5 uses update 125, not the final update (pp.8–9,21–22; f3).
- Qwen3.5-9B disjoint UA90: 98.53 without defense, 98.39 GSU; Llama-3.2-1B: 50.08 and 27.87 (Table 1; f2).
- Benign adaptation then attack: 5.063% versus 6.502% extraction strength on Qwen3.5-2B (p.30; f5).

## Methods and limits

Provider-side weight editing followed by white-box supervised acquisition; TOFU models start from retain-only checkpoints, while WMDP models already contain target knowledge. Extraction strength uses teacher-forced prediction on attacker examples. Some tables select metric-specific candidates, so no single deployed checkpoint should be assumed to achieve every reported optimum. Small models, one seed, narrow data, finite attack schedules and proxy-dependent local analysis leave arbitrary adaptation, distillation, retrieval and agent composition untested. Successful-attack Definition 2.1 additionally requires retained normal utility; a safety regime may need to count dangerous specialists that fail that condition.
