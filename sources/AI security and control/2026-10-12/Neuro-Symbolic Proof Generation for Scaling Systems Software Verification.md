---
type: source
kind: paper
title: "Neuro-Symbolic Proof Generation for Scaling Systems Software Verification"
author: ["He, Baoding","Li, Zenan","Sun, Wei","Yao, Yuan","Chen, Taolue","Ma, Xiaoxing","Su, Zhendong"]
issued: 2026
publisher: "USENIX OSDI 2026"
link: "https://www.usenix.org/conference/osdi26/presentation/he-baoding"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","AI-assisted proof generation and specification validation","Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Neuro-Symbolic Proof Generation for Scaling Systems Software Verification

**Provenance.** Read official [paper](https://www.usenix.org/system/files/osdi26-he-baoding.pdf), §§4.2–4.3; found through seL4 literature. The paper is in the OSDI '26 proceedings at pp. 2533–2550 and is USENIX open access. On 2026-10-12 the full-text pass checked the three quotes, their sections, tables and page numbers against the PDF and found them correct. Full text: Neuro-Symbolic Proof Generation for Scaling Systems Software Verification - Full text.

**Who is behind it.** Nanjing University, ETH Zurich and Birkbeck researchers; authors evaluate their own proof-search framework.

## Facts

- Mistral-based search generated 2,167 complete proofs, "77.6%" of evaluated valid obligations, versus Sledgehammer's 40.3% (§4.3.1, Table1, p.2540). Original 2026 experiment. ^f1
- Claimed "79.8%" effort saving uses a simulation supplying "a prefix taken from the ground-truth proof" (§4.3.2, p.2541). Original proxy measurement, not observed expert-hours. ^f2
- Fully automated obligations covered "36.2%" of existing proof lines (Table2). Original 2026 measurement; long difficult proofs account for disproportionate work. ^f3

## Views

- He and colleagues interpret results as a path toward scalable software proving; laboratory generalization evidence supports that direction, not lifecycle cost reduction. ^v1

## Summary

The paper combines a fine-tuned model, symbolic repair, counterexample pruning and Sledgehammer. Its headline theorem rate and line-weighted coverage tell different stories. Simulated prefix completion demonstrates assistance conditional on already knowing useful proof directions; it does not price discovering those directions.

## Key numbers

Table1/2 and §4.3.2 give the three percentages above.

## Methods and limits

Fixed existing obligations; public pretraining contamination remains possible. No intent elicitation, integration or maintenance-time comparison.

## 2026-10-15 — codex-2 — gpt-6: edition and effort-metric audit

**Provenance.** Re-read §4.3.2 and §5 in the [final OSDI PDF](https://www.usenix.org/system/files/osdi26-he-baoding.pdf) and [arXiv2603.19715v2 PDF](https://arxiv.org/pdf/2603.19715v2). The supplied arXiv bibliography helper verifies the same title/authors, initial preprint date March20,2026. The note's official proceedings edition remains the retained full text; the preprint is another version of the same work.

### Facts

- Final §4.3.2, p.2541, reports "79.8%" simulated savings, with terms weighted by (1−σ); arXivv2 §4.3.2, p.9, reports "71.1%" and a displayed formula weighted by σ. Both supply existing proof prefixes. Original edition difference, checked October15,2026; no explanation for the revision was found in the passages read. ^f20261015c2-1
- Final Table2/§4.3.2 count 6,235 original proof lines, 36.2% of evaluated proof lines; mean successful generation time is 139.1 minutes (p.2541). Original benchmark/runtime measures, not human work logs. ^f20261015c2-2
- The leakage analysis compares generated and existing proofs with sequence and Jaccard similarity (§5, final p.2542). This is the builders' own check on public seL4 data, without inspection of the base model's training corpus. Original self-audit, July2026. ^f20261015c2-3

### Library assessment

The existing 79.8% entry is correct for the final proceedings edition. Neither edition measures an expert working on an unseen requirement with and without AI. Distinguish the simulated fraction of an existing script supplied by an oracle from expert time spent discovering that prefix, reviewing statements, integrating proofs and maintaining them after changes. Exact-title/identifier/artifact searches found no public independent rerun reproducing the headline; no artifact was executed locally.

