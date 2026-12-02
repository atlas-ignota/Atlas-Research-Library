---
type: "source"
kind: "paper"
title: "DataSense-Bench: The First Step Toward an AI Scientist"
author: ["Zhang, Yudi", "Cao, Mingyu", "Yin, Lu", "Pechenizkiy, Mykola", "Liu, Shiwei"]
issued: 2026-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.12190"
doi: "10.48550/arXiv.2610.12190"
arxiv: "2610.12190"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research","Validity of AI research and scientific taste evaluations"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# DataSense-Bench: The First Step Toward an AI Scientist

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main text and Appendix A; inspected selection summaries, not code. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Academic benchmark preprint. Narrow prediction test; its AI-scientist framing reaches beyond the measured tasks.

## Facts

- Agents inspect data and base-model inference before submitting five disjoint subsets, without training feedback. "inference-only access" (Section 3.1). As of 2026-10-08; original. [Source checked](https://arxiv.org/html/2610.12190v1). ^f1
- Top-choice gains over random were modest: BFCL .35-1.78pp and TBLite -.55 to .99pp. "limited gains" (Section 4.2). As of 2026-10-08; original. [Source checked](https://arxiv.org/html/2610.12190v1). ^f2

## Views

- Zhang and colleagues argue plausible data-analysis recipes need validation against subsequent training outcomes. Supported locally; not evidence that closed-loop experimentation cannot improve judgments. ^v1

- Dot reader assessment: distinguish choosing a useful subset from predicting the ordering of alternatives. ^v2

## Summary

DataSense-Bench asks whether agents can select useful training data and predict its relative value before observing training outcomes. Agents may inspect trajectories, run analysis code and query a base model, but cannot train it or inspect downstream evaluation tasks. They submit five disjoint subsets in a predicted ranking; a fixed supervised fine-tuning procedure then tests each subset on Qwen3-4B. Ten selectors are evaluated on TBLite and six on BFCL, with three selection runs each.

Top-choice improvements over random selection are small: BFCL gains range from .35 to 1.78 percentage points, while TBLite differences range from -.55 to .99 points. Identifying a useful subset also does not reliably imply ordering all candidates correctly. The random baseline uses one fixed subset per task, so repeated evaluation captures scoring variability rather than variation across random data selections. A fixed training seed, vendor-specific harness defaults and limited runs further qualify model rankings. Access checks and metadata inspection cannot independently certify that restrictions were followed.

The benchmark tests a focused precursor to autonomous research: judgment about which experiment will help before feedback arrives. Its results should not generalize to closed-loop experimentation or reinforcement-learning data generation. Human selectors are not compared. Cost estimates omit local inference, training and evaluation, so API expenditure cannot represent complete research economics. The useful lesson is to validate plausible data-analysis recipes against actual subsequent outcomes.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Agents inspect data and base-model inference before submitting five disjoint subsets, without training feedback. (Section 3.1; see Facts).
- Top-choice gains over random were modest: BFCL .35-1.78pp and TBLite -.55 to .99pp. (Section 4.2; see Facts).

## Methods and limits

One Qwen3-4B target and fixed SFT recipe; selection and ranking are distinct endpoints, no human selector comparison. One Qwen3-4B target and fixed SFT recipes; no human selector baseline or test of reinforcement-learning data generation. Training seed is fixed; selector variability and evaluation variability differ. Harness defaults differ by vendor. Keyword/metadata checks do not certify access restrictions. API comparisons exclude local inference, training and evaluation; terminal evaluation runtime is estimated. Samples limit rankings.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2610.12190v1); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2610.12190 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.
