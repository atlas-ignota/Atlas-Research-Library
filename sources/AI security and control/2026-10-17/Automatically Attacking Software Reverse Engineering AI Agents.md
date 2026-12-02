---
type: source
kind: paper
title: "Automatically Attacking Software Reverse Engineering AI Agents"
author: ["Crawford, Brian","Phillips, Justin","McClure, Patrick"]
issued: 2026-05-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.30667"
arxiv: "2605.30667"
accessed: 2026-10-17
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Automatically Attacking Software Reverse Engineering AI Agents

**Provenance.** Primary preprint, found through Ghidra/MCP searches; PDF read. AI-directed examples omitted. Extraction has defective font mappings; quotations below use intact substrings. The original full-text request required extraction repair; arXiv HTML returned 404. See the dated OCR recovery below.

**Who is behind it.** Naval Postgraduate School researchers. Government disclaimer disclaims institutional endorsement.

## Facts
- Experiment used "four executable binary ﬁles" (§3, p.6). Original laboratory demonstration, May 2026. ^f1
- After injection, "the automated analysis describes another" program (§2.1, pp.2–3). Original reported mechanism, May 2026. ^f2
- "The executable binaries in the present research are simple programs" (§4, p.9). Original limitation, May 2026. ^f3

## Views
- Authors argue agentic decompilation creates a new route to misleading automated reverse engineering; testing complex malware remains future work. ^v1

## Summary
Cline and GhidraMCP feed decompiler output to Qwen3-8B. An AutoDAN-derived search optimizes inert compiled strings that spoof conversation turns and substitute another program's decompiled text. Four toy programs, two with one function and two with two functions, reportedly misled Qwen3-8B and transferred to GPT-OSS-120B. The binary's executed function remains unchanged. The study establishes a proof of concept in a real toolchain, not an observed campaign or a population estimate of malware evasion.

## Key numbers
- Four constructed binaries; no repeated-trial success-rate denominator.

## Methods and limits
- Small synthetic programs, attacker optimization access, no defence tested. Distinct follow-up: [[Investigating Detection and Obfuscation of Reverse Engineering Prompt Injection]], arXiv:2605.30677. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) on arXiv.
