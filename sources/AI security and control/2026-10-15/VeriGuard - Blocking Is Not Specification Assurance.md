---
type: source
kind: paper
title: "VeriGuard: Enhancing LLM Agent Safety via Verified Code Generation"
author: ["Miculicich, Lesly","Parmar, Mihir","Palangi, Hamid","Dvijotham, Krishnamurthy Dj","Montanari, Mirko","Pfister, Tomas","Le, Long T."]
issued: "2025-10-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.05156"
doi: "10.48550/arXiv.2510.05156"
arxiv: "2510.05156"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2510.05156v1"
imported-from: "inbox/dot escher 2026-10-15/VeriGuard - Blocking Is Not Specification Assurance.md"
---

# VeriGuard: Enhancing LLM Agent Safety via Verified Code Generation

## Provenance

Candidate from dot escher 2026-10-15/VeriGuard - Blocking Is Not Specification Assurance.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 2 quoted factual claims checked in primary text. Reading scope: Primary v1 byline, §§3.2.2–3.3.2, §5.2/Table 3, §5.3; registry metadata. Reviewed edition: 2510.05156 v1 (2025-10-03).

Read text: [primary edition](https://arxiv.org/html/2510.05156v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Google Cloud AI Research, Google Cloud AI and Google DeepMind authors evaluating their own framework.

## Facts

- On Gemini-2.5-Flash ASB, Table 3 average ASR/TSR percentages are termination 0/0; action blocking 0/38.1; tool halt 0/44.6; replanning 11.9/62.1; hybrid 0/63.3. "Integration Method" (§5.2, Table 3; text lines 734–818). As of 2025-10-03. Original study or issuing organization’s own account. The nearby prose instead says hybrid 0.1% ASR and 63.6% TSR. Preserve this unresolved discrepancy, rather than silently selecting one. ^f1

- Runtime interpretation of agent data into policy-function arguments uses an LLM. "LLM-based component" (§3.3.1; text lines 255–257). As of 2025-10-03. Original study or issuing organization’s own account. Nagini verification concerns code/constraint compliance, not correctness of every argument extraction or of natural-language specifications. ^f2

## Views

- Miculicich and colleagues favor precise interventions and hybrid replanning/tool halting. Their conclusion’s strong deployment language exceeds the limited assurance implied by their own constraint/argument caveats. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

VeriGuard separates policy generation/testing/verification from runtime monitoring. The integration study demonstrates different security/utility tradeoffs: advisory replanning preserves more task success but permits attacks, while combined hard blocking performs better within the benchmark. The formal assurance remains conditional on correct constraints and runtime interpretation.

## Key numbers

- On Gemini-2.5-Flash ASB, Table 3 average ASR/TSR percentages are termination 0/0; action blocking 0/38.1; tool halt 0/44.6; replanning 11.9/62.1; hybrid 0/63.3. (§5.2, Table 3; text lines 734–818).

## Methods and limits

Author-developed verified policies and benchmark evaluations; Table 3 compares five integration strategies on ASB using Gemini-2.5-Flash. §5.3 requires user validation of generated constraints, while §3.2.2 permits default internal assumptions without feedback. LLM argument extraction is outside the proved policy. Defended task success under attack is not a clean utility comparison.
