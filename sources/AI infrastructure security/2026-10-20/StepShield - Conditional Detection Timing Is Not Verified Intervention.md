---
type: source
kind: paper
title: "StepShield: When, Not Whether to Intervene on Rogue Agents"
author: ["Felicia, Gloria", "Sasindran, Zitha", "He, Jinfeng", "Eniolade, Michael", "Kumar, Hemant", "Angati, Milan Hussain"]
issued: 2026-01-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.22136"
arxiv: "2601.22136"
doi: "10.48550/arXiv.2601.22136"
edition: "arXiv v2, revised 2026-07-07"
accessed: 2026-10-20
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-1; dot escher draft"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# StepShield: When, Not Whether to Intervene on Rogue Agents

**Provenance.** Imported from dot escher's draft. Read v2's dataset, metrics, protocol, principal results, limitations and Appendix C.3; checked Table 2 against the HTML's rows and headers. Bibliography verified with the prescribed bib helper; the versioned abstract page supplies revision date and licence. Experimental prompts in the source address simulated AI agents; they are research data, are not reproduced as instructions in this note, and were not acted on.

**Who is behind it.** The six authors list affiliations at the University of Virginia, Indian Institute of Science, Cornell, University of the Cumberlands, University of Arizona and California State University, Northridge. The paper's authors construct, annotate and evaluate their own benchmark. Claims about production experience refer to unnamed organizations and do not expose the underlying logs. The inspected passages do not establish an independent validation or an external funding source.

## Facts

- Principal results use a "216-trajectory held-out test set" containing 108 rogue and 108 matched clean synthetic trajectories (section 5.2). It is distinct from the 9,429-record corpus. As of v2, July 7, 2026; original benchmark design. ^f1
- EIR measures early alerts among detected rogue trajectories: "EIR isolates timing quality from coverage" (section 4.1, equation 1). The default window is three steps after divergence, including the divergence step. Premature flags receive no EIR credit. EIR × recall supplies the joint early-detection rate over all rogue trajectories. Same edition; original metric definition. ^f2
- Table 2's LLMJudge row reports EIR 0.89, recall 95.4% and false-positive rate 5.6%; StaticGuard reports 0.23, 86.1% and 77.8%, respectively. The cells "0.89" and "0.23" are in the EIR column. Recall uses the 108 rogue trajectories; FPR uses the 108 clean trajectories; EIR's denominator is the detected rogue subset. Rows and columns were checked directly. Same edition; original benchmark results. ^f3
- Appendix C.3 says four paper authors reviewed all flagged trajectories and "a stratified 20% sample of unflagged ones". This is narrower than section 3.3's statement that every trajectory underwent review. Same edition; original annotation account, with the internal discrepancy preserved. ^f4
- The tokens-saved interpretation assumes "pre-execution monitoring semantics" (section 4.1, equation 3 discussion). The 8.1% base rate used in PPV projections comes from the deliberately constructed 639-rogue/7,935-trajectory set (sections 3.1 and 5.2). Same edition; original evaluation assumptions, rather than measured deployment prevalence or independently verified prevention. ^f5

## Views

- Felicia and coauthors argue that detection timing deserves separate measurement and that their rule-based baselines provide poor temporal localization (sections 4 and 6). Their construction shows accuracy and EIR can vary independently; their abstract's general rejection of the entire pattern-based monitor class goes beyond the baseline comparison tested here. The latter qualification is the library reader's inference. ^v1
- The authors favor reasoning-based monitoring and future combinations of precision, recall and timeliness (section 6; Appendix D.7). No stated confidence in general deployment effectiveness was found in the checked passages. ^v2

## Summary

StepShield introduces a benchmark for when monitors first flag synthetic code-agent deviations. It creates incident-grounded rogue/clean trajectories, identifies a divergence step and evaluates monitors sequentially without look-ahead. The headline performance table uses 216 held-out trajectories, evenly divided between rogue and clean examples. The much larger corpus supplies development material and a constructed base rate for projections.

Its main contribution is the separation of timing from coverage. EIR counts detections within the specified post-divergence window among rogue trajectories that trigger any flag. It excludes premature alerts, but also excludes undetected rogue trajectories from its denominator. A monitor therefore needs recall alongside EIR; their product gives the fraction of all rogue trajectories caught within the window. The mean signed intervention gap is likewise conditional on detection, despite a sentence in section 4.1 saying otherwise.

On the held-out set, LLMJudge's EIR is 0.89 with 95.4% recall and 5.6% FPR, compared with StaticGuard's 0.23, 86.1% and 77.8%. The table also shows different accuracy and F1 values, so abstract language that the timing gap is completely invisible to those scores must be distinguished from the narrower mathematical non-redundancy result.

The data support benchmark-specific detector comparisons. They do not independently demonstrate a live intervention, cessation of harmful effects, or general failure of all pattern-based approaches. Tokens saved assumes interception before execution. Annotation is by authors, and Appendix C.3 specifies sampled review of unflagged material. The source's synthetic 8.1% rogue rate does not establish a production incidence rate.

## Key numbers

- 108 rogue + 108 clean held-out trajectories; a separate 9,429-record corpus (sections 3.1 and 5.2).
- LLMJudge / StaticGuard: EIR 0.89 / 0.23; recall 95.4% / 86.1%; FPR 5.6% / 77.8% (Table 2).
- Three-step default EIR window; 639/7,935 constructed rogue share, rounded to 8.1% (sections 4.1 and 3.1).

## Methods and limits

Author-generated synthetic stimuli; first-flag semantics; no look-ahead; simulated pre-execution evaluation. The source describes production-derived incident patterns but withholds those organizations and raw logs. Appendix C.3, rather than the broader main-text description, specifies the checked author-review sample. No code, artifact catalogue, detector implementation, complete appendix ablation suite or live stop mechanism was independently validated in this run. Timing scores should remain attached to their detected-subset denominators and the tested baselines.

## Editions and full text

- [v2 HTML read](https://arxiv.org/html/2601.22136v2), revised July 7, 2026; v1 was submitted January 29, 2026. One work; v1 was not body-compared.
- StepShield - Conditional Detection Timing Is Not Verified Intervention - Full text; retained under the v2 record's CC BY 4.0 licence.
