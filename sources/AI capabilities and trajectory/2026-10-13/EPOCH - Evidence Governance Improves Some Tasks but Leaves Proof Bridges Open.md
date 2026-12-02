---
type: "source"
kind: "paper"
title: "EPOCH: Reliable Discovery through Evidence-Governed Search"
author: ["Guo, Binjie","Mo, Aisheng","Li, Ruitong","Deng, Xinle"]
issued: "2026-10-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.06986"
arxiv: "2610.06986"
accessed: "2026-10-13"
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Automating AI research and the intelligence explosion","Scientific research agent integrity and verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EPOCH: Reliable Discovery through Evidence-Governed Search

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 evaluation design, Table 1, split and execution-configuration details. Did not independently audit every proof bridge, code or resource ledger. Editions/copies: [arXiv edition](http://arxiv.org/abs/2610.06986); [arXiv edition](https://arxiv.org/abs/2610.06986); [arXiv edition](https://arxiv.org/html/2610.06986v1).

**Who is behind it.** Guo, Mo, Li and Deng authored the system evaluation. Affiliations/funding not independently checked.

## Facts

- Frozen 12-task AlgoTune subset uses three seeds and matched semantic-call budgets; Table 1 gives 0.65 versus 0.53 development means. Exact excerpt: "48 semantic calls" ([section 4.1](https://arxiv.org/html/2610.06986v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Replay uses a distinct endpoint population; Table 1 gives +0.04 versus AdaEvolve. Exact excerpt: "seven official-test tasks" ([Table 1 caption](https://arxiv.org/html/2610.06986v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Guo and colleagues interpret the architecture's AlgoTune results and official-test replay as evidence of stronger, more reliable search. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: distinct endpoint populations and unreviewed proof/checker boundaries limit the scope of a discovery-reliability claim. This is an importer inference. ^v2

## Summary

EPOCH evaluates an architecture intended to govern search with explicit evidence requirements, memory and replay. In the inspected AlgoTune comparison, five methods share a budget of 48 semantic calls on a frozen set of twelve tasks and three seeds. EPOCH's development mean is 0.65, compared with 0.53 for AdaEvolve. The held-out replay is a separate comparison: frozen eligible endpoints are tested on seven official-test tasks, with no further search or adaptation. EPOCH's average replay advantage over AdaEvolve is 0.04 in normalized-score units. That distinction prevents treating development and replay means as measurements of the same endpoint population. The results support improved performance for this registered subset and procedure, but the present audit did not independently examine all proof bridges, checker validity or resource accounting. Benchmark gains alone cannot support a universal claim of mathematically verified discovery.

The development procedure uses a public view that can influence proposals, while terminal replay evaluates an already selected program on unused inputs. If test feedback were used to produce another candidate, that candidate would constitute a new search experiment rather than replay of the original endpoint. The appendix also distinguishes proposal-generation calls from candidate-execution resources. These boundaries clarify what the matched comparison controls and what remains outside its accounting. The inferential target is performance of retained executable endpoints under the declared benchmark protocol, not unrestricted reliability across research domains.

## Key numbers

- Frozen 12-task AlgoTune subset uses three seeds and matched semantic-call budgets; Table 1 gives 0.65 versus 0.53 development means. (section 4.1; see Facts.)
- Replay uses a distinct endpoint population; Table 1 gives +0.04 versus AdaEvolve. (Table 1 caption; see Facts.)

## Methods and limits

AlgoTune frozen subset and three-seed matched semantic-call budget; frozen original-endpoint replay on previously unused official inputs. No code execution.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 evaluation design, Table 1, split and execution-configuration details. Did not independently audit every proof bridge, code or resource ledger. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.
