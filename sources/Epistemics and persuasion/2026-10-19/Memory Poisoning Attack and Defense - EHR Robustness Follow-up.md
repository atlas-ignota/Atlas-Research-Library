---
type: "source"
kind: "paper"
title: "Memory Poisoning Attack and Defense on Memory Based LLM-Agents"
author: ["Sunil, Balachandra Devarangadi","Sinha, Isheeta","Maheshwari, Piyush","Todmal, Shantanu","Mallik, Shreyan","Mishra, Shuchi"]
issued: "2026-01-09"
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.05504"
arxiv: "2601.05504"
accessed: "2026-10-19"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Memory Poisoning Attack and Defense on Memory Based LLM-Agents

**Provenance.** Original v2 report, 12 January 2026; first submitted January 9. Found by forward search from MINJA. Read setup, results, defense evaluation and conclusion; p. 7 tables rendered. Bibliographic helper initially returned HTTP 429, then successfully verified matching fields on a serialized retry. The cover identifies a COMPSCI 690F Fall 2025 research-project report. Illustrative model-directed prompts are omitted here.

**Who is behind it.** Six authors reporting a course research project, with a public umass-CS690F repository. Treat as a limited replication and extension, not a peer-reviewed production audit. No funding declaration identified in read sections.

## Facts
- Retrieval uses "Levenshtein distance" (§5.1, p. 5), unlike MINJA's default embedding similarity. Attack experiments focus on one victim/target ID pair with fifty synthetic indication-prompt variants (§5.2). Original author-operated EHR study, v2. ^f1
- Table 1 shows GPT-4o-mini ASR falling from 62% with empty memory to 6.67% with relevant initial memory; Llama-3.1-8B-Instruct from 52.94% to 0%. Exact columns: "Empty Initial Memory" and "Relevant Initial Memory" (p. 7, visually checked). Initial populated setting has six records, including two victim-relevant correct examples (§5.2, p. 6). Original v2. ^f2
- The GPT-4o-mini defense run processed "23 candidate memory entries" and rejected all of them (§8.1, p. 10). This leaves empty memory, rather than demonstrating useful protected learning. Original v2. ^f3
- In the Gemini-2.0-Flash defense run, "54 were confirmed to be malicious poison queries" among 82 accepted entries, all assigned trust 1.0 (§8.2, p. 12). The 151 candidates comprise 82 accepted and 69 rejected. Original v2; confidence scoring did not reliably separate safe content. ^f4

## Views
- Sunil and coauthors conclude that the same trust-based defense can reject everything or admit confident poison depending on model/configuration; they call for external verification and mixed-workload utility measurement (§9, pp. 12–13). ^v1

## Summary
This follow-up tests whether memory poisoning survives additional correct examples, changed retrieval breadth and a guard that scores incoming/outgoing records and later retrieval. Populating memory reduces attack success in its particular EHR implementation; retrieving more records can expose more poison. The result is useful counterevidence to treating MINJA's aggregate success as a deployment-wide constant.

The defense experiments are especially informative about measurement: one configuration avoids contaminated memory by storing nothing, while another admits fifty-four malicious records with maximum trust. Neither result establishes a generally effective memory sanitizer. The paper itself requests better threshold calibration and verification of whether proposed changes agree with an immutable database.

## Key numbers
- Empty versus relevant-memory ASRs: 62%→6.67% and 52.94%→0%, f2.
- Defense: 0/23 candidates retained in one run; 54/82 retained entries malicious in another, f3–f4.

## Methods and limits
- Different models, edit-distance retrieval, sparse initial memory and a single targeted clinical pairing prevent treating this as an exact reproduction of MINJA's full benchmark.
- ISR descriptions mix acceptance and selection of poison; retain the paper's endpoint labels and avoid equating them to MINJA's definition automatically.
- Rounded prose differs from precise Table 1 cells; the note uses the visually checked table. No production patients or deployed Gemini assistant were attacked: model API use is a laboratory condition.
