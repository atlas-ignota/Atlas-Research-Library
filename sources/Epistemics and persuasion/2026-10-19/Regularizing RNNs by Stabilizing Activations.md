---
type: source
kind: paper
title: "Regularizing RNNs by Stabilizing Activations"
author: ["Krueger, David", "Memisevic, Roland"]
issued: 2015-11-26
publisher: "arXiv"
link: "https://arxiv.org/abs/1511.08400"
arxiv: "1511.08400"
accessed: 2026-10-19
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Regularizing RNNs by Stabilizing Activations

**Provenance.** Followed the original work cited in Gupta and Pruthi's Sakana novelty critique. Narrow reading: v7, April 26, 2016, introduction and §2.1.1/Table 3 in PDF and aligned arXiv HTML, not a full replication or literature review. Bib verified; ICLR 2016 edition identified on the document. Keep all versions under this note.

**Who is behind it.** University of Montreal recurrent-network researchers; original method and ablation authors, rather than a later critic summarizing the formula.

## Facts

- Their proposed method penalizes "the squared distance between successive hidden states’ norms" (abstract, p. 1). The introduction contrasts it with keeping the representation constant: "only its norm" (p. 1). As of v7, 2016; original distinction between stabilizing a vector's norm and keeping the vector itself constant. ^f1
- They "compare 8 alternatives to the norm-stabilizer cost" (§2.1.1, p. 3). Table 3 (p. 3) includes a squared successive-hidden-state-difference ablation separately from the squared difference of norms. The aligned HTML confirms the formula columns; no table performance values are transcribed here. As of v7; original ablation record. ^f2

## Views

- Krueger and Memisevic judge the norm-stabilizer best among their tested costs while calling some alternatives promising (§2.1.1). This supports the narrow prior-art comparison; it is not an original evaluation of Sakana's later arithmetic/embedding implementation. ^v1
