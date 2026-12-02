---
type: source
kind: paper
title: "Calibrated Answers About Randomized Trials From a 4-Billion-Parameter Open Model: A Registered Test and a License-Clean Release"
author: ["Li, Johann Emmanuel"]
issued: 2026-10-04
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.07019"
arxiv: "2610.07019"
accessed: 2026-10-13
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews","Validity of AI behavioural and social evaluations"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Calibrated Answers About Randomized Trials From a 4-Billion-Parameter Open Model: A Registered Test and a License-Clean Release

**Provenance.** Imported from dot; a parallel Codex reader checked two quotations, main methods/results/limitations and registration-change passages in [arXiv v1](https://arxiv.org/html/2610.07019v1). I reviewed that extraction and draft. Metadata verified with bib. Code, registration and calibration/cost appendices were not independently audited.

**Who is behind it.** Li is a self-funded model developer who discloses a possible future company. Claude assisted code, analysis and drafting under author review. This unreplicated preprint evaluates the author's model, with limited independence and no clinical deployment evidence.

## Facts

- The Evidence Inference test has "1,218 prompts in 333 articles"; Fiorillo v0.5 reports macro-F1 0.9248 versus Gemma 0.8668, with ECE 0.0168 (§6, Table 2). As of the October 4, 2026 preprint; original benchmark experiment. ^f1
- The comparator uses "thinking off" and zero-shot inference, whereas the specialist is fine-tuned (§§5, 10). As of the comparison; original evaluation configuration, not an equal-training or maximal-elicitation comparison. ^f2

## Views

- Li recommends post-release documents to separate reading from possible recall (§11). The rationale is that registration does not remove contamination in a public benchmark. Confidence in prospective clinical use is not established. ^v1
- Importer analysis: strong aggregate performance should be accompanied by transformation tests. Table 6 reports only 66.52% of direction answers reversing when intervention and comparator exchange, and 21.62% in the time-point/baseline subset. Those failures qualify the reading-capability interpretation. ^v2

## Summary

The paper presents a compact specialist model for extracting evidence about randomized trials and producing calibrated answers. Its public benchmark scores improve on a zero-shot base-model comparison. The narrow task definition, validation-selected calibration and article-cluster analysis make it useful as a research-reading evaluation rather than an assessment of general medical competence.

The comparison's configuration matters. The specialist was fine-tuned, while the comparator runs zero-shot with thinking disabled. The result therefore measures those complete workflows; it cannot be attributed solely to parameter count or interpreted as a ceiling on what the base model can do.

A revealing stress test exchanges intervention and comparator. Many answers keep their original direction instead of reversing, despite good headline scores. This indicates sensitivity to the interpretation and composition of evidence that aggregate accuracy can conceal. Title-only performance is also ambiguous: titles may legitimately reveal outcomes, or improvements may reflect recall of familiar documents.

The registered evaluation still uses public labels and a reused test split. Some design choices were informed by earlier-version test results. The release's license-clean description has explicit exceptions involving word statistics and initialization abstracts. Prospective unseen-document evaluations and reversal checks are useful additions before relying on such a model to generate trustworthy research notes.

## Key numbers

- 4-billion-parameter model; 1,218 prompts in 333 articles: title/§6; Fact 1.
- Macro-F1 0.9248 versus 0.8668; ECE 0.0168: Table 2.
- Direction reversal 66.52%, and 21.62% for the time-point/baseline subset: §7, Table 6.

## Methods and limits

Article-cluster bootstrap; validation-selected calibration. Public/reused test data and three decisions influenced by prior-version test performance constrain contamination claims. License-clean Evidence Inference training excludes unchecked initialization from PubMedQA abstracts and word statistics across all training articles. No clinical validation; no code or registration audit.
