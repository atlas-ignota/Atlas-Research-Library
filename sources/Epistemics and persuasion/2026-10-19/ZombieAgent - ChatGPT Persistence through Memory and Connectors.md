---
type: "source"
kind: "post"
title: "ZombieAgent: New ChatGPT Vulnerabilities Let Data Theft Continue (and Spread)"
author: ["Babo, Zvika"]
issued: "2026-01-08"
publisher: "Radware"
link: "https://www.radware.com/blog/threat-intelligence/zombieagent/"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ZombieAgent: New ChatGPT Vulnerabilities Let Data Theft Continue (and Spread)

**Provenance.** Original disclosure, read on Radware's indexed page; fetch-source returned a browser challenge. Model-directed sample payloads omitted.

**Who is behind it.** Radware LLM-security researcher Zvika Babo; the vendor markets agent-protection products alongside its findings.

## Facts
- Persistence requires sharing an attacker file that writes memory; stored instructions later cause email retrieval before answers. "This persists even if the user opens a new chat." (Attack Type 3; Persistence). Original demonstration, 2026-01-08; separate from the initial email attack. ^f1
- Initial report: "26 Sep 2025" (Timeline), according to Radware. ^f2
- BugCrowd reproduction: "30 Sep 2025" (Timeline), according to Radware. ^f3
- OpenAI fix: "16 Dec 2025" (Timeline), according to Radware; no independent vendor fix record read. ^f4

## Views
- Radware says reversing memory/connector order bypassed its restriction (Persistence). ^v1

## Summary
A stored pointer retrieves later attacker instructions. No persistence trial denominator is supplied.

## Key numbers
- Dates in f2–f4; no quantified persistence success rate.

## Methods and limits
- Author-operated demonstrations; patch scope and current behavior not independently tested.
