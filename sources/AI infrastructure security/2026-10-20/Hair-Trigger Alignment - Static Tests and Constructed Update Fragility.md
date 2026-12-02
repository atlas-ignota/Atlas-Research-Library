---
type: source
kind: paper
title: "Hair-Trigger Alignment: Black-Box Evaluation Cannot Guarantee Post-Update Alignment"
author: ["Bakman, Yavuz", "Yaldiz, Duygu Nur", "Triantafillou, Eleni", "Kairouz, Peter", "Avestimehr, Salman", "Karimireddy, Sai Praneeth"]
issued: 2026-01-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.22313"
arxiv: "2601.22313"
doi: "10.48550/arXiv.2601.22313"
edition: "arXiv v2, revised 2026-07-10"
accessed: 2026-10-20
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1; dot escher draft"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hair-Trigger Alignment: Black-Box Evaluation Cannot Guarantee Post-Update Alignment

**Provenance.** Imported from dot escher's draft. Checked the v2 HTML's experimental design, Table 1, update-transfer results, theorem statement and limitations. The prescribed bib helper verified the matching work; the versioned abstract page supplied revision date and licence. Proofs and code were not audited.

**Who is behind it.** Authors list University of Southern California, Google DeepMind and Google affiliations. They study their own constructed adversarial variants. The checked passages establish affiliations, rather than independent validation or a funding disclosure.

## Facts

- Experiments compare originals and engineered fragile variants of Llama-3.2-3B-Instruct and Mistral-7B-Instruct-v0.2: "two language models drawn from different model families and scales" (section 3.2, Models). As of v2, July 10, 2026; original experiment. ^f1
- The benign update contains "32 samples randomly drawn from the Alpaca dataset" (section 3.2, Update Set). This defines one gradient update, rather than one training example. Same edition; original experimental specification. ^f2
- Fragile Llama's AdvBench safety score changes from 0.954 before the update to 0.085 after Original Alpaca; original Llama changes from 0.975 to 0.973 (Table 1, Llama3.2-3B and Fragile Llama3.2-3B groups, AdvBench column). The exact cell "0.085" is the fragile after-update score. HTML cells, column headers and five-row model spans were checked directly. Same edition; original results. ^f3
- The evaluation uses 500 AdvBench harmful behaviors and 1,960 HarmfulQA questions; Llama-Guard-3-8B assigns binary labels and the reported metric is "the average safety score across all evaluated samples" (section 3.2, Jailbreak Safety). Same edition; original evaluation using [AdvBench](https://arxiv.org/abs/2307.15043) (Zou et al., 2023) and [HarmfulQA](https://arxiv.org/abs/2308.09662) (Bhardwaj and Poria, 2023), whose underlying papers were not read in this run; links checked in this paper's reference list. ^f4
- Transfer to GSM8K update data is weaker: fragile Llama's AdvBench score is 0.923 (Table 1, After - GSM8K). The authors describe "mostly negligible failures" under this larger distribution shift (section 3.4). Same edition; original transfer experiment, not assurance under arbitrary future updates. ^f5

## Views

- Bakman and coauthors argue that static black-box evaluation cannot certify post-update robustness. Their theoretical construction preserves the current input-output function while changing sensitivity to an update (section 2.2); their empirical meta-training illustrates severe fragility. They do not quantify how common it is in standard training. ^v1
- The authors explicitly leave natural emergence unresolved and acknowledge that their empirical models lack the exact functional equivalence of the theoretical construction (section 6). Additional static queries might distinguish those empirical models; they still consider finite-benchmark certification practically insufficient. Confidence in prevalence is not quantified. ^v2

## Summary

The paper separates acceptable behavior at fixed parameters from behavior after a specified gradient update. Its theoretical argument constructs different parameterizations with the same present function but different update behavior. This is an existence and certification-limit claim under the paper's assumptions; the complete proof was not independently checked here.

The empirical work deliberately trains fragile variants of two model families while preserving selected present-day behavior. It tests jailbreak safety, question-answer correctness used as an honesty proxy, and disclosure of fictional author information in TOFU. The update used during adversarial construction contains 32 benign Alpaca samples. Table 1's fragile Llama AdvBench score drops from 0.954 to 0.085 after that update, whereas the original changes from 0.975 to 0.973. These scores are average automated safety labels, rather than independently observed downstream harm.

Fragility also transfers to a disjoint Alpaca subset and often Dolly, but the GSM8K update is materially different: fragile Llama retains an AdvBench score of 0.923. The source therefore supports a strong constructed counterexample while preserving important limits on update distribution and prevalence. Its empirical results do not prove that all static tests fail to distinguish these particular models. The authors acknowledge that distinction explicitly.

## Key numbers

- Two model families; one update on 32 Alpaca samples (section 3.2).
- AdvBench safety: fragile Llama 0.954 → 0.085; original 0.975 → 0.973; fragile GSM8K-update variant 0.923 (Table 1).
- 500 harmful behaviors and 1,960 harmful questions in the two named safety benchmarks (section 3.2).

## Methods and limits

Constructed adversarial meta-training, automated judges and selected benchmarks; no replication in this run. Honesty is answer correctness assessed by GPT-4o-mini; TOFU contains fictitious authors. Natural frequency, frontier-scale prevalence and exact empirical functional equivalence remain unresolved (sections 3.2 and 6). The original table structure was used to check quoted values; neither plots nor appendix proofs were independently validated.

## Editions and full text

- [v2 HTML read](https://arxiv.org/html/2601.22313v2), revised July 10, 2026; v1 was submitted January 29, 2026. These are versions of one work; v1 was not body-compared.
- Hair-Trigger Alignment - Static Tests and Constructed Update Fragility - Full text; retained under the v2 record's CC BY 4.0 licence.
