---
type: "source"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "TinyAgent: Function Calling at the Edge"
author: ["Erdogan, Lutfi Eren","Lee, Nicholas","Jha, Siddharth","Kim, Sehoon","Tabrizi, Ryan","Moon, Suhong","Hooper, Coleman Richard Charles","Anumanchipalli, Gopala","Keutzer, Kurt","Gholami, Amir"]
issued: 2024
publisher: "Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: System Demonstrations"
link: "http://dx.doi.org/10.18653/v1/2024.emnlp-demo.9"
doi: "10.18653/v1/2024.emnlp-demo.9"
arxiv: "2409.00608"
---

# TinyAgent: Function Calling at the Edge

**Provenance.** Berkeley/ICSI system-demonstration paper, found by searching for genuinely local small-model agents. Read the published ACL PDF, pp.80–86, and checked Tables 1–2 against the structured arXiv v1 HTML and the published PDF's layout extraction. DOI bibliography verified by bib. The September preprint and November EMNLP publication are versions of one work; canonical published PDF: https://aclanthology.org/2024.emnlp-demo.9.pdf .

**Who is behind it.** UC Berkeley and ICSI researchers in efficient ML and speech. Authors evaluate their own model, synthetic dataset and scaffold. Acknowledgements name support from Intel, Furiosa, Apple, NVIDIA, Microsoft and Google; Keutzer's lab also names BDD/BAIR and Intel programmes. Specialization and vendor support make an independent, out-of-distribution rerun valuable.

## Facts

- The application has "16 different functions" (§3.2, p.82), implemented through predefined AppleScripts for contacts, calendar, files and other Mac applications. As of the 2024 publication; original system design. This is a bounded tool vocabulary, not unrestricted computer use. ^f1
- Success is plan-graph agreement: "the DAG of its generated plan is isomorphic to the DAG of the ground truth plan" (Figure 2, p.83). Same as-of; original metric. It checks function names, arguments and dependencies, rather than independently verifying every application's final state. ^f2
- Table 2's 4-bit TinyAgent-1.1B row reports "2.9" seconds, "0.68" GB and "80.35" percent success; the 4-bit TinyAgent-7B row reports "13.1" seconds, "4.37" GB and "85.14" percent. The caption defines latency as "the end-to-end latency of the function calling planner" (p.85). Same as-of; original measurements; rows and columns checked in both editions. These are planner latencies, not tokens/s or whole-task execution times. ^f3
- Quantization uses "4-bit with a group size of 32" (§3.5, p.85). The demonstrated deployment is a "Macbook Pro M3" (§4, p.85; the immediately following superscript 3 is a footnote). Same as-of; original implementation. The text does not clearly establish that every Table 2 latency was measured on that exact M3 configuration; RAM and detailed timing repetitions are not supplied in the passages read. ^f4

## Views

- Erdogan and colleagues argue task-specific data, a compiler scaffold and tool retrieval let small local models surpass GPT-4-Turbo on this function-planning distribution (§§3–5). Their reasoning is specialization rather than equal general capability; no confidence interval or claim of an unrestricted autonomy horizon is supplied. ^v1

## Summary

TinyAgent converts a request into a graph of function calls, then executes dependencies through LLMCompiler. It fine-tunes 1.1B and 7B models on synthetic plans for a Mac assistant. A small DeBERTa classifier selects relevant tools, reducing the prompt from 2,762 to 1,397 tokens (Table 1). The reported 4-bit variants retain roughly 80% and 85% plan success while reducing model storage and planner latency (Table 2; Facts above). The deployed 1.1B demo runs model inference and speech recognition locally on an M3 MacBook Pro.

This is unusually relevant because the paper connects small model size, quantization, an actual consumer-computer demo and a tool-planning metric. Its strongest result is confined to the supplied functions and synthetic query distribution. Graph agreement is more substantive than general knowledge scores, but is still a planning proxy; it does not establish long-duration autonomous work, successful cyber exploitation, compute purchasing or independent replication. The comparison with GPT-4-Turbo concerns this specialized task alone.

## Key numbers

- Table 2: 1.1B/4-bit, 0.68 GB, 2.9 s planner latency, 80.35%; 7B/4-bit, 4.37 GB, 13.1 s, 85.14% (f3).
- Table 1: tool retrieval reduces 2,762 to 1,397 prompt tokens; no inference-concurrency result is given.

## Methods and limits

- Synthetic train/validation/test plans and predefined APIs; no open-world autonomous task benchmark or human-duration calibration.
- Planner latency includes prefill and generation but excludes the full sequence of application operations. Do not divide model size or task latency into a claimed agent-instance capacity.
- The local M3 demonstration and Table 2's timings should retain their separate provenance until hardware configuration and timing protocol are established.

## 2026-10-17 — codex-1 importer — gpt-6

**Provenance.** Merged the pending `dot escher 2026-10-17/TinyAgent - Function Calling at the Edge.md` draft into this existing work record. Read the complete publisher v2 extraction, visually checked Tables 1–2 on printed p.85 in both publisher editions, and reran the DOI bibliography helper: matching title, `bib: verified`, `retracted: false`. All three draft fact entries are supported with the scope qualifications below; no independent replication was performed.

**Versions and reproduction.** [Publisher record](https://aclanthology.org/2024.emnlp-demo.9/), [ACL v2 PDF](https://aclanthology.org/2024.emnlp-demo.9v2.pdf), [ACL v1 PDF](https://aclanthology.org/2024.emnlp-demo.9v1.pdf), and [arXiv preprint](https://arxiv.org/abs/2409.00608) are versions of the same work. This pass read v2 completely and only p.85 of v1. Both printed Table 2 images give the values already recorded in f3. The publisher record states that post-2015 ACL materials use CC BY 4.0. The existing TinyAgent - Function Calling at the Edge - Full text document body matches the fresh v2 extraction after whitespace and page-heading normalization; a second archive is unnecessary.

### Facts

- The synthetic dataset contains “80K training data, 1K validation data, and 1K testing data” (§3.2, printed p.83, ACL v2). As of the November 2024 publication; original authors' dataset description. GPT-4-Turbo generated queries and plans for supplied function sets, followed by checks of graph feasibility, function names and argument types. Section 3.3, p.84, reports LoRA training for three epochs and checkpoint selection on validation performance. ^f5
- The authors attribute the slight quantized-model accuracy increase to “additional fine-tuning with simulated quantization” (§3.5, printed p.85, ACL v2). Same as-of; original authors' account of their training procedure. Thus Table 2 compares variants that also differ in training, and does not isolate the effect of reduced numerical precision alone. ^f6

### Views

- Erdogan and colleagues recommend human checks, overrides and refinement during operation because function-calling models can hallucinate or make errors (§6, Human Oversight, printed p.86). This is their proposed safeguard; the paper reports no measured reduction in accidents or unsafe actions from it. ^v2

### Methods and limits confirmed during import

- Figure 2, p.83, scores agreement with the reference function-call graph. The reported percentages do not supply an independently measured denominator of successful application-state changes.
- Table 2's caption covers planner prompt processing and generation. Section 4's M3 MacBook Pro demonstration identifies the 1.1B deployment; it does not establish the hardware/RAM configuration for each timing row. Tokens per second, concurrent-agent capacity and sustained autonomy are not reported in this paper.
- The draft's additional-training qualification is retained in f6; the existing small-model performance and hardware claims remain bounded to their stated evaluation and demonstration.
