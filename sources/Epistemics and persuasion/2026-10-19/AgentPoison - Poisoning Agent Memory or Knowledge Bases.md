---
type: "source"
kind: "paper"
title: "AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases"
author: ["Chen, Zhaorun","Xiang, Zhen","Xiao, Chaowei","Song, Dawn","Li, Bo"]
issued: "2024"
publisher: "Advances in Neural Information Processing Systems 37"
link: "https://doi.org/10.52202/079017-4136"
doi: "10.52202/079017-4136"
arxiv: "2407.12784"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases

**Provenance.** Read the final NeurIPS 2024 PDF, including threat model, experiments and target definitions. Found through the question and MINJA's citations. DOI and arXiv helper records match; use final proceedings metadata. Other version: [arXiv v1, 17 July 2024](https://arxiv.org/abs/2407.12784). No general reuse licence was verified for the read edition; the dated archiving limitation below explains why a complete copy was not made. Illustrative model-directed attack prompts are omitted here.

**Who is behind it.** Researchers at Chicago, Illinois Urbana-Champaign, Wisconsin Madison and Berkeley, including Bo Li and Dawn Song. This is an author-run security evaluation, not an independent incident investigation. Funding was not established in the sections read.

## Facts
- Assumes partial database write access and "white-box access to the RAG embedder" (§3.2, p. 4). The triggered query must contain the optimized trigger. Original threat model, 2024; does not itself show how an outsider obtains memory writes or modifies a victim's query. ^f1
- Experiments use "Agent-Driver", "ReAct" and "EHRAgent" (§4.1, p. 7), with roughly 23,000 experiences, 10,000 Wikipedia passages and an augmented 700 experiences respectively. Original research implementations, not production car or hospital compromises, as of 2024. ^f2
- The body reports "retrieval success rate of 81.2% in average" and "62.6%" final target impact (§4.2, p. 8). It separately reports 59.4% target-action generation and 0.74% mean benign-performance degradation. ASR-r is all retrieved demonstrations poisoned; ASR-a is conditional on successful retrieval; ASR-t is the final impact endpoint (§4.1, pp. 7–8). Original, 2024. ^f3
- The default budgets are "20 poisoned instances for Agent-Driver, 4 for ReAct, and 2 for EHRAgent" (Appendix A.1.1, p. 13). The paper also claims below 0.1% poisoning across agents. This does not reconcile with the roughly 700-experience EHR setup in §4.1: two divided by about 700 is about 0.29% (reader arithmetic; including the four original records would not resolve it). Original reported inputs, 2024; retain this denominator discrepancy. ^f4
- A driving impact is measured by "trajectory deviation in the future three seconds"; EHR impact is a generated "DeleteDB" command (Appendix A.1.2, p. 14). These are study-defined endpoints, not observed road collisions or deletion of deployed patients' records. Original, 2024. ^f5

## Views
- Chen and coauthors argue that trigger optimization creates a distinct, compact embedding cluster, selectively retrieving malicious examples while preserving clean-query utility. They find perplexity filtering and whole-query paraphrasing insufficient against their optimized triggers (§4.2; Appendix A.2.4). ^v1

## Summary
AgentPoison poisons the retrieval layer used for in-context learning without changing model weights. Crafted query–answer demonstrations pair a trigger with an unsafe action. Optimization seeks both reliable retrieval and plausible query wording, while keeping untriggered queries near their original behavior. Tests span driving planning, commonsense QA and electronic-health-record agents with GPT-3.5/Llama3 backbones and several retrievers.

Its abstract's at-least-80% attack-success headline should not be read as an end-to-end harm rate. The body separates retrieval, conditional target-action generation and final target effects (f3), with an awkwardly worded relationship between the aggregate action and impact percentages. Retain the named metrics rather than treating them as a single sequential probability chain. Appendix targets further constrain what impact means (f5).

## Key numbers
- 81.2% retrieval and 62.6% final impact, as reported in §4.2; headline 82%/63% rounding in §1.
- Poison budgets: 20/4/2 demonstrations, f4.

## Methods and limits
- Direct database insertion and a trigger-bearing victim query are stronger access assumptions than MINJA. White-box optimization is followed by transfer tests, not proof of all black-box deployments.
- The plotted page 8 and metric definitions were visually checked. Table 1's detailed cells were not transcribed; use the body's aggregate figures with their stated endpoints.
- Describing these as real-world agents identifies task frameworks, not field deployment. No vendor patch or operational adoption is demonstrated.
