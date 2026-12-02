---
type: "source"
kind: "paper"
title: "ComplLLM: Fine-tuning LLMs to Discover Complementary Signals for Decision-making"
author: ["Guo, Ziyang", "Wu, Yifan", "Hartline, Jason", "Holstein, Kenneth", "Hullman, Jessica"]
issued: 2026-02-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.19458"
arxiv: "2602.19458"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Measuring human-AI complementarity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# ComplLLM: Fine-tuning LLMs to Discover Complementary Signals for Decision-making

## Provenance
Imported from `inbox/dot 2026-10-12/ComplLLM - Complementary Signals Are Not Validated Human Benefits.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: ArXiv metadata, method §4, §5.1–5.3.1 and Appendix A Table 8.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read full main text and Appendices A–E prose; code, prompt images and underlying datasets not audited. Figure 4 values checked against PDF text extraction; screenshot failed. CC BY 4.0, https://creativecommons.org/licenses/by/4.0/; this note summarizes and critiques https://arxiv.org/html/2602.19458v1. Author lab lists NeurIPS 2026; the version read is the February preprint.

Academic Northwestern/Microsoft Research/CMU collaboration proposing its own method; no independent replication assessed. Section 6.2.3 gives a baseline of 78.8% with a confidence interval of 75.9–77.6%, which cannot contain that point estimate. Figure 4's extracted label instead says 0.768, consistent with the interval. Record the discrepancy rather than silently treating either figure as an author-issued correction.

- Bibliographic/edition checks: Keep bib: pending; date/authors confirmed.

## Facts
- The method trains a Qwen3-8B signal extractor with supervised learning and reinforcement learning to surface information adding value beyond an existing recommendation (§4: complementary information). A reference model estimates the relevant joint distribution; this is not direct optimization against observed human outcomes. Exact excerpt checked: "complementary information" (§4 / Abstract; §5.1 HTML lines 187–188). [Read source](https://arxiv.org/html/2602.19458v1). Source edition dated 2026-02-23; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Synthetic evaluation deliberately withholds edema and pleural-effusion inputs from the recommending model (§5.3.1; Appendix A: withheld from the model). Recovering this constructed information gap does not establish discovery of unanticipated real-world failures. Exact excerpt checked: "withheld from the model" (Appendix A Table 8, HTML lines 484–499; §5.3.1 lines 212–213). [Read source](https://arxiv.org/html/2602.19458v1). Source edition dated 2026-02-23; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

The authors argue that complementarity-aware training improves useful signal discovery. Moderate weight as a method demonstration across selected datasets; weak evidence of deployment benefit. Most headline results estimate attainable performance conditional on extracted signals rather than measured human performance. Their claim that the comparisons imply complementarity-oriented design is necessary exceeds testing a limited set of alternatives.

The DICES preprocessing describes thousands of annotations from fewer conversations, but the passages read do not establish conversation-grouped train/test splitting. This is an audit question, not a demonstrated leakage finding. The changing-beliefs limitation also means static estimated complementarity need not survive users learning from the tool. ^v1

## Summary
Complementary-signal training addresses information missed by an existing recommendation. Constructed gaps and estimated attainable benefits require separation from improvements actually achieved by users.

The method trains a Qwen3-8B signal extractor with supervised learning and reinforcement learning to surface information adding value beyond an existing recommendation (§4: complementary information). A reference model estimates the relevant joint distribution; this is not direct optimization against observed human outcomes. Synthetic evaluation deliberately withholds edema and pleural-effusion inputs from the recommending model (§5.3.1; Appendix A: withheld from the model). Recovering this constructed information gap does not establish discovery of unanticipated real-world failures.

The authors argue that complementarity-aware training improves useful signal discovery. Moderate weight as a method demonstration across selected datasets; weak evidence of deployment benefit. Most headline results estimate attainable performance conditional on extracted signals rather than measured human performance. Their claim that the comparisons imply complementarity-oriented design is necessary exceeds testing a limited set of alternatives.

The DICES preprocessing describes thousands of annotations from fewer conversations, but the passages read do not establish conversation-grouped train/test splitting. This is an audit question, not a demonstrated leakage finding. The changing-beliefs limitation also means static estimated complementarity need not survive users learning from the tool.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- The method trains a Qwen3-8B signal extractor with supervised learning and reinforcement learning to surface information adding value beyond an existing recommendation (§4: complementary information). A reference model estimates the relevant joint distribution; this is not direct optimization against observed human outcomes. (Checked fact f1.)
- Synthetic evaluation deliberately withholds edema and pleural-effusion inputs from the recommending model (§5.3.1; Appendix A: withheld from the model). Recovering this constructed information gap does not establish discovery of unanticipated real-world failures. (Checked fact f2.)

## Methods and limits
- Importer reading: ArXiv metadata, method §4, §5.1–5.3.1 and Appendix A Table 8.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** DICES labels use majority-vote annotation as the target, and one selected demographic cohort supplies the initial judgments (Appendix A). Predicting consensus is not an independent measure of harmfulness or fairness. ^f3
- **Dot draft; not sampled in this import.** Two physicians assessed 3 and 4 overlapping cases, six unique cases overall (§6.2.2); they identified a missed relevant cue and a partially relevant output. This is qualitative feedback, not a randomized test of improved clinical decisions. ^f4
- **Dot draft; not sampled in this import.** Paper-review evaluation predicts the human AC’s ground truth decision (§6.2.3), meaning area-chair acceptance decisions. Agreement with these labels does not measure scientific truth or downstream research quality. ^f5
- **Dot draft; not sampled in this import.** Frequency filtering risks dropping rare but important signals (§7). This matters particularly for safety applications, where infrequency can coexist with high consequence. ^f6

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2602.19458) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

