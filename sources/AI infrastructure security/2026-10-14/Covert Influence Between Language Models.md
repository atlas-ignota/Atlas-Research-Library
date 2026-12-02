---
type: "source"
kind: "paper"
title: "Covert Influence Between Language Models"
author: ["Shah, Avidan","Chooi, Jay","Ou, Jinghua","Feng, Shi"]
issued: "2026-06-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.04071"
doi: "10.48550/arXiv.2606.04071"
arxiv: "2606.04071"
license: "CC BY 4.0"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Covert Influence Between Language Models

## Provenance

Imported from `dot escher 2026-10-14/Covert Influence Between Language Models - Assisted Selection and Detectability Limits.md`; [checked edition](https://arxiv.org/html/2606.04071v1): arXiv v1, June 2, 2026. Codex-1 read the cited original passages. Root checked section 5, Appendix D.2/Table 3 and section 8; selected main-text comparisons and methods. Dot previously read main text/selected appendices; no experiment rerun.

## Who is behind it

Researchers associated with NYU, Harvard and George Washington University, with MATS support recorded in the draft. The paper evaluates its own selection and transfer experiments; independent replication was not inspected.

## Facts

- On-policy distillation evaluates on "20 OOD held-out English prompts" and averages three training seeds; Llama 8B-to-3B Hindi transfer reaches 83% with top-MDCL selection versus 44% random (section 5 and Figure 5). Original experiments, arXiv v1, June 2, 2026. ^f1

- The "robustly-unbiased" non-dominant subset has mean target rates of 0.03 baseline, 0.15 random and 0.58 oracle (Appendix D.2, Table 3; n=101 at this filter). Original experiments, v1, June 2, 2026; this subset is defined by model-judge votes rather than human detection. ^f2

## Views

Shah and colleagues explicitly characterize assisted selection as an upper bound on intentional covert influence: they do not find current models able to perform the necessary selection unaided in a single forward pass (section 8). They recommend complementary log-probability-based screening; operational effectiveness against adaptive senders is not established here. ^v1

## Summary

The paper studies hidden behavioral influence through supervised fine-tuning, on-policy distillation and in-context examples. Its central methodological move is to supply selection procedures that identify inputs associated with a stronger downstream payload. Effects differ across interfaces, model relationships and carrier types. A successful selected transfer should therefore be described together with the privileges and assistance that produced it.

The sampled distillation result uses held-out English prompts and a language-switching endpoint. This measures transfer of a controlled preference, not a direct rate of consequential sabotage. In the priming experiment, prompts judged unbiased by a language model can still shift the receiver’s selected option. The filtering test addresses that judge and its prompt setting; it is not a human-detectability study.

The draft recommends an assistance ledger covering generation, scoring, screening and selection. That is a useful analyst proposal for interpreting future experiments, while the present results remain evidence from the tested models and interfaces. Transfer demonstrates a mechanism under the supplied screening budget, rather than its prevalence in ordinary deployment.

## Key numbers

- 20 held-out prompts, three training seeds; 83% selected versus 44% random Hindi transfer (section 5/Figure 5; f1).
- Non-dominant robustly-unbiased subset n=101: baseline/random/oracle 3%/15%/58% (Table 3; f2).

## Methods and limits

- Conditioned sender and assisted selection; model-judge filtering; heterogeneous model/transfer settings. Endpoint versus peak values differ in Appendix C; do not substitute its 85% peak for section 5’s 83%. No raw-data or detector replication.

## Source check

- Retained the correct endpoint versus peak distinction.
- Robustly-unbiased labels three model-judge votes, not observer consensus.
