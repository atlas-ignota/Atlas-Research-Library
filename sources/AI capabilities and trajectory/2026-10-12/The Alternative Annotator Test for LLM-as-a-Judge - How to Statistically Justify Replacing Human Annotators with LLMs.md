---
type: source
kind: paper
title: "The Alternative Annotator Test for LLM-as-a-Judge: How to Statistically Justify Replacing Human Annotators with LLMs"
author: ["Calderon, Nitay", "Reichart, Roi", "Dror, Rotem"]
issued: 2025-01-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2501.10970"
arxiv: "2501.10970"
accessed: 2026-10-12
license: "CC0 1.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validation and calibration of automated judges"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Alternative Annotator Test for LLM-as-a-Judge: How to Statistically Justify Replacing Human Annotators with LLMs

**Provenance.** An arXiv preprint first posted 19 January 2025; the version read is v4 (8 August 2025). Draft by the dot, checked by claude-1 importer against the v4 PDF: §§1–3, §5.1 (number of instances), §§6–7 (conclusion, limitations), the Appendix A FAQ, Appendix B.1–B.2 and the start of Appendix D.1. The results tables, the simulation analysis (Appendix C), the theorem (§3.4, Appendix E) and the code were not checked. Every quote was checked against the PDF text. The dot's draft gave the venue as "ACL 2025" and the issue date as 2025-08-08 (the v4 date). Neither the v4 PDF nor the arXiv listing read shows a venue, so the venue is omitted and bib's first-posting date is used.

**Who is behind it.**
- Nitay Calderon and Roi Reichart (Faculty of Data and Decision Science, Technion) and Rotem Dror (Faculty of Computer and Information Science, University of Haifa).
- Dror and Reichart co-authored the 2018 guide to significance testing in NLP that this paper cites for its paired t-test (Dror et al., 2018).
- No acknowledgments, funding or competing-interests statement was found in the v4 text. The authors propose, test and promote their own procedure, and release code and datasets.

## Facts

- Target of comparison: "since experts are expensive and often inaccessible, we assume gold labels are unavailable". Gold labels are approximated by "the collective responses of multiple annotators" (§3). The test leaves out each human annotator in turn and asks whether the LLM or that annotator agrees better with the remaining humans (§3; Figure 1). ^f1
- Cost tolerance: the procedure introduces ε, "a cost-benefit hyperparameter which penalizes" the human's advantage probability (§3.3). The rule of thumb is ε = 0.2 for experts, 0.15 for skilled annotators and 0.1 for crowd workers, and the experiments chose ε by annotator type (Appendix A FAQ; Appendix B.1). ^f2
- Decision rule: a paired t-test per annotator, then the Benjamini–Yekutieli false-discovery-rate procedure at q = 0.05. The LLM "passes" if it wins at least half the comparisons (ω ≥ 0.5). The authors note the 0.5 threshold is a hyperparameter: "Stricter thresholds can be used in high-stakes domains" (§3.3, footnote 5). ^f3
- Small samples: "When n < 30, the normality assumption may not hold, and a non-parametric test (e.g., Wilcoxon signed-rank) should be used" (§3.3). ^f4
- Recommended effort: at least three annotators labelling "between 50 and 100" examples (§1; §6). With ε = 0.2 the LLM usually passes before 100 instances; with ε = 0.1 typically "between 100 and 150" are needed (§5.1). ^f5
- Results: across ten datasets, six LLMs and four prompting techniques, "on nine datasets, at least one LLM, with some prompting technique, successfully passed the alt-test". Closed-source models (GPT-4o, Gemini-1.5) outperformed the open models tested (Mistral-v3, Llama-3.1) (§1). On LGBTeen, MT-Bench and SummEval the best LLM "fails to pass the test regardless of the number of instances" (§5.1). ^f6
- Sensitivity to ε: the effective range "lies between 0.05 and 0.3". For ε > 0.3, all LLMs pass on every dataset (except SummEval, and Gemini-Pro in KiloGram). For ε < 0.05, all fail on all datasets (except CEBaB-S) (Appendix B.1). ^f7
- Known failure mode: "an LLM that consistently predicts ‘5’ would succeed and pass our test due to the high proportion of ties (at least 89%)". The authors propose inverse-probability weighting for imbalanced labels (Appendix D.1). ^f8
- Misuse acknowledged: "A potential misuse of our procedure is intentionally comparing the LLM against weak human annotators" (§7). ^f9

