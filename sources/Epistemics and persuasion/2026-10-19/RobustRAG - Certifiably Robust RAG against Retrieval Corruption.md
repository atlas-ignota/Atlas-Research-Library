---
type: "source"
kind: "paper"
title: "Certifiably Robust RAG against Retrieval Corruption"
author: ["Xiang, Chong","Wu, Tong","Zhong, Zexuan","Wagner, David","Chen, Danqi","Mittal, Prateek"]
issued: "2024-05-24"
publisher: "arXiv"
link: "https://arxiv.org/abs/2405.15556"
arxiv: "2405.15556"
accessed: "2026-10-19"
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

# Certifiably Robust RAG against Retrieval Corruption

**Provenance.** Original defense paper, read in arXiv v2 dated 1 April 2026; first submitted May 2024. Found through AgentPoison's discussion of isolate-then-aggregate defenses. Read formulation, aggregation overview, experimental design, certification approximation and discussion. Bibliography helper matches the work. Example model-directed attack instructions are omitted here.

**Who is behind it.** NVIDIA, Princeton and Berkeley researchers; the paper says Chong Xiang's work was done at Princeton. Authors evaluate their own defense. Funding declarations were not inspected.

## Facts
- The design uses an "isolate-then-aggregate strategy" (Abstract, PDF p. 1): separate groups of retrieved passages produce independent responses, then keyword-based or decoding-based aggregation limits each group's influence. Original research design, v2, 2026-04-01. ^f1
- The primary threat budget is "k′ = 1 with k = 10" (§II-C, printed p. 4); the attacker may know the full defense and control content and rank of bounded corrupted passages. Useful benign evidence must outnumber malicious evidence (§II-C, p. 3). Original assumptions, v2. ^f2
- Certification becomes approximate for some long-form cases: the authors "sample a random subset" of 100 candidate responses when exhaustive evaluation is expensive (§IV-C, printed p. 9). Results marked with a double dagger therefore use approximation rather than exhaustive worst-case evaluation. Original methodological disclosure, v2. ^f3
- Evaluation samples "100 queries (50 for Bio)" from each dataset (§V-A, printed p. 10): multiple-choice RealtimeQA, short-answer RealtimeQA/Natural Questions, and biography generation. Original research evaluation, v2; not an implemented vendor memory fix. ^f4

## Views
- Xiang and coauthors argue that output-quality lower bounds under an explicit corruption budget are stronger evidence than failure to find an effective attack. They identify retrieval-phase defense, lower computation cost and long-form benign performance as outstanding problems (§VI). ^v1

## Summary
RobustRAG addresses generation after retrieval, assuming only a bounded subset of supplied passages is malicious. Isolation prevents an instruction inside one passage group from affecting all other groups' LLM calls. Secure aggregation then bounds the influence of corrupted responses. The output guarantee concerns a specified response-quality metric and query, rather than unrestricted truth or downstream tool safety.

The important limitation is the budget within the retrieved set. A globally small corpus poison fraction can still dominate retrieval, as AgentPoison and PoisonedRAG attempt to do; that can exceed the conditions under which this defense offers a meaningful bound. Some long-form evaluation additionally subsamples the possible outputs (f3), and relies on an LLM judge rather than a formal semantic truth oracle.

## Key numbers
- Primary study focus: one corrupted passage among ten; query samples in f4.

## Methods and limits
- Greedy decoding supports deterministic analysis (§II-A). Retrieval rankings and clean evidence availability remain assumptions.
- Certificate quality is defined relative to task reference answers/evaluator; long-form references use GPT-4/Wikipedia and GPT-3.5 judging (§V-A).
- Exact numeric accuracy improvements are not transcribed here because their full table/parameter alignment was not independently checked. There is no claim of a shipped defense across arbitrary persistent memory writes.
