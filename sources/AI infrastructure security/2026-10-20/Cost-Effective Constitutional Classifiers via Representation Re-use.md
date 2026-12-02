---
type: "source"
kind: "report"
title: "Cost-Effective Constitutional Classifiers via Representation Re-use"
author: ["Cunningham, Hoagy","Peng, Alwin","Wei, Jerry","Ong, Euan","Roger, Fabien","Petrini, Linda","Wagner, Misha","Mikulik, Vladimir","Sharma, Mrinank"]
publisher: "Anthropic Alignment Science Blog"
link: "https://alignment.anthropic.com/2025/cheap-monitors/"
original: "https://alignment.anthropic.com/2025/cheap-monitors/"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cost-Effective Constitutional Classifiers via Representation Re-use

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Cost-Effective Constitutional Classifiers via Representation Re-use.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://alignment.anthropic.com/2025/cheap-monitors/); this is a source reading, without experimental replication.

## Who is behind it

Anthropic's authors evaluate their own methods and models; vendor evidence, not independent replication.

## Facts

- The evaluated classifiers do not inspect generated completions before making classification decisions. Exact excerpt: "only look at the prompt" (Methods, opening). As of accessed 2026-10-20; undated article in 2025 URL. original methods description ^f1
- Cost overhead values depend on undisclosed architectural details and are heuristic assumptions, not measured production costs. Exact excerpt: "illustrative only" (Costs, Table 1 caption). As of accessed 2026-10-20; undated article in 2025 URL. original costing assumption ^f2

## Views

- Anthropic argues representation re-use can make monitoring cheaper; it calls for adaptive adversarial red-teaming before real-world deployment. ^v1

## Summary

Anthropic compares small standalone classifiers, linear probes and partial fine-tuning that re-use policy-model representations. Retraining one final layer approaches a much larger standalone classifier's fixed-set discrimination; two-stage pipelines are claimed to save over tenfold compute without substantial fixed-set regression. Costs are illustrative because architecture is commercially confidential, and two-stage traffic costing assumes harmful traffic is negligible (Costs). Evaluation uses held-out harmful inputs and benign single-turn WildChat plus OR-bench Hard; log-AUROC spans FPR 0.1–10% (Evaluation Metrics). The models classify prompts, not completions. Authors did not test adaptive attacks directed at the proposed methods and warn that first-stage filters can create new failures.

## Methods and limits

Main Methods, Costs, Evaluation Data/Metrics, Results, Limitations and Conclusion; appendix prompt excluded from research note; no images/replication.

Vendor self-evaluation; nonadaptive fixed-set results; heuristic costs; no production operating-point validation. No explicit date or license in inspected page.

## Import checks and corrections

- Omit issued unless root verifies publisher index date. No DOI/arXiv stated. No restrictive copyright notice found.

## Source and versions

- https://alignment.anthropic.com/2025/cheap-monitors/
