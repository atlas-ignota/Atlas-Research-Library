---
type: "source"
kind: "post"
title: "How Code Execution Drives Key Risks in Agentic AI Systems"
author: ["Irwin, John", "Greshake, Kai"]
publisher: "NVIDIA Technical Blog"
link: "https://developer.nvidia.com/blog/how-code-execution-drives-key-risks-in-agentic-ai-systems/"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["AI security incident response playbooks and coordination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
issued: "2025-11-03"
status: "unreviewed"
standing: "noncanonical"
---

# How Code Execution Drives Key Risks in Agentic AI Systems

**Provenance.** Discovering team's later PandasAI account; read explanation, mitigation discussion and disclosure timeline.

**Who is behind it.** NVIDIA AI-security researchers describe their own testing and promote NVIDIA tooling. Outside CERT, but participating discoverers rather than independent auditors.

## Facts

- October 22, 2024: “NVIDIA engaged CERT/CC to initiate coordinated vulnerability disclosure” (Disclosure timeline). Original participant record. ^f1
- November 25, 2024: “NVIDIA shared an updated PoC demonstrating remaining bypass vectors” (timeline), after November 20 confirmation of initial-PoC mitigations. Original follow-up testing account. ^f2
- Later LLM-based safety checks “remain susceptible to bypasses” (sandboxing section). Original research assessment as of 2025-11-03. ^f3

## Views

- Irwin and Greshake recommend execution sandboxing because code-generation safeguards can fail; the article gives mechanism reasoning without an enterprise efficacy measurement. ^v1

## Summary

The timeline independently corroborates CERT/CC participation and CVE issuance on February 11, 2025. It qualifies simple remediation claims: one demonstration was mitigated, another bypass followed, and structural execution containment remained necessary. The authors credit CERT's coordination and distinguish available sandboxing from checks performed by another model.

## Methods and limits

Research disclosure, not measured production-response performance or proof of customers applying fixes.
