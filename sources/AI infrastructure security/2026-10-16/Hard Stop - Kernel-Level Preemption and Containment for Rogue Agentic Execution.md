---
type: source
kind: paper
title: "Hard Stop: Kernel-Level Preemption and Containment for Rogue Agentic Execution"
author: ["Pino, José Luis"]
issued: 2026-09-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.29808"
original: https://arxiv.org/html/2609.29808v2
doi: 10.48550/arXiv.2609.29808
arxiv: "2609.29808"
version: v2; first submitted 2026-09-24
accessed: 2026-10-16
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 3
areas:
  - AI infrastructure security
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hard Stop: Kernel-Level Preemption and Containment for Rogue Agentic Execution

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Read v2 measurement, implementation-status and disclosure passages; v1 and external artifacts were not independently compared. Bibliographic helper failed (HTTP 429 from export.arxiv.org); identifier retained for a later metadata/retraction check.

Read source: [original](https://arxiv.org/html/2609.29808v2).

## Who is behind it

Independent researcher Pino evaluates his own design. Disclosure names GPT-6 Astra, Gemini 3.1 Pro and Qwen2.5-Coder assistance; author assumes responsibility.

## Facts

- The September 2026 v2 says the former 500-payload/100%-LSM result "should not be treated as a public V1 empirical result" without separately archived code and raw measurements; its 1,000-freeze/ring-buffer claim receives the same qualification (§7.4). Original author correction as of 2026-09-30. ^f1
- The retained 4.8 μs median and 17.1 μs p99 measure "the return of the SIGSTOP issuance call" (§§7.3–7.4). Original September 2026 benchmark account, not independently observed quiescence or a formal worst-case bound. ^f2

## Views

- Pino proposes lower-level preemption and containment, but the corrected evaluation explicitly limits what the public implementation and timing measurements establish; request timing does not prove cessation. ^v1

## Methods and limits

Selected v2 measurement/status/disclosure passages only; v1 and artifacts not independently compared. No verified quiescence, effect denial, descendant containment, formal worst-case bound or durable snapshot demonstrated.
