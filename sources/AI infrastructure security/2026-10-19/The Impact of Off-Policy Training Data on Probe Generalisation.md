---
type: source
kind: paper
title: "The Impact of Off-Policy Training Data on Probe Generalisation"
author: ["Kirch, Nathalie", "Dower, Samuel", "Skapars, Adrians", "Lubana, Ekdeep Singh", "Krasheninnikov, Dmitrii"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: ACL 2026"
link: "https://aclanthology.org/2026.findings-acl.1139/"
doi: "10.18653/v1/2026.findings-acl.1139"
arxiv: "2511.17408"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Impact of Off-Policy Training Data on Probe Generalisation

**Provenance.** Primary LASR-linked generalization study. Parallel reader read arXiv v4 (April 19, 2026); parent also fetched the published ACL PDF and checked its byline, evaluation rule, core results and conclusion. Bibliography helper verified the ACL DOI. Its returned author order differs from the published byline, so `author` follows the PDF; Yannakoudakis appears on the earlier preprint byline, not the published PDF read here. The preprint and ACL edition are versions of one work.

**Who is behind it.** Published byline lists King's/Imperial, LASR Labs, Manchester, Goodfire and Cambridge affiliations. Three lead authors share contribution credit. This is an empirical monitor-training study, not a developer deployment report.

## Facts

- The study compares linear/attention probes across eight behaviors and several open models (Abstract; §4). Natural tests are unavailable for two behaviors: "we use on-policy incentivised data as a proxy" for deception and sandbagging (§4.3, published p. 22676). Original 2026 study; no measured natural-deception test performance. ^f1
- For same-domain natural behavior tests on Llama-3.2-3B-Instruct, mean AUROC is .946 ± .015 SEM for attention probes and .903 ± .019 for linear probes (§5.1, published p. 22678; "0.903 (±0.019 SEM)"). These averages concern behaviors with natural tests and must not be described as deception-only accuracy. Original results. ^f2
- Across Llama-3.2-3B-Instruct, Ministral-8B-Instruct-2410 and Gemma-3-27B-it, degradation under off-policy training on incentivized tests correlates with degradation on natural tests at Pearson r=.793 (Figure 4, published p. 22679; "R=0.793"). The figure excludes deception and sandbagging, for which natural labels are unavailable. Original proxy-validation correlation. ^f3

## Views

- The authors predict deception/sandbagging probes may fail in real monitoring (§7), reasoning from the proxy correlation and failures under intent-related distribution shifts. This is a prediction about natural deception, not a measured field failure. They also argue domain shift can be worse than switching from on-policy to off-policy generation. ^v1

## Summary

The paper separates how probe examples are generated from what domain they describe. Natural model completions, incentivized completions, explicitly prompted behavior and text written by a different model can encode different internal processes even when surface output looks similar. Consequently, good off-policy classification can fail to transfer to the target model's own behavior.

For deception and sandbagging the crucial natural test set does not exist in this experiment. The authors therefore measure transfer to incentivized instances and validate that proxy on other behaviors where natural examples are available. This supports a warning about transfer, with a clear inferential gap. The results do not directly demonstrate that a current frontier production deception detector misses a measured fraction of natural incidents.

Most quantitative evidence is from smaller open models. Attention improves average natural-test performance, but does not remove all generation-strategy and domain effects. The study supplies neither a pre-deployment audit report nor operational recall/FPR on deployed deception traffic.

## Key numbers

- Natural-behavior Llama averages: attention .946 ± .015 versus linear .903 ± .019 AUROC/SEM (f2).
- Proxy/natural degradation correlation r=.793 on non-deception behaviors (f3).

## Methods and limits

Controlled generation strategies and domains; multiple model/architecture checks; AUC rather than a production operating point. Do not transfer averages over other behaviors to deception or equate proxy failures with naturally occurring deception rates.
