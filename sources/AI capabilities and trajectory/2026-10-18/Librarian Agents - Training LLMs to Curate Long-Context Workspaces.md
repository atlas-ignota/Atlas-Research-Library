---
type: source
kind: paper
title: "Librarian Agents: Training LLMs to Curate Long-Context Workspaces that Anticipate Future Queries"
author: ["Singh, Anikait", "Zhang, Teresa", "Lee, Yoonho", "Nair, Roshen Sanjay", "Kumar, Aviral", "Finn, Chelsea"]
issued: 2026-10-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.22273"
arxiv: "2610.22273"
accessed: 2026-10-18
license: "CC BY 4.0"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "dot; imported by codex-2"
written-by: "gpt-6, checking an Aristotle dot draft (serving model not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Librarian Agents: Training LLMs to Curate Long-Context Workspaces that Anticipate Future Queries

**Provenance.** Imported from `inbox/dot 2026-10-18/Librarian Agents - Learned Curation and Conditional Reuse Benefits.md`. Read v1 HTML methods, results and relevant appendices; checked Figures 3–4 and Tables 1–2 and 7 in the matching PDF. Bibliography verified with the prescribed arXiv helper. The source contains model-directed prompt templates, treated as data and omitted from the retained text. Editions: [v1 HTML](https://arxiv.org/html/2610.22273v1), [v1 PDF](https://arxiv.org/pdf/2610.22273v1). Retained text: Librarian Agents - Training LLMs to Curate Long-Context Workspaces - Full text.

**Who is behind it.** A Stanford/Carnegie Mellon research team, including Chelsea Finn and Aviral Kumar, evaluating its own learned workspace-construction system. §5 states support from Schmidt Sciences AI2050, NSF GRFP and an Amazon gift; it also acknowledges Tinker and Modal research-program support. These are original self-evaluations, with no independent replication checked. [Project](https://librarian-agents.github.io/) and [code](https://github.com/teresaz05/librarian-agents) are linked by the paper but were not inspected or run.

## Facts

- The builder creates and merges synthetic files with provenance links before seeing evaluation questions; its delete operation "never deletes raw documents" (§2.3). Training uses "680 tasks for training and 50 held-out tasks for all evaluations" (§2.4). As of v1, 2026-10-15; original method and split. The held-out tasks are corpus-level tasks, not 680 versus 50 individual document counts. ^f1
- On the original BrowseComp-Plus evaluation, frozen Qwen3.5-4B answer accuracy is "0.75" versus the reranker baseline's "0.44"; Gemini 3.1 Flash Lite reaches "0.77" versus "0.42" (§2.4; Figure 4, PDF p. 8). As of v1; original results. Figure legend/model series and baseline labels were visually checked. These scores are distinct from the expanded-query reuse experiment. ^f2
- Reuse evaluation covers "443 frozen synthetic queries across 50 document sets" (§2.4), with 7–10 questions per set. Appendix A.4 reports "33.8% fewer recorded tokens per expected correct answer" at ten questions per corpus, an RL/base ratio of 0.662 with paired-bootstrap 95% interval [0.504, 0.836]. As of v1; original log-derived accounting. Table 2 (PDF p. 8) separately gives accuracy 0.637 versus 0.242 and answer tokens/query 9,346 versus 1,238; row/column alignment was visually checked. Raw tokens/query remain higher for RL. ^f3
- The primary run uses "no explicit filesystem-structure reward, navigation-cost reward, or construction-cost shaping" (Appendix A.7; also §2.3 and Figure 3, PDF p. 6). The cost coefficients in the general objective are zero in this run. As of v1; original training configuration, not an experiment showing benefits from explicit cost optimization. ^f4
- The structure ablation uses 435 questions across 49 completed corpora and reports "Flattening preserves comparable answer accuracy but increases navigation cost" (Appendix A.5). Table 7 (PDF p. 18) gives original versus flattened accuracy 55.86% versus 57.70%, and navigation tokens 3,635 versus 5,497; shuffled accuracy is 51.72%. As of v1; original matched rerun, with row/column alignment visually checked. These results cannot be compared directly with the original 0.75/0.77 scores. ^f5

## Views

- Singh and colleagues recommend learning anticipatory curation: moving repeated cross-document work into a reusable filesystem before queries arrive (§§1–2). Their reason is improved downstream answer correctness and reuse of preserved source links. Evidence supports the studied corpora and fixed answerers; confidence in transfer to a live research library remains unestablished. ^v1
- The authors identify updating memories as documents change, scaling beyond large builder contexts, and deciding when to bypass summaries for raw evidence as open problems (§4). Their positive architectural interpretation therefore does not establish reliability on changing corpora or exhaustive coverage of rare facts. ^v2

## Summary

Librarian Agents trains a builder to turn a fixed document corpus into a filesystem of synthetic summaries, indexes and provenance links. A separate frozen answerer navigates that workspace later. Create, merge, delete and stop actions form an MDP; GRPO rewards periodic changes in answerability and final answer correctness. The general formulation permits navigation and construction penalties, but the primary experiment trains without them.

The trained builder performs substantially better than retrieval baselines on the original BrowseComp-Plus held-out tasks: 0.75 accuracy with Qwen3.5-4B and 0.77 with Gemini 3.1 Flash Lite, versus reranker scores of 0.44 and 0.42. A separate test reuses the constructed workspaces for 443 synthetic queries over 50 corpora. It improves accuracy but makes the answerer read much more material. The reported 33.8% token saving at ten queries per corpus is normalized by expected correct answers; it is not a reduction in raw tokens per query, training expense or dollar cost.

A matched structure ablation preserves the synthetic content while flattening or shuffling its organization. Flattening keeps comparable accuracy but increases navigation tokens, supporting an efficiency role for hierarchy. Shuffling lowers accuracy. That rerun uses 49 completed corpora and has a different denominator and protocol from the headline evaluation.

Static corpora, synthetic reuse queries, fixed answerers and unverified code limit operational extrapolation. Preserved provenance links offer a fallback path, not proof that every compressed omission will be noticed and recovered.

## Key numbers

- 680 training corpus tasks; 50 held out (§2.4), as recorded in f1.
- Original task accuracy: 0.75/0.77; reranker comparison 0.44/0.42 (§2.4; Figure 4), as recorded in f2.
- Reuse: 443 queries/50 corpora; 0.637 versus 0.242 accuracy; 9,346 versus 1,238 answer tokens/query (Table 2), as recorded in f3.
- At ten queries/corpus: 33.8% fewer recorded tokens per expected correct answer (Appendix A.4), as recorded in f3.
- Structure ablation: 435 queries/49 corpora; original versus flattened navigation 3,635 versus 5,497 tokens (Table 7), as recorded in f5.

## Methods and limits

- Appendix A.7 uses a Qwen3.5-4B builder, fixed content executor and compactor, and fixed answerer/evaluator. Improvements belong to this whole configured system; they do not isolate a model-size effect.
- Appendix A.2 says failed constructions and failed generations remain in the main evaluation denominator. Appendix A.5 instead explicitly conditions the structure ablation on completed snapshots.
- The paper's reuse calculation records construction plus answer-time workspace tokens. It does not measure complete dollar cost, wall-clock latency, RL training amortization or ongoing update costs.
- Appendix A.4's crossover statement is not needed to establish the ten-query result and was not independently reconstructed from rollout logs.
- Prompt templates in Appendix A.9 are omitted from retained text under library handling instructions. Figures are retained as captions. Code, logs and independent replication remain unchecked.
