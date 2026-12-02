---
type: "source"
kind: "paper"
title: "U-Space: Uncovering When and Why Uncertainty Arises in Language Models"
author: ["Braun, Tobias","Loose, Nils","Herzog, Alexander","Ceccatelli, Virginia","Rohrbach, Marcus","Eisenbarth, Thomas","Cavallaro, Lorenzo"]
issued: "2026-10-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.09087"
arxiv: "2610.09087"
accessed: "2026-10-13"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI behavioural and social evaluations","Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# U-Space: Uncovering When and Why Uncertainty Arises in Language Models

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 primary HTML method framing/construction/readout, Section 4.1 protocol and metrics, Tables 1–2, Section 4.2, interpretation passages, Ethics Statement, acknowledgements and Appendix E scoring. No proofs, code replication or reward-hacking appendix audit. Editions/copies: [arXiv edition](http://arxiv.org/abs/2610.09087); [arXiv edition](https://arxiv.org/abs/2610.09087); [arXiv edition](https://arxiv.org/html/2610.09087v1).

**Who is behind it.** Academic preprint with Darmstadt, UCL, Lübeck, Mila and MBZUAI affiliations. Discloses German public and EU support plus a Google Academics Research Award; method proponents' own evaluation.

## Facts

- Those outputs are excluded; Table 1 results average four benchmarks, three models and three seeds, so usable-response selection qualifies results. Exact excerpt: "truncated or unparseable outputs" ([Section 4.1, Evaluation protocol](https://arxiv.org/html/2610.09087v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Metrics are computed inside token-count quantile bins and size-weighted; U-Lens AUROC 71.1 minus 1.8 =69.3; length alone 68.6 minus16.2 =52.4. Exact excerpt: "ten quantile bins" ([Section 4.1 Metrics; Section 4.2/Table 1](https://arxiv.org/html/2610.09087v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: semantic uncertainty directions improve benchmark error ranking and provide interpretable token-level readouts. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: ranking improvements and behavioral steering do not establish calibrated safety detection or prove the true cause of each error. This is an importer inference. ^v2

## Summary

U-Space constructs semantic uncertainty directions in a language model's residual stream from contrasting vocabulary anchors. Its U-Lens projects reasoning states into that basis and combines the resulting alignment with predictive entropy to form a trace-level uncertainty score. It also produces token-level category readouts. Evaluation spans three open-weight models, four benchmarks and three seeds, excluding truncated or unparseable generations. To examine length effects, metrics are recomputed within ten token-count quantile bins and averaged by bin size. U-Lens mean AUROC changes from 71.1 to 69.3 under length control, compared with 68.6 to 52.4 for generation length alone.

The inferential target is discrimination between correct and incorrect usable responses on the evaluated tasks. Better ranking can help decide which answers merit review, but does not calibrate the probability that a particular answer is correct. Excluded generations also prevent these scores from describing all attempted responses. The category map supplies an interpretation of internal directions, while behavioral influence from steering does not establish that every category identifies an error's actual cause. Baseline methods also score differing generation spans, complicating comparisons. The authors explicitly disclaim a calibrated safety-detector interpretation. Internal activation access and model-specific lens construction constrain deployment.

## Key numbers

- Those outputs are excluded; Table 1 results average four benchmarks, three models and three seeds, so usable-response selection qualifies results. (Section 4.1, Evaluation protocol; see Facts.)
- Metrics are computed inside token-count quantile bins and size-weighted; U-Lens AUROC 71.1 minus 1.8 =69.3; length alone 68.6 minus16.2 =52.4. (Section 4.1 Metrics; Section 4.2/Table 1; see Facts.)

## Methods and limits

Vocabulary-anchor semantic axes and activation readout combined with predictive entropy; benchmark error ranking, seed averaging and token-length-bin comparisons.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 primary HTML method framing/construction/readout, Section 4.1 protocol and metrics, Tables 1–2, Section 4.2, interpretation passages, Ethics Statement, acknowledgements and Appendix E scoring. No proofs, code replication or reward-hacking appendix audit. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Pin source URL to v1. The arXiv license displayed is perpetual non-exclusive, not CC BY.
- The Ethics Statement explicitly supports the draft's unsampled calibrated-safety-detector caveat.
- Appendix E explains different spans for baselines: single-pass methods score whole generations while U-Lens entropy scores reasoning and alignment scores the end-of-thinking marker. Preserve this comparator limitation.
- Reward-hacking appendix was not read in this audit; do not retain draft's assertion that this reader checked it.
