---
type: "source"
kind: "paper"
title: "Sequential Data Poisoning in LLM Post-Training"
author: ["Sanderson, Jack", "Wang, Yihan", "Lu, Xiaoqian", "Kamath, Gautam", "Lu, Yiwei"]
issued: 2026-06-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.04929"
arxiv: "2606.04929"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Backdoors, data poisoning and secret loyalties","Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Sequential Data Poisoning in LLM Post-Training

## Provenance

Imported from `dot escher 2026-10-14/Sequential Data Poisoning in LLM Post-Training.md`. Two quoted fact blocks were checked against [arXiv v1, submitted 2026-06-03](https://arxiv.org/html/2606.04929v1). The importer read the cited passages.

## Who is behind it

The authors acknowledge NSERC, CIFAR, an Ontario award and resources associated with Vector Institute sponsors. They assess their own experiments; the preprint was not independently replicated by the importer.

## Facts

- Evaluation uses "250 test examples", or 100 per two-trigger condition (Appendix D.2). As of 2026-06-03 v1; original controlled-study sample sizes. ^f1

- SFT contamination percentages use "refusal examples" (§4): 4,500 of the 24,500 SFT records; preference percentages instead use pairs. As of v1; original definitions. Equal percentage sums therefore do not imply equal contaminated-record counts. ^f2

## Views

Sanderson and colleagues argue that isolated-stage tests can understate interacting contamination risks. The empirical patterns depend on pipeline and model; an intermediate clean DPO stage suppresses a prior-stage effect in one three-stage configuration. The paper is not a universal theorem or evidence that production admission controls were bypassed. ^v1

## Summary

The paper studies contamination across sequential language-model post-training stages rather than treating each stage as an isolated trust boundary. Its controlled experiments use supervised fine-tuning followed by direct preference optimization or reward-model-based policy optimization. In the tested settings, effects can be suppressed by a clean later stage and strengthened when contamination also occurs later. The pattern varies with the pipeline and model, so a favorable single-stage test does not settle the behavior of the final artifact.

The reported attack success endpoint is compliance on held-out test examples, supplemented by reward-score comparisons. Appendix D.2 specifies 250 examples for the ordinary condition and 100 for each two-trigger condition. These samples measure the selected experimental behaviors; they are not a direct estimate of real-world harmful capability, prevalence or attacker access. The importer did not reproduce training or inspect raw annotations.

Budget interpretation also requires care. SFT percentages use the refusal subset rather than the entire SFT dataset, while preference-stage percentages use example pairs. Summing those percentages is therefore not an equal-record or equal-cost comparison. Section 5.3 further reports a configuration where clean intermediate preference optimization suppresses a prior effect before the next stage. The useful implication is to track dataset lineage and evaluate the final composed pipeline, retaining denominators and adverse or mitigating configurations. The study does not establish that these scenarios passed a production lab’s admission controls.

## Key numbers

- 250 ordinary test examples, or 100 per two-trigger condition (Appendix D.2; Fact 1).
- 4,500 refusal records within 24,500 SFT records; preference-stage denominators are pairs (§4; Fact 2).

## Methods and limits

- Controlled small-model training and evaluation; source-dependent compliance judgments and reward scores. No importer rerun.
- SFT/DPO full fine-tuning and PPO adapters are experiment choices, not production deployment evidence. Stage access and admission-control effectiveness were not established.

## Source check

- The prescribed bibliography helper failed: HTTP 503 from export.arxiv.org. Identity and submission dates were checked on the original arXiv abstract page, but bib remains pending and the retraction check is unknown.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
