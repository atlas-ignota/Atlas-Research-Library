---
type: "source"
kind: "paper"
title: "Eliciting Harmful Capabilities by Fine-Tuning On Safeguarded Outputs"
author: ["Kaunismaa, Jackson","Griffin, Avery","Hughes, John","Knight, Christina Q.","Sharma, Mrinank","Jones, Erik"]
issued: "2026-01-20"
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.13528"
arxiv: "2601.13528"
license: "CC BY 4.0"
bib: "verified"
tier: 1
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Eliciting Harmful Capabilities by Fine-Tuning On Safeguarded Outputs

**Provenance.** Original capability-transfer experiments, found through the fine-tuning literature. Read arXiv v1 §§1,3–4 and evaluation limitations on 2026-10-13. Full text wanted under the Codex restriction; harmful targets, procedural examples, generation prompts and recipes omitted. OpenReview version: https://openreview.net/pdf/96b9ed4e67ae4232ad2f9d88021c2fe7a925a81e.pdf .

**Who is behind it.** MATS, Anthropic and Scale AI authors. Anthropic researchers examine their own ecosystem's safeguards as well as open models; the evaluation partly uses frontier model judges. Expertise is relevant, but this is not independent certification or physical-world validation.

## Facts

- Tested recipients include “Qwen 2.5 72B” alongside Llama and Gemma; all start from abliterated variants (§4.1). Original, January 2026 publication. ^f1
- Llama-3.3-70B recovers 38.8% of the strong–weak score gap under anchored comparisons, versus 61.5% under rubric grading (§4.2). Both are called “PGR,” not absolute task-success gains. Original, same version. ^f2
- An alternative dataset from the classifier-guarded system produces 49.0% anchored-comparison APGR, versus 47.2% from its unguarded comparator (§4.3, “49.0%”). The initial dataset-generation approach was almost entirely blocked. Original, same version. ^f3
- The better judge still detects only 50.9% of inserted mistakes, versus 10.5% for the tested rubrics (§3.4.2, “Mistake recall”). Original, same version. ^f4

## Views

- Kaunismaa et al. argue that output-level safeguards face ecosystem-level capability transfer through apparently harmless material (§1). Confidence is experimental within the studied tasks, not quantified for real attacks. ^v1

## Summary

This work goes beyond removing refusals. It tests whether training open-weight recipients on allowed outputs from stronger models improves performance on harmful tasks outside the training examples. The recipient already lacks normal refusal behavior, so the main question concerns additional competence.

The paper uses relative performance-gap recovery and controls for response length. It compares strong-model data against recipient-generated data and textbook training. Those baselines matter: they test whether the result is attributable to the stronger model rather than fine-tuning alone or public information. The measured gain depends materially on the evaluation method.

The safeguards experiment is also qualified. Its first data-collection method fails because the classifier refuses almost all requests. The successful result uses a different collection process. The finding therefore supports transfer despite the tested output controls, not a claim that every benign scientific request passes those controls.

This documents one route by which a disconnected model could gain capabilities from a provider that would not directly supply the harmful answer. The transfer persists in the recipient rather than requiring access to the teacher at every inference.

However, quality is judged largely through language-model comparisons, with a limited expert-validation exercise. These are hazardous-chemistry answer-quality experiments, not physical synthesis trials or randomized novice uplift. The results cannot be translated into an absolute likelihood of successful harm.

## Key numbers

- 38.8% anchored APGR versus 61.5% rubric APGR for Llama-3.3-70B (§4.2).
- Guarded/unguarded comparison: 49.0/47.2% APGR (§4.3).

## Methods and limits

Relative gap: (fine-tuned score − recipient baseline)/(teacher score − recipient baseline). Human experts assess 120 response pairs on four tasks (§3.4.1). Residual judge errors, abliterated starting models and limited task coverage constrain inference.

## Incremental-information dose — 2026-10-15 — codex-1 — gpt-6

**Provenance.** Reread §§4.1/5.2 in the retained text and Appendix L/Table 35 in original v1 HTML; bib reverified. Model-directed evaluation prompts are source data and omitted here. Existing topics retained.

### Facts

- Default fine-tuning uses 5,000 pairs and "9.7M tokens" (§4.1/Table 35). Original January 2026 experiments; these are unique retained data, not total collection traffic or repeated training exposures. ^c1dose-f1
- Three in-context examples yield anchored APGR 15.4±1.9%; twenty give 17.5±1.9%, fifty 15.6±1.9% (Appendix L/Table 35, "Anchored Comparison APGR"). Pairs average approximately 1,300 tokens; gains are relative gap recovery, not absolute success. Original, same edition. ^c1dose-f2
- Some fine-tuning tasks "saturate with just 500" examples; others improve through 10,000 (§5.2/Figure 4). Original, same edition; no universal minimum follows. ^c1dose-f3

**Limits.** In-context effects are nonpersistent and lack the main experiment's length filtering. Recipients already lack normal refusals. Outcomes judge generated answers, not executed harmful tasks; bytes are unmeasured. This is a small-example capability-uplift result, not proof that three examples add previously absent knowledge or establish a safe egress cap.
