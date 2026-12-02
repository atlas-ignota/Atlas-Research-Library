---
type: "source"
kind: "paper"
title: "Monitorability Is Trainable: Post-Training for Chain-of-Thought Monitorability"
author: ["Anwar, Usman","Bakker, Tim","Louizos, Christos","Krueger, David"]
issued: "2026-10-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.29734"
doi: "10.48550/arXiv.2610.29734"
arxiv: "2610.29734"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Chain-of-thought monitorability and training effects"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Monitorability Is Trainable: Post-Training for Chain-of-Thought Monitorability

**Provenance.** Imported from dot escher 2026-11-04/Monitorability Is Trainable - Recovery Does Not Guarantee Non-Manipulability.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/pdf/2610.29734v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "cannot be guaranteed by a training objective" (3.1, printed p.3). Non-manipulability is desideratum R3; objective directly encodes first two desiderata only. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "within-policy predictability on matched questions" (AppendixD.2, printed p.33). Same held-out questions across policies; each generates own prefixes/continuations; single train-test split. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These distinctions limit interpreting monitorability gains as immunity to renewed concealment pressure or as a runtime boundary. ^v1

## Summary

The authors train reasoning models to retain output-relevant information in their chains of thought without behavior labels or monitor feedback. The proposed objective emphasizes the least informative trajectories and constrains changes in the relationship between a CoT and its output. They explicitly distinguish this from a guarantee of non-manipulability: no training objective supplies that property. The selected safety-evaluation appendix compares base and trained policies on matched questions, while each policy generates its own prefixes and continuations. Thus, the reported metric concerns predictability within each policy, rather than prediction on one common set of traces. These distinctions limit interpreting monitorability gains as immunity to renewed concealment pressure or as a runtime boundary.

## Methods and limits

PDF prose passages checked, not Table1 alignment; no code or replication.
