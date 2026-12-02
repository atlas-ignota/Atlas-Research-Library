---
type: "source"
kind: "paper"
title: "EditLens: Quantifying the Extent of AI Editing in Text"
author: ["Thai, Katherine","Emi, Bradley","Masrour, Elyas","Iyyer, Mohit"]
issued: "2025-10-03"
publisher: "arXiv"
link: "https://arxiv.org/abs/2510.03154"
arxiv: "2510.03154"
tier: 2
bib: "verified"
license: "CC BY-NC-SA 4.0"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI text detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EditLens: Quantifying the Extent of AI Editing in Text

**Provenance.** Detector paper linked by the scan; v1 abstract, task definition, training and annotation sections read. Bibliographic helper title matched; arXiv's licence link verified.

**Who is behind it.** Pangram Labs with UMass Amherst and University of Maryland researchers; developers evaluate their own detector.

## Facts

- The target is magnitude of change after editing: "Our objective is not to attribute authorship" (§2.2, p. 3). Original task definition, 2025-10-03. ^f1
- The train/test/validation split contains "60k, 6k, and 2.4k" examples (§3.1, p. 4). Original synthetic corpus, same date; domains include product reviews, fiction, web/news and held-out email, not conference-review validation. ^f2
- The abstract reports "F1=94.7%" binary and 90.4% ternary classification (p. 1). Original benchmark results, same date; these are not false-positive rates for the ICLR scan. ^f3

## Views

- Authors propose graded detection to support policies allowing some editing. ^v1

## Summary

Human texts are AI-edited under varied prompts; similarity to originals supplies regression targets. At inference the model sees only the edited text. Annotation checks the proxy's agreement with perceived editing intensity.

## Key numbers

- See Facts; corpus split ordering is retained explicitly.

## Methods and limits

- Change magnitude and writing style do not establish who supplied scientific judgments. The later ICLR deployment uses five labels beyond the paper's headline binary/ternary results.
