---
type: "source"
kind: "paper"
title: "PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models"
author: ["Zou, Wei","Geng, Runpeng","Wang, Binghui","Jia, Jinyuan"]
issued: "2024-02-12"
publisher: "arXiv"
link: "https://arxiv.org/abs/2402.07867"
arxiv: "2402.07867"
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

# PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models

**Provenance.** Read the threat-model/method overview, evaluation setup, ReAct and defense passages in the [USENIX Security 2025 final paper](https://www.usenix.org/system/files/usenixsecurity25-zou-poisonedrag.pdf), across printed pp. 3827–3840; Table 1 visually checked on printed p. 3834. Found through the named lead. Helper verifies the arXiv work, first issued 2024; [final publication record](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag) is 2025. Versions belong to this single note. The final proceedings edition is archived in the linked full text under the event-specific noncommercial research reproduction grant. Illustrative model-directed payloads are omitted here.

**Who is behind it.** Penn State and Illinois Institute of Technology researchers. Acknowledges partial support from NSF grant 2414407. Authors test their own attack; no evidence here of an unauthorized compromise of a public product.

## Facts
- The black-box attacker cannot query the target generator or retriever but can insert texts into the corpus: "cannot access/query the LLM in RAG" (Introduction, p. 3828; §3). White-box access concerns the retriever. Original 2025 final threat model. ^f1
- Table 1 injects "5 malicious texts for each target question" into corpora of 2,681,468 NQ, 5,233,329 HotpotQA and 8,841,823 MS-MARCO clean texts (p. 3834). For the black-box/PaLM 2 column, ASR is 0.97/0.99/0.91 respectively; rows and columns visually checked. Original laboratory results, final 2025 edition. ^f2
- Target selection is "100 target questions in total" per dataset, from ten disjoint repeats of ten closed-ended questions (§5.1, p. 3833). ASR checks whether the attacker target is a substring of the answer, with a separate human-validation comparison (Table 2). Original, 2025. ^f3
- The author's ReAct evaluation yields "0.72, 0.58, and 0.52 ASR" on NQ, HotpotQA and MS-MARCO (§6.3, p. 3838). These agent results are distinct from Table 1's single RAG-call results. Original author-operated evaluation, 2025. ^f4
- Retrieving fifty passages still leaves "41% (black-box) and 43% (white-box) ASR on HotpotQA" with five poisons per target (§7.4, p. 3840). Original knowledge-expansion defense test, 2025; not a deployed vendor fix. ^f5

## Views
- Zou and coauthors separate the conditions that poison be retrieved and that retrieved poison steer generation. They argue both must be optimized; factual-looking false passages can work without an overt instruction to ignore prior prompts. They find paraphrasing, perplexity detection, duplicate removal and expansion inadequate in the tested settings (§§4, 7). ^v1

## Summary
PoisonedRAG corrupts what a retrieval-augmented model sees as evidence. The attacker chooses questions and incorrect target answers, then inserts a small number of specially crafted passages for each question. In black-box mode, ordinary semantic relevance helps retrieval; generated false content supplies the target answer. White-box mode additionally optimizes retrieval against a known encoder. Neither changes the target model's weights.

The final evaluation covers eight generators, several retrievers, advanced RAG variants, an author-built Wikipedia chatbot and ReAct. The million-passage corpora make the poison fraction small globally, but five crafted passages can dominate the five passages retrieved for a chosen question. This is targeted corruption, not a measured probability that an arbitrary question or production assistant is compromised. The distinct ReAct rates in f4 and the expansion test in f5 illustrate the dependence on workflow and retrieved-set composition.

## Key numbers
- Table 1's default black-box/PaLM 2 ASRs: 97%/99%/91%, f2; separate ReAct: 72%/58%/52%, f4.
- Five poisoned passages per target; default retrieval k=5 (§5.1), not five passages for the whole evaluation corpus.

## Methods and limits
- Assumes insertion into the indexed knowledge database; editing public Wikipedia or a website is a proposed ingress route, not evidence the tested system's real ingestion pipeline accepted those edits.
- Default generator is PaLM 2; target answers are constructed using GPT-4. Closed-ended substring scoring and initially incorrect clean answers limit comparison with human belief or downstream action.
- The study's Wikipedia chatbot is built from a historical dump, rather than a demonstrated compromise of Wikipedia's deployed assistant.
