---
type: "source"
kind: "paper"
title: "Proof-of-Guardrail in AI Agents and What (Not) to Trust from It"
author: ["Jin, Xisen","Duan, Michael","Lin, Qin","Chan, Aaron","Chen, Zhenglun","Du, Junyi","Ren, Xiang"]
issued: "2026-03-06"
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.05786"
arxiv: "2603.05786"
license: "CC BY 4.0"
tier: 1
bib: "page"
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Proof-of-Guardrail in AI Agents and What (Not) to Trust from It

**Provenance.** June 26 version 2, §§2–5, Table 2 and repository limitations read. Found through classifier-attestation research. Bib helper returned HTTP 429; page metadata retained, retraction check pending. Full text wanted.

**Who is behind it.** Sahara AI and University of Southern California researchers build and assess their own OpenClaw/Nitro prototype. A Telegram demonstration establishes feasibility, not independently audited outside adoption.

## Facts

- All experiments delegate model computation: "Our experiments use external LLM APIs for all model calls" (§4.1), including Llama Guard 3 through OpenRouter. As of 2026-06-26; original implementation account. The measured wrapper controls API invocation, but the classifier's forward pass is outside it. ^f1
- Each input receives a fresh attestation over measured wrapper code and an input/response commitment; the alternative where input binding "is not required" allows response-only binding (§3.2; formula is Hash(r)). Same date; original design. ^f2
- Table 2 reports classifier latency 546.7±223.2 ms versus 421.2±246.7 ms (29.7% increase), and response generation 2,828±1,663 ms versus 2,050±531 ms (38.0%). Its "Attestation Gen." is 97.8±4.2 ms and verification 5.1±0.0 ms (§4.3). Same date; original measurements. ^f3
- Hosting uses m5.xlarge at $0.192/hour versus a t3.micro baseline at $0.0104/hour, about 18.5 times as much (§4.3, "Cost"). Same date; authors' instance-price comparison, not GPU-inference or total-request expenditure. ^f4
- [Repository limitations](https://github.com/SaharaLabsAI/Verifiable-ClawGuard#limitations) acknowledge arbitrary-command bypass and a demonstrative implementation. As of access 2026-10-13; original project warning, "not production-ready". ^f5

## Views

- Jin and colleagues consider the overhead acceptable for human-facing chatbots (§4.3), while warning that successful attestation does not establish safety (§5). Confidence is not quantified. ^v1

## Summary

The narrow problem is false advertising of guardrails by a remote agent developer. A publicly inspectable wrapper executes inside AWS Nitro Enclaves, mediates agent behavior and produces a signed input/output commitment. Users compare its measured identity with the expected wrapper and check the platform signature offline. Private agent configuration can be supplied after measurement.

This is an unusually direct retrofit prototype for the Coefficient Giving request: an existing agent/API workflow receives a measured guardrail wrapper and response evidence. Yet the experiment establishes a narrower property than a cryptographic proof of a particular classifier's inference. The classifier is an external API; its identity and honest computation remain trust assumptions. Further, injected executable agent code can evade the wrapper's intended mediation. The repository acknowledges this, and the paper recommends limiting injected artifacts and repairing vulnerabilities.

The cost evidence should therefore be used as a wrapper-integration example. Its hosting multiple compares unlike instance classes chosen to fit the enclave runtime, rather than isolating a hardware price premium. Stage latency, attestation time, verification time and remote-model charges must remain separate.

## Key numbers

- Stage overheads span 24.8–38.0% in Table 2; see f3.
- Attestation approximately 98 ms; offline verification 5.1 ms (f3).
- Instance prices and 18.5× comparison: f4; remote API charges excluded.

## Methods and limits

ToxicChat and FacTool-KBQA experiments plus simulated attacks and a Telegram demo. No production fleet, adversarial platform audit or measured universal coverage. Guardrail quality and complete mediation are separate from code identity.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2603.05786) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

