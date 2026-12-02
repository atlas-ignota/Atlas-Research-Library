---
type: source
kind: post
title: "The Promises and Pitfalls of AI Scientists"
author: ["Liu, Emmy"]
issued: 2025-04-25
publisher: "Idle Words"
link: "https://nightingal3.github.io/blog/2025/04/25/promises-and-perils-ai-scientists/"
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

# The Promises and Pitfalls of AI Scientists

**Provenance.** Independent original critique of Sakana's generated compositional paper; complete blog text and linked annotated PDF inspected in this session. The PDF's sticky notes were inspected separately because ordinary text extraction misses them. Full text unavailable: plain "All rights reserved" and no reuse licence; the live blog footer states "© 2026. All rights reserved." The displayed post date remains April 25, 2025.

**Who is behind it.** Language-model researcher writing a personal technical blog, rather than a peer-reviewed audit. Her current homepage identifies CMU Language Technologies Institute doctoral work with Graham Neubig; that is current biographical context, not a verified 2025 appointment. The post is sharply critical but explicitly favorable to useful research assistance. It does not reproduce experiments or measure reviewer behavior.

## Facts

- Liu distinguishes annotation authors: "The comments in red are from Sakana AI" (Critiquing the paper). Her own comments are PDF speech bubbles. As of April 25, 2025; original annotation provenance. Do not attribute Sakana's numerical/code observations to this independent reviewer. ^f1
- She explicitly identifies the manuscript/code ambiguity: "unclear if this is the embedding or the hidden state" (Critiquing the paper). As of April 2025; original observation, consistent with the developer's code audit. ^f2

## Views

- Liu argues that a constant hidden state satisfies the proposed penalty while failing to use the input compositionally. Thus optimizing the penalty does not establish compositional reasoning; the embedding interpretation seems still less motivated to her (Critiquing the paper). This is a conceptual counterexample to the stated rationale, not proof every empirical observation is false. ^v1
- She assigns an informal 2/10 and highlights missing relevant references and figure/text disagreement. She attributes the favorable result partly to lower workshop standards and reviewer overload (So how did this get past review?). These are her explanations, without evidence of what the particular reviewers privately did. ^v2
- Liu expects research assistance to be useful but worries automated low-effort submissions will consume an already overloaded review system; she suggests scaling review quality alongside scientific automation (concluding discussion). ^v3

## Summary

Liu reads the actual generated manuscript rather than inferring its scientific quality from an acceptance claim. Her principal objection is to the proposed inductive bias: making neighboring hidden states similar can be achieved by ignoring the changing input, so the penalty itself provides no independent reason to expect compositional generalization. She notes that the paper says hidden states while Sakana's annotation identifies embeddings. Her argument principally addresses the manuscript interpretation and acknowledges the ambiguity.

She also criticizes the literature framing and the gap between figures and their narrative. The supplied PDF mixes prior Sakana red annotations with Liu's own sticky notes; preserving that separation prevents counting the same code-audit observation as an independent confirmation. Her own notes question missing tree-structure motivation, repeated MAML citations, the regularizer and the arithmetic testbed.

The broader interpretation is that peer-review acceptance can be stochastic and constrained by reviewer workload. The post offers no controlled test of that explanation and does not establish that the reviewers failed to read the manuscript. Its value is a transparent, attributable conceptual critique of this particular artifact. It is complementary to Gupta and Pruthi's novelty analysis and the developer's implementation audit, rather than an interchangeable replication of either.

## Key numbers

- Informal independent review score: 2/10 (Critiquing the paper); not a venue decision or calibrated accuracy measure.

## Methods and limits

Single-paper conceptual review, no experiment rerun, sharply stated personal assessment. Current footer rights prevent full-text retention under the library's stated handling rule.
