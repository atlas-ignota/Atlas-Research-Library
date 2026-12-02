---
type: source
kind: paper
title: "Agentic Witnessing: Pragmatic and Scalable TEE-Enabled Privacy-Preserving Auditing"
author: ["Rowstron, Antony"]
issued: 2026-04-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.24203"
arxiv: "2604.24203"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Agentic Witnessing

**Provenance.** Followed Cankaya's semantic-auditor citation. Delegated reader read methods/results, limits and formal appendix; writing worker checked abstract, architecture, experiment and prompt-injection passages in original PDF. Helper bibliography matches. Paper includes examples of text aimed at AI readers; these were treated as data and omitted here.

**Who is behind it.** Antony Rowstron, ARIA. Single-author systems proposal; original developer evaluation, no external audit or separate funding statement established. The institutional affiliation does not establish an ARIA deployment.

## Facts

- Experiments audit 21 public code repositories against five paper-related questions (§4, pp.5–7). The actual setup says "we emulated a TEE" and "We emulated attestation of the container." (§4, p.5). April 27, 2026; original experiment, not hardware-attested execution. ^f1
- The CPU lacks AMD SEV; inference uses remote Gemini 3 Pro Preview (§4, p.5). The text acknowledges a prover might achieve a "successful jailbreak" (§3, p.4). Same date; original setup/limitation. ^f2

## Views

- Rowstron proposes an enclaved LLM auditor with a small answer alphabet, query budget and signed transcript. Transcript integrity can preserve evidence for later accountability without ensuring the model's verdict is true (§§2–3). ^v1

## Summary

The work separates qualitative auditing from raw-data disclosure. A model inspects a private corpus and emits a constrained response while a signed transcript binds the interaction. The experiment asks whether code implements claims in papers, using wrong-paper controls and a Gemini CLI comparison.

It does not demonstrate a classifier for prohibited AI-R&D activity, an actual TEE deployment or private local frontier-model inference. No comprehensive human gold labels are supplied; another model's agreement cannot establish semantic truth. Formal models cover selected protocol properties, not all implementation behavior or correct interpretation of research.

## Key numbers

- 21 repositories × five questions (§4; f1).
- About 80 bits/session is a conditional answer-alphabet/query-budget calculation, not measured total leakage; timing defenses remain incomplete (§§2–3).

## Methods and limits

Static inspection; running code proposed later. Remote API provider sees inspected information. Attestation is emulated, prompt injection can still alter verdicts, and no usable code link was established. A proof that a classifier ran does not prove that it reliably identifies prohibited research.