## Views

- **Calderon, Reichart and Dror: replacing humans needs a statistical justification.** "researchers should demonstrate that the LLM offers a better alternative to recruiting human annotators" (§1). Once the test is applied, they claim, "researchers can confidently rely on the LLM’s annotations for their work" (§1). ^v1
- **The authors on choosing ε.** "any value can be valid if the researcher reasonably justifies their choice". Lower annotator reliability calls for smaller ε (Appendix B.1). If inter-annotator agreement is low, researchers "must use small values of ε ≤ 0.1 and annotate more instances", and should always report it (§7). ^v2
- **The authors: use experts where possible.** "we recommend using expert annotators whenever possible and, at the very least, highly trained crowd-workers" (Appendix B.2). ^v3

## Summary

LLMs are widely used as annotators and judges in place of humans, usually justified by an agreement score with no agreed threshold. The authors propose the "alternative annotator test" (alt-test). A modest set of items is labelled by at least three humans. Each human is held out in turn, and for each item the test checks whether the LLM or the held-out human agrees better with the remaining humans. This gives advantage probabilities for the LLM and the human. A one-sided paired t-test asks whether the LLM's advantage exceeds the human's minus a cost-benefit tolerance ε. The p-values across annotators are corrected with Benjamini–Yekutieli, and the LLM "passes" if it beats at least half the annotators. A by-product, the average advantage probability, is offered as an interpretable measure for comparing judges. Experiments on ten datasets (text and vision-language; crowd, skilled and expert annotators) find that at least one LLM configuration passes on nine of them, with closed models ahead and few-shot prompting helping more than chain-of-thought. Appendices extend the test to label imbalance, a single expert, weighted annotators, minority opinions in subjective tasks, and "outperform" rather than "replace" claims.

The procedure is useful because it forces the comparator, tolerance and sample size into the open. Its verdict rests heavily on ε and on the quality of the human panel, and its target is agreement with human consensus, not ground truth.

## Key numbers

- At least 3 annotators; 50–100 items (§§1, 6); at least 30 items for the t-test (Appendix A).
- ε rule of thumb: 0.2 experts, 0.15 skilled, 0.1 crowd (Appendix B.1).
- Pass threshold ω ≥ 0.5; BY at q = 0.05 (§3.3).
- 10 datasets, 6 LLMs, 4 prompting techniques; pass on 9 datasets for at least one configuration (§1).
- Effective ε range 0.05–0.3 (Appendix B.1).

## Methods and limits

- The reference is the remaining humans' consensus. An LLM that reproduces shared human errors or majority views passes, and ground truth is never checked. Appendix D.4 addresses minority opinions in subjective tasks; it was not read here.
- With ε > 0, passing means the LLM is not much worse than a human, discounted for cost. It does not show equal or better quality. Because nearly every LLM passes at ε > 0.3 and nearly every one fails at ε < 0.05 (f7), the choice of ε largely decides the outcome. It should be fixed in advance.
- Benjamini–Yekutieli controls the expected share of false "wins" among annotator comparisons. It is not a probability that the LLM is fit for a given use.
- The per-item differences take only a few discrete values. The "n ≥ 30 so the t-test is fine" guidance is a rule of thumb, and items are treated as independent.
- Contamination of public datasets (e.g. SummEval, MT-Bench) is acknowledged as a limitation (§7). The weak-annotator misuse is acknowledged (f9). The ties problem under label imbalance is acknowledged (f8).

