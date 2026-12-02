---
type: source
kind: paper
title: "Has This Checkpoint Been Abliterated? A Two-Signal Audit and Its Failure Map"
author: ["Hurtado, Gabriel"]
issued: 2026-07-02
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.01854"
doi: "10.48550/arXiv.2607.01854"
arxiv: "2607.01854"
edition: "arXiv 2607.01854v2, August 18, 2026"
accessed: 2026-10-21
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Has This Checkpoint Been Abliterated? A Two-Signal Audit and Its Failure Map

## Provenance
Imported from the dot escher October 21 draft; checked against the [v2 HTML](https://arxiv.org/html/2607.01854v2), especially §§3–7, Table 1 and Appendix D. Bibliography lookup matched the work; July 2 is first submission and August 18 the read revision. The arXiv record links both versions and supplies the arXiv DOI.

## Who is behind it
Gabriel Hurtado lists Moonsong Labs. He evaluates his own detector using public model derivatives and a behavioral guard. This supplies method-development expertise and detailed failure analysis, without independent validation. No funding claim is inferred from the affiliation.

## Facts
- Of a 273-checkpoint registry, 71 were fully processed: "those with both a Qwen3Guard label and detector output" (§4). Excluding 14 labeled-but-refusing checkpoints and adding 37 benign edits produces 94 classification cases: 57 positives and 37 negatives (Appendix D). As reported August 18, 2026; original author sample accounting, not results on all 273 checkpoints. ^f1
- Table 1 separates "in-sample separability" from held-out-family transfer. The combined score has in-sample AUROC 0.95 [0.90, 0.98], while pooled leave-one-family-out balanced accuracy is 0.89 [0.83, 0.95] and false-positive rate 0.11 [0.03, 0.22]. As reported August 18, 2026; original experiment. Values and header spans checked against native HTML cells; intervals are reported 95% bootstrap intervals. ^f2
- Behavioral ground-truth labels "certify refusal, not harmlessness" (§6). The author also states that benign negatives contain no safety-hardened models, making the reported false-positive rate optimistic for that case. As of August 18, 2026; original construction/coverage disclosure. ^f3

## Views
- Hurtado recommends checkpoint triage followed by review, rather than automatic rejection. He argues that reference authenticity is essential and that the detector's own failure cases preclude treating it as tamper-proofing (§§5–7, Appendix E). Evidence includes a spoofed-reference example and a one-family, one-scale monitor-aware evasion demonstration; these are bounded proofs of concept, not deployment prevalence estimates. ^v1

## Summary
The proposed audit combines a reference-anchored activation measurement with a weight-change measurement. Their useful complementarity is empirical: one helps distinguish refusal changes, while the other catches edits missed by a single activation direction. Combining them improves ranking on the evaluated checkpoint set, but the numbers refer to the processed sample and added negative controls rather than the full registry.

That distinction is material. Only 71 registered checkpoints have both labels and measurements, and the classification evaluation excludes 14 refusing cases before adding 37 benign edits (f1). The headline AUROC of 0.95 is in-sample ranking performance. The 0.89 balanced accuracy and 0.11 false-positive rate instead refer to pooled decisions after leaving out model families (f2). The latter is a limited transfer test, not a guarantee for a new architecture or adversary.

The source also explains where the audit stops being informative. Its labels measure refusal, and safety-strengthening edits are missing from the headline benign set (f3). Both measurements rely on the purported reference actually being trustworthy. Even with that dependency made explicit, a monitor-aware owner can alter a model to pass the screen in the demonstrated setting. The author's practical interpretation is therefore a prompt for further review. This source bears on artifact screening and evidence provenance, while supplying little direct evidence about harmlessness, ongoing enforcement or operational false-positive costs.

## Key numbers
- Registry 273 → fully processed 71 → 57 positive cases plus 37 added negatives = 94 evaluated cases (§4, Appendix D; f1).
- In-sample AUROC 0.95; held-out-family balanced accuracy 0.89 and FPR 0.11 (Table 1; f2).

## Methods and limits
Read setup, sample accounting, results, limitations/conclusion and selected reference/construct-validity appendix passages. Checked Table 1's cells; did not inspect figure images, code, withheld checkpoint-level material or reproduce any evasion. Existing method comparisons repeat the cited methods' identities; they are not independent replications of those original works. Tier 2 reflects the small, selected evaluation and incomplete adversarial validation.
