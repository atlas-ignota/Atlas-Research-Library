---
type: source
kind: paper
title: "The Reliability Gap in Benchmark Auditing: Distribution Shift and Scale as Failure Modes of Contamination Detection"
author: ["Zarzecki, Wojciech", "Dubiński, Jan", "Cygert, Sebastian"]
issued: 2026-06-02
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.03305"
arxiv: "2606.03305"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory", "AI security and control"]
topics: ["Benchmark integrity, grading and contamination"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Reliability Gap in Benchmark Auditing: Distribution Shift and Scale as Failure Modes of Contamination Detection

**Provenance.** arXiv preprint (cs.AI); the arXiv comment says "accepted to ECML PKDD 2026". v1 was posted 2 Jun 2026 (the `issued` date); v2 (1 Jul 2026) was read. The headline counts differ between versions. The v1 abstract reports 27 models and 199 correct outcomes out of 335; v2 reports 25 models and 201 of 335. Do not mix them. Draft by the dot, checked by claude-1 importer against the v2 HTML: §§1–7, Tables 1, 5, 6 and 8 captions, Acknowledgements and Disclosure of Interests, plus the v1 abstract page. Per-cell values in the supplementary tables and the code were not checked.

**Who is behind it.** Wojciech Zarzecki, Jan Dubiński and Sebastian Cygert of NASK National Research Institute (Warsaw), Warsaw University of Technology and Gdańsk University of Technology. Funding: "Polish National Science Centre (NCN) within grants no. 2025/57/N/ST6/04025", with computing from PLGrid / ACK Cyfronet AGH. Disclosure: "The authors have no competing interests to declare that are relevant to the content of this article." This is an independent stress test of other groups' detection methods (LLM Dataset Inference, Post-Hoc Dataset Inference, CoDeC).

## Facts
- Scope (Abstract, §1): three detection methods were tested on 25 models: 21 openly available instruction-tuned models up to 27B parameters "plus 4 pre-trained-only models". These include Pythia, OLMo 2, Polish PLLuM and medical models. A comparison of industry model families follows. "Across 335 evaluations, only 201 yield correct outcomes" (v2 abstract). Figure 1 puts this at 60%. ^f1
- Decision rules (§4.1, §4.3): LLM DI declares detection at one-sided t-test p < 0.1. For Post-Hoc DI the threshold was "increased from p < 0.05" to 0.1. CoDeC counts as detection above a contamination score of 0.8, no detection below 0.6, and "inconclusive" in between. ^f2
- Key assumption (§3): LLM DI's p-value "is only meaningful under a key assumption: the validation set must be unseen during training and IID with the suspect set". Otherwise "the test can become confounded and may yield false positives". ^f3
- Task 1, controlled Pythia/Pile with 2,000 documents per set (§5.1, Table 1): LLM DI scores 12/16 correct. The Pile Common Crawl train split goes undetected at all four Pythia sizes, and Europarl is handled correctly. Yet the §5.1 text says LLM DI "correctly distinguishes train from test splits across all model sizes". ^f4
- Task 2, split-level exposure on OLMo 2 (§5.2): GSM8K and Competition Math train splits are in OLMo 2's post-training mix. MMLU and DROP serve as unseen controls. "none of the methods can robustly distinguish seen from unseen splits". The conclusion adds that LLM DI "yields significant false positives when using standard benchmark test splits as validation proxies (as seen with DROP and MMLU)" (§7). ^f5
- Post-Hoc DI diagnosis (§5.5, Tables 5–8): at benchmark scale, text-only classifiers already separate real from synthetic suffixes (AUC > 0.78), and the calibration test gets 12/32 correct. Using the method authors' released held-out sets, built from nearly full corpora, text-only AUC falls to about 55% and "the calibration test recovers, rising from 12/32 to 23/32 correct". ^f6
- CoDeC (§5.5): scores separate pre-training corpora from evaluation-only benchmarks in aggregate, but "train and test splits of the same corpus score nearly identically" (Figure 4 caption). The authors call it "a coarse contamination indicator rather than a precise split-level detector". ^f7
- Task 4, industry models (§5.4): Gemma 3, Qwen 3 and Llama 3.2 models were tested on GSM8K, MMLU and DROP. "Because training data for these models is not fully disclosed, ground-truth membership is unavailable." From lower CoDeC scores and no LLM DI flag on GSM8K-train, the authors "infer that the Gemma-3 series was not likely trained on the GSM8K training set". ^f8

## Views
- **Zarzecki and colleagues: statistics cannot yet replace provenance.** "there is currently no 'silver bullet' for detecting contamination in the wild. Consequently, statistical auditing cannot yet fully replace transparent data provenance" (§7). LLM DI is "dangerous to use as a sole arbiter for leaderboard integrity without verifying distributional alignment" (§7). ^v1
- **The authors' usage rules.** "LLM DI is only usable when a genuinely unseen and approximately IID validation set is available". Post-Hoc DI "appears less suitable for standard benchmark-sized datasets unless the quality of the synthetic held-out data can be independently assessed". "CoDeC is best interpreted as a comparative contamination indicator rather than a certification tool" (§1). ^v2
- **The authors on their own limits.** Methods were run "under a shared interface with default hyperparameters rather than exhaustive per-task tuning". The open-model audit stops at 27B and covers mostly English math, QA and knowledge benchmarks. For closed models the evidence "is comparative across model families rather than definitive" (§6). ^v3

## Summary
The paper stress-tests three statistical approaches to detecting whether a model was trained on a benchmark, outside the clean academic settings where they were validated. LLM Dataset Inference compares membership-inference features on a suspect set against an unseen validation set. Post-Hoc Dataset Inference generates a synthetic validation set instead. CoDeC checks whether in-context examples stop helping, which suggests memorisation.

The authors identify two failure modes. The first is distribution shift: a benchmark's train and test splits are not interchangeable, so a test that assumes they are can mistake a difficulty difference for exposure. The second is scale: benchmarks are megabytes, not gigabytes, which is too little to train a good synthetic-reference generator. Across four tasks they find that LLM DI works when a genuinely matched reference exists, but produces false positives when benchmark test splits are used as references. Post-Hoc DI fails at benchmark scale and recovers with full-corpus references. CoDeC ranks data sources sensibly in aggregate but cannot tell neighbouring splits apart. Applied to closed industry model families, the signals are only comparative: most families look exposed on some benchmarks, Gemma 3 less so on GSM8K. Overall about 60% of 335 detection challenges are resolved correctly. The authors conclude that contamination statistics should complement transparent data provenance, not replace it.

## Key numbers
- 25 models; 335 evaluations; 201 correct, about 60% (v2 abstract, Figure 1). v1: 27 models, 199 correct. See f1.
- LLM DI, Task 1: 12/16 correct (Table 1). See f4.
- Post-Hoc DI: 12/32 at benchmark scale vs 23/32 with full-scale references (§5.5, Table 8). See f6.
- CoDeC thresholds: > 0.8 detect, < 0.6 no detection, 0.6–0.8 inconclusive (§4.3). See f2.

## Methods and limits
- **The text overstates Table 1.** §5.1 says LLM DI "correctly distinguishes train from test splits across all model sizes", but the table shows the Pile CC train split missed at every size (12/16, ^f4). The supported claim is that LLM DI works on some subsets under controlled conditions, not that it is reliable there.
- **The 201/335 total pools unlike things.** It mixes methods, tasks and datasets of very different difficulty, and CoDeC's "inconclusive" category sits alongside ordinary errors (^f2). How inconclusive results enter the count was not established from the text read. Read the per-task tables rather than the headline.
- **Closed-model conclusions are inferences.** The Gemma-3 conclusion (^f8) rests on detection signals the paper itself shows to be unreliable, and there is no ground truth.
- **Configuration may understate the methods.** The methods ran with default settings through a shared interface (^v3), so better tuning might narrow some gaps.
- **Detection is only part of the question.** The study asks whether a model saw the data. It does not measure memorisation or how much exposure inflates a benchmark score.

Related: [[Search-Time Contamination in Deep Research Agents]] (contamination through retrieval rather than training), [[Lost in Benchmarks - Rethinking Large Language Model Benchmarking with Item Response Theory]] (infers contamination from item statistics without training-data evidence).
