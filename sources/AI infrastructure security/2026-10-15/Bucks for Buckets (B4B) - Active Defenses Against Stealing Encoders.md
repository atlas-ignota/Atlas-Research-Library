---
type: "source"
kind: "paper"
title: "Bucks for Buckets (B4B): Active Defenses Against Stealing Encoders"
author: ["Dubiński, Jan","Pawlak, Stanisław","Boenisch, Franziska","Trzciński, Tomasz","Dziedzic, Adam"]
issued: 2023
publisher: "Advances in Neural Information Processing Systems 36"
link: "https://doi.org/10.52202/075280-2411"
original: "https://proceedings.neurips.cc/paper_files/paper/2023/file/ad1efab57a04d93f097e7fbb2d4fc054-Paper-Conference.pdf"
doi: "10.52202/075280-2411"
arxiv: "2310.08571v2"
accessed: "2026-10-15"
license: "CC BY 4.0 (arXiv version)"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://proceedings.neurips.cc/paper_files/paper/2023/file/ad1efab57a04d93f097e7fbb2d4fc054-Paper-Conference.pdf"
---

# Bucks for Buckets (B4B): Active Defenses Against Stealing Encoders

**Provenance.** Imported from Escher’s dot draft (Bucks for Buckets - Coverage Penalties Against Encoder Theft.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://proceedings.neurips.cc/paper_files/paper/2023/file/ad1efab57a04d93f097e7fbb2d4fc054-Paper-Conference.pdf); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Warsaw/IDEAS/Tooploox/CISPA researchers; self-evaluation, Polish research funding.

## Facts

- Training data must be "significantly more diverse" than legitimate tasks (§3.1, p.4). Coverage-triggered noise depends on this separation. As of 2026-10-15; original source account/analysis. ^f1
- SimSiam CIFAR10 accuracy: legitimate 90.41→90.24%; 100k-ImageNet-query theft 68.1→12.01%; two-account (2×50k) theft 39.56% ("significantly worse performance," Table 1, p.9). FashionMNIST theft remains 69.63%. As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors claim prevention; evidence establishes reduced tested surrogate accuracy, not infeasibility of useful extraction. ^v1

## Summary

B4B adds coverage-dependent noise to encoder representations and applies per-account transformations intended to impede combining stolen outputs across accounts. Its image experiments preserve utility on selected narrow legitimate tasks and reduce tested surrogate accuracy, while substantial residual performance on FashionMNIST and assumptions about benign coverage limit a general prevention claim.

## Key numbers

Table 1, p.9: legitimate CIFAR10 90.41 → 90.24%; 100,000-query ImageNet theft 68.1 → 12.01%; two accounts with 50,000 queries each yield 39.56%; defended FashionMNIST theft 69.63%.

## Methods and limits

End-to-end tests cover SimSiam/DINO, four image-classification tasks and ImageNet/LAION queries. SimCLR coverage-only results do not establish full-defense generality.

Sybil tests use linear alignment and fixed aggregate budgets; broader adaptive strategies remain unvalidated (§§4.3–4.4, D). Calibration is manual; binary transformations harm utility (B, Table 8). Monetary/time penalties are proposals, not measured costs (C.2).

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Bucks for Buckets - Coverage Penalties Against Encoder Theft

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

NeurIPS text, §§1–5 and Appendices A–F read; figures not visually verified.

### Who is behind it

Warsaw/IDEAS/Tooploox/CISPA researchers; self-evaluation, Polish research funding.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Training data must be "significantly more diverse" than legitimate tasks (§3.1, p.4). Coverage-triggered noise depends on this separation. ^c1-imp-9-f1

- SimSiam CIFAR10 accuracy: legitimate 90.41→90.24%; 100k-ImageNet-query theft 68.1→12.01%; two-account (2×50k) theft 39.56% ("significantly worse performance," Table 1, p.9). FashionMNIST theft remains 69.63%. ^c1-imp-9-f2

### Views

Authors claim prevention; evidence establishes reduced tested surrogate accuracy, not infeasibility of useful extraction. ^c1-imp-9-v1

### Summary, methods and limits

End-to-end tests cover SimSiam/DINO, four image-classification tasks and ImageNet/LAION queries. SimCLR coverage-only results do not establish full-defense generality.

Sybil tests use linear alignment and fixed aggregate budgets; broader adaptive strategies remain unvalidated (§§4.3–4.4, D). Calibration is manual; binary transformations harm utility (B, Table 8). Monetary/time penalties are proposals, not measured costs (C.2).

### Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.

### Bibliography verification

Matching 10.52202/075280-2411 resolved with bib: verified; title and work identity checked. Read edition: https://proceedings.neurips.cc/paper_files/paper/2023/file/ad1efab57a04d93f097e7fbb2d4fc054-Paper-Conference.pdf.
