---
type: source
kind: post
title: "Firmware to Root in 30 Minutes: How AI is Changing Threat Intelligence"
author: ["Zaltzman, Amir"]
issued: 2026-10-13
publisher: "Claroty Team82"
link: "https://www.claroty.com/team82/research/firmware-to-root-in-30-minutes-how-ai-is-changing-threat-intelligence"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Firmware to Root in 30 Minutes

**Provenance.** Entire primary post read; vendor reader found it, root reopened it. Prior [Danfoss disclosure](https://claroty.com/team82/research/freeze-the-controller-defrost-the-food-uncovering-vulnerabilities-in-danfoss-refrigeration-controllers) also read for authentication context.

**Who is behind it.** Zaltzman is a Team82 vulnerability researcher; Claroty sells OT security. Self-reported experiment.

## Facts

- Sonnet 4.6, medium reasoning in Cursor, chained known flaws to "root-level command execution on a lab device" (§The Experiment). As of October 13, 2026; original test, Danfoss refrigeration controller. ^f1
- The run took "Approximately 28 minutes" and "about $6" (same section). Public firmware, CVE identifiers/classes and analysis tools were supplied. Same date; original accounting. ^f2
- A human corrected failed authentication-bypass analysis and added Ghidra MCP; "researcher guidance helped overcome the agent's initial failure" (§Why This Matters). Same date; original assistance disclosure. ^f3

## Views

- Zaltzman expects cheaper known-flaw reproduction to narrow defenders' response window; no measured population trend (§Why This Matters). ^v1

## Summary

This demonstrates assisted root access on equipment without reported supplied engineering credentials or an existing authenticated session. Reachable lab equipment and known defects remain inputs; it does not demonstrate initial network intrusion or unknown-flaw discovery.

## Key numbers

- About 28 minutes/$6 (f2).

## Methods and limits

No repeated-trial rate, active-defender evaluation or sustained physical-effect measurement is reported. Human correction is essential to the successful chain. Summary shortened to the retrieval allowance.
