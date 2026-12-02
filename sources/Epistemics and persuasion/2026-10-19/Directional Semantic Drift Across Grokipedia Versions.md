---
type: "source"
kind: "paper"
title: "Directional Semantic Drift Across Grokipedia Versions: A Diffusion-Manifold Analysis"
author: ["Batzdorfer, Veronika","Tölkes, Oliver"]
issued: "2026-05-25"
publisher: "Proceedings of the 18th ACM Web Science Conference 2026"
link: "https://doi.org/10.1145/3795766.3799761"
doi: "10.1145/3795766.3799761"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Grokipedia sourcing, framing and correction"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Directional Semantic Drift Across Grokipedia Versions: A Diffusion-Manifold Analysis

**Provenance.** Peer-reviewed six-page ACM WebSci paper found through forward literature search. Read publisher-edition PDF from KIT’s repository, including limitations; DOI metadata verified. Open copy: https://publikationen.bibliothek.kit.edu/1000194450/183789971 .

**Who is behind it.** Batzdorfer lists Karlsruhe Institute of Technology; Tölkes is an independent researcher. This is a method-focused observational comparison using embeddings and a narrow political-salience proxy, not a general claim-verification study.

## Facts

- Original temporal collection: Wikipedia and Grokipedia city articles were retrieved on "October 30, 2025" and "December 8, 2025", corresponding to Grokipedia v0.1 and v0.2 (§3.1, p. 327). ^f1

- Original sample: 1,387 matched cities, 986 in the United States and 401 in Germany (§3.1, p. 327). In that sample, "174 articles" had Wikipedia-adaptation notices in v0.1 and "none in v0.2" did (same section). This measures observed attribution labels across two snapshots. ^f2

- Original operational measure: the political-content classifier targets "refugees, asylum or municipal shelter policy" (§3.2.2, p. 328). That is a limited municipal-policy salience measure, not a left/right ideology score. ^f3

## Views

- Batzdorfer and Tölkes find associations between semantic change, article length and their political-content score. They interpret disappearing attribution plus semantic change as consistent with generative replacement, while acknowledging that prompting and separate attribution-policy changes cannot be disentangled (Discussion, p. 330). ^v1

## Summary

The paper offers a rare comparison across versions rather than a single launch snapshot. It constructs sentence-centroid embeddings and diffusion-map representations, with regression analyses of cross-platform and within-city change. The authors argue that abundant documentation can permit selective elaboration, while an update can bring sparse-coverage city descriptions closer to Wikipedia.

Those causal mechanisms remain interpretations. The authors cannot isolate retrieval changes from prompts, filters or fine-tuning, and embeddings do not establish accuracy or neutrality. Attribution loss is a concrete lineage observation that can be recorded without equating semantic distance with falsehood. The method also has reporting issues worth resolving before reusing effect sizes: the stated full matched corpus differs from the smaller figure sample, and the text describes a US population range inconsistent with its own cited 2013 top-1,000-city frame. This note therefore retains documented collection dates and attribution counts rather than transcribing regression coefficients or directional angles.

## Key numbers

- 1,387 matched city entries: 986 US / 401 Germany (§3.1, p. 327).
- 174 Wikipedia-adaptation labels in v0.1 / zero in v0.2 in this sample (§3.1).
- Snapshots October 30 and December 8, 2025 (§3.1).

## Methods and limits

Observation rather than randomized update intervention; narrow topic and two countries; political salience restricted to asylum/refugee policy. The authors explicitly say embedding validity for factual accuracy and neutrality requires further study (p. 330). Tables were not used for numerical effects; figure and regression subset denominators warrant checking in the released code.
