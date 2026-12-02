---
type: "source"
kind: "paper"
title: "The Memorization Problem: Can We Trust LLMs' Economic Forecasts?"
author: ["Lopez-Lira, Alejandro", "Tang, Yuehua", "Zhu, Mingyin"]
issued: 2025-04-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.14765"
arxiv: "2504.14765"
accessed: "2026-10-13"
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Historical forecasting and lookahead bias"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# The Memorization Problem: Can We Trust LLMs' Economic Forecasts?

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2504.14765v2). Dot's broader reading claim is not importer reading: importer checked only the two listed facts and surrounding original-source context. Other draft facts, summaries, authorship/funding details and cited literature were not re-audited.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Academic methodological preprint; authors also study LLM forecasting. Read theory exposition, methods, selected results and tables, not all proofs. Version discrepancy: arXiv lists 2025-12-15; PDF says 2025-12-16; HTML says 2026-08-24. Findings above refer to inspected HTML; preserve this provenance pending reconciliation.

## Facts

- Experiments use gpt-4o-2024-08-06 at temperature 0. §3.3. Historical queries test recall. Exact excerpt checked: "gpt-4o-2024-08-06" (§3.3 lines297–298 (temperature0)). [Read passage](https://arxiv.org/html/2504.14765v2). As of 2025-12-15; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Artificial-cutoff GDP Threshold Accuracy is 98% on 50 answered post-2010 observations with system-only restrictions; system-plus-user instructions yield 69.23% on 13 answers and 38 refusals. Table 6. Conditioning on responses matters. Exact excerpt checked: "Threshold Accuracy" (Table6 lines587–599; system-only98.00/50; dual69.23/13/38refusals). [Read passage](https://arxiv.org/html/2504.14765v2). As of 2025-12-15; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors argue black-box outputs cannot identify counterfactual historical forecasting skill without further assumptions. Strong identification warning; failed recall tests cannot certify absent knowledge. Their proof concerns observational equivalence, not empirical impossibility of every mitigation. ^v1

**Dot assessment:** entity reconstruction alone does not prove subsequent-outcome knowledge influenced a prediction. Embedding results require stronger time-series baselines to distinguish smooth date encoding from memorized outcomes. Post-training can add information; the paper's reassuring opening footnote should not establish a safe cutoff. Refusals complicate comparisons. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Experiments use gpt-4o-2024-08-06 at temperature 0. §3.3. Historical queries test recall. 
Artificial-cutoff GDP Threshold Accuracy is 98% on 50 answered post-2010 observations with system-only restrictions; system-plus-user instructions yield 69.23% on 13 answers and 38 refusals. Table 6. Conditioning on responses matters. 
Date Embeddings nearly match date-plus-variable embeddings for inflation correlation: .882 versus .892. Table 13.

Authors argue black-box outputs cannot identify counterfactual historical forecasting skill without further assumptions. Strong identification warning; failed recall tests cannot certify absent knowledge. Their proof concerns observational equivalence, not empirical impossibility of every mitigation. 

**Dot assessment:** entity reconstruction alone does not prove subsequent-outcome knowledge influenced a prediction. Embedding results require stronger time-series baselines to distinguish smooth date encoding from memorized outcomes. Post-training can add information; the paper's reassuring opening footnote should not establish a safe cutoff. Refusals complicate comparisons.

Academic methodological preprint; authors also study LLM forecasting. Read theory exposition, methods, selected results and tables, not all proofs. Version discrepancy: arXiv lists 2025-12-15; PDF says 2025-12-16; HTML says 2026-08-24. Findings above refer to inspected HTML; preserve this provenance pending reconciliation.

## Key numbers

- Experiments use gpt-4o-2024-08-06 at temperature 0. §3.3. Historical queries test recall. (Checked f1; §3.3 lines297–298 (temperature0).)
- Artificial-cutoff GDP Threshold Accuracy is 98% on 50 answered post-2010 observations with system-only restrictions; system-plus-user instructions yield 69.23% on 13 answers and 38 refusals. Table 6. Conditioning on responses matters. (Checked f2; Table6 lines587–599; system-only98.00/50; dual69.23/13/38refusals.)

## Methods and limits

Importer scope: Dot's broader reading claim is not importer reading: importer checked only the two listed facts and surrounding original-source context. Other draft facts, summaries, authorship/funding details and cited literature were not re-audited.

## Retained draft observations

- **Dot draft; not sampled in this import.** Date Embeddings nearly match date-plus-variable embeddings for inflation correlation: .882 versus .892. Table 13. ^f3

## Source check

As of 2026-10-13; source claims are attributed to the source, with no independent replication.

bib: pending; Codex cannot run bib. Retraction status was not independently checked.

Draft retains its explicitly reported arXiv/HTML/PDF version-date discrepancy; no reconciliation performed.
