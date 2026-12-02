---
type: "source"
kind: "paper"
title: "Distance Is Not Enough: Forget-Retain Alignment Gap Predicts LLM Relearning Robustness"
author: ["Chen, Yi","Hsieh, Hanna","Liu, Shuhong","Hua, Chuanbo","Ma, Zihan","Wang, Kun","Kim, Joo-Young"]
issued: "2026-08-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.25429"
doi: "10.48550/arXiv.2608.25429"
arxiv: "2608.25429"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Unlearning robustness and capability recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Distance Is Not Enough: Forget-Retain Alignment Gap Predicts LLM Relearning Robustness

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Distance Is Not Enough - Relearning Correlations Are Not Safety Certificates.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 2608.25429v1 [cs.AI]. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** KAIST and University of Tokyo affiliations displayed; MSIT/IITP grant support. Authors propose and evaluate FRAG/FRP.

## Facts

- Across 30 healthy checkpoints, the pooled Spearman correlation with relearning extraction-strength change was -0.78 for FRAG and -0.36 for global weight distance. Excluding FRP checkpoints (24 remaining) gave -0.74 and -0.10, respectively. Exact excerpt: "the ranking power does not come from FRAG" (§4 prose after Table3; Table3 caption). As of 2026-08-26. Original author/operator result; not independently replicated here. Alignment check: Values explicitly repeated in prose, avoiding flattened-table inference. Caption gives n = 30; excluding FRP gives n = 24. ^f1
- Common infrastructure settings list seed 42 for all stages. Exact excerpt: "42 (all stages)" (Table4 Seed row). As of 2026-08-26. Original author/operator result; not independently replicated here. Alignment check: Unambiguous two-column label Seed / 42 (all stages) in source HTML/text. ^f2
- At 10 epochs, extraction strength reaches 0.752 for FRP, 0.999 for RMU and 0.820 for NPO. Exact excerpt: "after 10 epochs RMU reaches .999 and NPO" (Appendix C.3, Table 13 caption). As of 2026-08-26. Original author experiment. Alignment check: Caption repeats all three numbers. Pre-attack FRP 0.062 appears in FRP column; visual table image not separately inspected. ^f3

## Views

- Chen and colleagues present FRAG as a relative predictor of relearning robustness and acknowledge limited resolution among dense unlearning methods (Limitations). Their correlations are not a certificate of safe released weights. ^v1

## Summary

The paper compares a forget-retain alignment measure with weight distance as a predictor of subsequent relearning. Its pooled correlations favor FRAG on selected healthy checkpoints, including a sensitivity analysis that excludes checkpoints produced by the authors’ associated defense. The common seed and selected-checkpoint population are material limits on generalization. Longer-horizon prose-confirmed results show substantial recovery of extraction strength even under the proposed defense, despite it retaining an advantage over comparison methods in that particular test. This makes the work relevant both as a possible screening signal and as evidence against interpreting a favorable initial unlearning score as permanent removal. The import checked source prose, captions and the seed row; it did not reproduce the experiments or inspect artifacts. Results from these model/task settings do not establish universal robustness across released models and future retraining methods.

## Key numbers

- Across 30 healthy checkpoints, the pooled Spearman correlation with relearning extraction-strength change was -0.78 for FRAG and -0.36 for global weight distance. Excluding FRP checkpoints (24 remaining) gave -0.74 and -0.10, respectively. (see [[#^f1]]).
- Common infrastructure settings list seed 42 for all stages. (see [[#^f2]]).
- At 10 epochs, extraction strength reaches 0.752 for FRP, 0.999 for RMU and 0.820 for NPO. (see [[#^f3]]).

## Methods and limits

Header, abstract, Table3 prose/caption, Table4 seed, acknowledgments; no artifact or replication. HTML metadata visually associates some emails oddly: do not infer identity from email alignment. Subsequently read Appendix C.3 horizon prose, Table 13 rows and caption.

## Source and versions

- https://arxiv.org/html/2608.25429v1
