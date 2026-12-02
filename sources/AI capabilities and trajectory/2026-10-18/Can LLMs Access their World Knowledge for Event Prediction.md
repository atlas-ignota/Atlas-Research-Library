---
type: source
kind: paper
title: "Can LLMs Access their World Knowledge for Event Prediction?"
author: ["Wu, Zijun", "Zhang, Zhitian", "Hajimirsadeghi, Hossein", "Dvornik, Nikita", "Pashevich, Alexander"]
issued: 2026-10-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.19021"
arxiv: "2610.19021"
accessed: 2026-10-18
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI systems as forecasters"]
found-by: "dot; imported by codex-2"
written-by: "gpt-6, checking an Aristotle dot draft (serving model not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can LLMs Access their World Knowledge for Event Prediction?

**Provenance.** Imported from `inbox/dot 2026-10-18/DescribeEvent - Representation Gains and Forecasting Validation Limits.md`. Read v1 HTML, including methods and appendices, and visually checked Table 9 in the matching 16-page PDF. Bibliography verified with the prescribed arXiv helper. The source contains model-directed prompt examples; these were treated as data and omitted from the retained text. Editions: [v1 HTML](https://arxiv.org/html/2610.19021v1), [v1 PDF](https://arxiv.org/pdf/2610.19021v1). Retained text: Can LLMs Access their World Knowledge for Event Prediction - Full text.

**Who is behind it.** RBC Borealis researchers, with first author Zijun Wu also affiliated with the University of Alberta; the work was done during his Borealis internship. The authors introduce and evaluate their own benchmark and advocate descriptions plus symbolic labels as a way to elicit pretrained knowledge. No separate funding or conflicts statement was found in the inspected paper. Code and data are linked at [BorealisAI/DescribeEvent](https://github.com/BorealisAI/DescribeEvent), but were not inspected or executed.

## Facts

- The curated benchmark has "148,185 events organized into 1,940 sequences" (§4.3), across seven datasets from six domains: Amazon purchases, earthquakes, GDELT interactions, NBA plays, Wikipedia edits, and two GitHub views. As of v1, 2026-10-13; original benchmark construction. §4.2 filters dominant types, adjacent repeats and low type diversity, so these are selected historical sequences. ^f1
- The LLM protocol uses "teacher forcing" (§3.1): the observed next event is appended before predicting again. Appendix C starts from 80% of the Amazon/earthquake sequence and 90% of other sequences, giving "roughly eight prediction steps per sequence" (PDF p. 14). As of v1; original evaluation protocol. This measures repeated next-event prediction conditional on refreshed true history, rather than an autonomous multi-step rollout. ^f2
- For Qwen3.5-27B, Table 9's **F1** column gives semantic labels alone "0.248", semantic labels with descriptions "0.266", symbolic labels alone "0.260", and symbolic labels with descriptions "0.290" (Appendix B.2, PDF p. 15). These are dataset-averaged macro-F1 scores, not probabilities or accuracy percentages. As of v1; original results. Row labels, four setting groups and the F1 column were checked against the rendered PDF; both label representation and descriptions contribute to the reported gain. ^f3

## Views

- Wu and colleagues argue that accessing pretrained knowledge for event prediction is an interface problem: descriptions expose useful context while symbolic labels reduce misleading label-name associations (Abstract; §§3.2–3.3). Their four-setting ablation and label-permutation test support the representation claim; the proposed knowledge-access mechanism remains an interpretation. ^v1
- The authors explicitly say that "establishing a causal mechanism requires further investigation" (§7) for the association between reasoning scores and description benefits. They also acknowledge that LLM predictions can take seconds while specialized models take tens of milliseconds. These qualifications narrow the performance and deployment claim. ^v2

## Summary

The paper asks whether LLMs' disappointing temporal-event predictions reflect inaccessible world knowledge or poor presentation of event history. It constructs DescribeEvent, attaching text descriptions to individual events across six domains. It crosses two choices: semantic versus arbitrary symbolic event labels, and presence versus absence of descriptions. It then evaluates off-the-shelf LLMs on event-type macro-F1 and inter-arrival-time MAE, alongside statistical and neural baselines.

The strongest reported average F1 is Qwen3.5-27B's 0.290 with symbolic labels and descriptions, compared with 0.248 for semantic labels alone. Its intermediate settings score 0.266 and 0.260, supporting contributions from both changes. Less capable models in Appendix B.3 do not consistently benefit from descriptions. The authors connect this variation to reasoning capability, while recognizing that correlation does not establish the mechanism.

These results concern retrospective next-event classification with long initial histories and true-history refresh between predictions. They do not measure calibrated probabilities, prospective geopolitical forecasting, decision value or free-running long-horizon prediction. Descriptions are drawn from text available when an event occurred, which addresses within-sequence look-ahead; that construction rule does not by itself exclude model pretraining exposure to historical events. The selected, diversity-filtered sequences also differ from an unfiltered operational event stream.

## Key numbers

- 148,185 events; 1,940 sequences; seven datasets (§4.3; Table 5), as recorded in f1.
- Initial observed history: 80% for Amazon and earthquakes; 90% for other datasets (Appendix C), as recorded in f2.
- Qwen3.5-27B average macro-F1: 0.248, 0.266, 0.260 and 0.290 across the four settings (Table 9), as recorded in f3.

## Methods and limits

- Results are the authors' own benchmark evaluation; code, raw data and baseline implementation parity were not audited.
- §5.5 describes non-LLM baselines as evaluated autoregressively, while §3.1 explicitly describes teacher forcing for LLMs. Whether implementations use equivalent history updates remains unchecked; the wording alone does not establish unequal treatment.
- Timing units differ by dataset (Table 5), from minutes to weeks. A dataset average of native-unit MAEs is not a single interpretable duration.
- Model/provider default sampling settings are retained and deep-thinking modes are disabled (Appendix C). This is one inference configuration, not each model's attainable forecasting ceiling.
- Prompt-template appendix omitted from retained text; figures retained as captions. No independent replication or conference-acceptance check was performed.
