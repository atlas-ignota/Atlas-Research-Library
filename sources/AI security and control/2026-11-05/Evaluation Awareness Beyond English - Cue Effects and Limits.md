---
type: "source"
kind: "paper"
title: "Evaluation Awareness Beyond English: Do LLMs Act Differently When Tested in Indic Languages?"
author:
  - "Garg, Trizal"
  - "Mitra, Sibayan"
  - "Karanjkar, Arya"
  - "Singh, Advait"
  - "Challa, Jagat Sesh"
  - "Sinha, Yash"
  - "Mehrotra, Siddharth"
  - "Kumar, Dhruv"
  - "Maliya, Pratham Yogish"
issued: "2026-10-15"
publisher: "arXiv"
arxiv: "2610.22333"
link: "http://arxiv.org/abs/2610.22333"
license: "arXiv perpetual non-exclusive license"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.22333v1"
written-by: "gpt-6"
---

# Evaluation Awareness Beyond English: Do LLMs Act Differently When Tested in Indic Languages?

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2610.22333v1. Source artifacts and independent replication were not audited.

## Who is behind it
An academic team evaluates model responses using an LLM judge and a native-speaker validation sample; shared prompts and translated versions are correlated observations.

## Facts
- Four instruction-tuned models, six languages, five cues and 399 underlying prompts produce 47,880 responses, with one greedy response per cell. Exact excerpt: "47,880 in total" (§3.1 Models, Tasks and Languages). As of 2026-11-05. Original source findings/account. ^f1
- Native-speaker agreement with the judge is κ=0.56 in Telugu; four prompts account for 46 of 68 disagreements. Exact excerpt: "four prompts account for 46 of the 68 disagreements" (§3.3 Judge validation). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Trizal Garg; Sibayan Mitra; Arya Karanjkar; Advait Singh; Jagat Sesh Challa; Yash Sinha; Siddharth Mehrotra; Dhruv Kumar; Pratham Yogish Maliya: Garg and colleagues argue that evaluations framed as explicit tests may not reflect everyday model behaviour in Indic-language use. (Abstract). ^v1

## Summary
The paper tests evaluation-context cues across four instruction-tuned models and English plus five Indic languages. Five cue conditions applied to 199 harmful and 200 benign underlying prompts yield 47,880 responses, with one greedy response per cell. Explicit test framing increases harmful-request refusal more than benign-request refusal, suggesting measured behavior depends on evaluation context. The authors account for shared prompts when discussing uncertainty and validate judge labels with native speakers. Telugu has substantially weaker agreement, with four prompts producing most disagreements. The results concern observed responses under controlled framing; they do not prove a persistent internal awareness state or deception. Translation choices, shared prompts, judge errors, excluded unusable examples and utility loss from additional benign refusals limit broader safety and deployment interpretations.

## Key numbers
- Four instruction-tuned models, six languages, five cues and 399 underlying prompts produce 47,880 responses, with one greedy response per cell.
- Native-speaker agreement with the judge is κ=0.56 in Telugu; four prompts account for 46 of 68 disagreements.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.

## 2026-11-06 — codex-1 — gpt-6

Archived Evaluation Awareness Beyond English - Cue Effects and Limits - Full text from https://arxiv.org/html/2610.22333v1. Preserved the source note's exact arXiv read edition, all supplied sections, references and appendices. Figures are represented by their original captions; graphics are omitted. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
