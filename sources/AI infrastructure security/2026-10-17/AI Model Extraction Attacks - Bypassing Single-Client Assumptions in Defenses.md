---
type: source
kind: paper
title: "AI Model Extraction Attacks: Bypassing Single-Client Assumptions in Defenses"
author: ["Schwarzer, Maxime", "Loevenich, Johannes F.", "Sánchez, Gustavo", "Holz, Laurin", "Möhlenhof, Thies", "Hürten, Tobias", "Lopes, Roberto Rigolin F.", "Hagenmeyer, Veit"]
issued: 2026-06-02
publisher: "arXiv"
arxiv: "2606.03381"
link: "https://arxiv.org/abs/2606.03381"
edition: "arXiv v1; paper reports presentation at ICMCIS, May 12–13, 2026"
license: "CC BY 4.0"
tier: 2
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Model Extraction Attacks: Bypassing Single-Client Assumptions in Defenses

**Provenance.** Independently authored distributed-PRADA experiment, found through adaptive/multi-client searches. Read arXiv v1; Tables I–II and adjacent figures visually checked. Helper verifies the bibliography; the HTML confirms CC BY 4.0.

**Who is behind it.** Thales CortAIx, Karlsruhe Institute of Technology and German university researchers. They develop the CerberusAI framework and motivate the work through military/critical-infrastructure security. Independent of PRADA's authors, but not an independent audit of their own framework implementation.

## Facts

- Test configuration: MNIST CNN teacher with 98.4% accuracy; MI-FGSM, ε=.3, sixty iterations; "Query Budget" 2,500 attack calls; PRADA δ=.90; minimum fifty requests per identity (Table I, PDF p.6, visually checked). A student architecture and achieved student accuracy/fidelity are not reported. Original experiment, as of 2026-06-02. ^f1
- Spreading the attack across 400 round-robin identities yields 0% recall/F1: "Statistical analysis is not initiated for any of the clients." (§VI-B2, p.6). Each identity makes approximately six or seven attack queries, below the configured fifty-request minimum. One-client comparison reports precision 100%, recall 46.2%, F1 63.2% (Table II). Original simulated multi-identity test, 2026-06-02. ^f2
- Their global aggregation variant reports precision 100%, recall 83.1%, "F1-score" 90.8%; adding 99% benign traffic produces precision 1.0%, recall 99.3%, F1 2.0% (Table II, visually checked). These are detector/alarm metrics, not student-performance reductions or observed user blocking. Original experiment, 2026-06-02. ^f3

## Views

- Schwarzer and colleagues recommend identity-independent stateful defence, arguing that local minimum-sample thresholds make distributed attackers invisible. Their global-mixing test shows another weakness of the tested statistical variant, rather than proving every aggregate detector unusable. ^v1

## Summary

This paper directly implements the multi-client concern PRADA originally conceded. Dividing a fixed attack budget across enough identities prevents any local stream from reaching the detector's statistical minimum. Global aggregation restores visibility in one setup but loses alarm precision when benign traffic dominates.

The result addresses simulated identity splitting, not the operational difficulty of buying accounts, avoiding provider linkage or sustaining collection after bans. Critically, it omits the quality of the extracted model. Zero detection therefore does not by itself establish successful useful distillation.

Implementation and reporting concerns lower evidentiary weight. The paper describes original PRADA as examining inter-request intervals, whereas the original uses input-space distances. Its fifty-request minimum and δ=.90 differ from the original. The scenario-one graph shows cumulative false positives despite Table II reporting perfect precision; the table is retained as the authors' report, not independently validated performance.

## Key numbers

- 2,500 attack calls/400 identities; approximately six–seven calls each (Table I; f1–f2).
- Distributed recall/F1 0/0%; mixed global precision/recall/F1 1.0/99.3/2.0% (Table II; f2–f3).

## Methods and limits

No production accounts, enforcement study, model-quality endpoint or matched legitimate-loss experiment. Metrics/figure discrepancy and PRADA implementation differences require code-level replication before operational inference.
