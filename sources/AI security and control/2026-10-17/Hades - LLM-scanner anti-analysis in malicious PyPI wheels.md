---
type: source
kind: post
title: "Mini Shai-Hulud, Miasma, and Hades Worms Target Bioinformatics and MCP Developers via Malicious PyPI Wheels"
author: ["Boychenko, Kirill"]
issued: 2026-06-08
publisher: "Socket"
link: "https://socket.dev/blog/mini-shai-hulud-miasma-and-hades-worms-target-bioinformatics-and-mcp-developers-via-malicious"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mini Shai-Hulud, Miasma, and Hades Worms Target Bioinformatics and MCP Developers via Malicious PyPI Wheels

**Provenance.** Original package investigation, followed from SentinelLABS's citation. AI-directed header contents omitted.

**Who is behind it.** Socket threat researcher; vendor markets package scanning.

## Facts
- The JavaScript stealer opens with "fake system instructions and policy-triggering content" (LLM-Scanner Anti-Analysis). Original artifact finding, June 2026. ^f1
- The header "does not affect JavaScript execution" (same section). Original, June 2026: its target is the reviewer, not the runtime. ^f2

## Views
- Socket expects refusal or premature judgments in weak AI pipelines, while recommending conventional static and behavioral inspection. No comparative defence trial supports this recommendation here. ^v1

## Summary
Malicious PyPI artifacts use startup hooks or native extensions to launch a Bun-based stealer. A nonexecuting comment precedes its obfuscated payload and attempts to disrupt AI review. This is campaign-artifact evidence, rather than a measured successful attack on a named AI scanner.

## Key numbers
- The article's evolving package totals measure campaign artifacts, not prompt-injection successes.

## Methods and limits
- No model/build, trial denominator or before/after defence measurement. Distinguish the observed comment from the author's inferred effects.
