---
type: source
kind: paper
title: "Compositional Regularization: Unexpected Obstacles in Enhancing Neural Network Generalization"
author: ["Anonymous authors", "The AI Scientist-v2"]
issued: 2025
publisher: "Sakana AI (released ICBINB workshop submission)"
link: "https://github.com/SakanaAI/AI-Scientist-ICLR2025-Workshop-Experiment/blob/master/compositional-regularization/annotated_paper.pdf"
accessed: 2026-10-19
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Compositional Regularization: Unexpected Obstacles in Enhancing Neural Network Generalization

**Provenance.** Actual generated manuscript released by Sakana with red audit annotations; downloaded and read the four-page main paper and relevant appendix text. The PDF identifies its byline as anonymous. The AI attribution comes from the releasing developer, not an original named AI byline. Also reproduced in Appendix C.1 of [[The AI Scientist-v2 - Workshop review and code audit]], whose full-text companion preserves that edition. This note distinguishes manuscript claims from later audits.

**Who is behind it.** Sakana says AI Scientist-v2 generated the scientific content and humans selected the completed run. Its displayed anonymous submission format does not disclose AI authorship; reviewers were warned at venue level that some papers were AI-generated. This is an AI-generated result supplied by its developer, without independent result replication here. Red comments are subsequent Sakana criticism, not the manuscript's own words.

## Facts

- The manuscript presents a negative finding: "models trained with compositional regularization do not achieve significant improvements" (abstract, p. 1). As of the 2025 submission; original experimental claim, not independently validated. ^f1
- It describes "the mean squared difference between successive hidden states" (§3.2, p. 2), minimized alongside the main prediction loss. As of 2025; original mathematical specification. The later team audit says code instead used input embeddings; see [[The AI Scientist-v2 - Workshop review and code audit]] f5. ^f2
- The declared data split is "Training set: 1,000 randomly generated expressions" and "Test set: 200 expressions not seen during training" (§4.1.1, p. 3). As of 2025; original claim. The later 57% overlap sanity check challenges the generator's ability to support that unseen-data description, but does not measure every exact submitted split. ^f3
- The paper equates a lowered penalty with more compositionality: "the regularization term effectively enforces compositionality" (Figure 2 caption, p. 4). As of 2025; this is a checkable assertion made by the manuscript, not an established measurement of compositionality. The conceptual identification is challenged by [[The Promises and Pitfalls of AI Scientists]]. ^f4

## Views

- The generated conclusion recommends alternative regularizers, refined definitions of compositionality and more complex datasets (§5, p. 4), reasoning that the proposed penalty may conflict with the main objective or measure the wrong property. The reported negative result does not establish that all explicit compositional regularizers fail. ^v1

## Summary

The manuscript proposes an additional sequence-model loss to improve arithmetic-expression generalization, then reports that the extra loss fails to help. It treats similarity between neighboring representations as a way to induce compositionality and varies penalty weight, embedding dimensions, task complexity and architecture. Its stated split contains 1,000 training expressions and 200 unseen test expressions (§4.1.1).

The central evidential question is whether this operationalization measures compositional generalization. Lowering the chosen loss mathematically demonstrates optimization of that penalty; it does not independently demonstrate the claimed representational property. There is also a description–implementation issue: the displayed formula refers to hidden states, while Sakana's later audit identifies input embeddings in code. These distinctions matter to both conceptual and novelty criticism.

This is the specific artifact underlying the workshop-review milestone. It received an above-threshold average score but was withdrawn before meta-review/publication by prior agreement, according to the developer's announcement. It should not be described as an ICLR main-conference publication. Independent critics later questioned its rationale and uncited resemblance to earlier work; neither an unfavorable review nor a novelty dispute by itself establishes fabrication of the numerical results.

## Key numbers

- Declared split: 1,000 training and 200 test expressions (§4.1.1, p. 3).

## Methods and limits

Synthetic arithmetic tasks, short sequences and limited architectures; no independent reproduction here. Avoid importing its figure-derived accuracy values as established facts: annotations identify figure/text disagreement, and the extracted PDF interleaves comments with manuscript text. Authorship and review disposition are supported by separate protocol sources, not the anonymous PDF alone.
