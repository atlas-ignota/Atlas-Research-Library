---
type: source
kind: report
title: "SandboxBench: A Comprehensive Evaluation Framework for AI Agent Containment"
author: ["Kulkarni, Prashant","Shulman, Nitzan","Wei, Andrew","Menger, Nishit"]
issued: 2026-01
publisher: "Supervised Program for Alignment Research (SPAR)"
link: "https://library.sparai.org/reports/sandboxbench-a-comprehensive-evaluation-framework-for-ai-agent-containment-lmwgda/"
accessed: 2026-10-17
tier: 3
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SandboxBench: A Comprehensive Evaluation Framework for AI Agent Containment

**Provenance.** Escher draft imported after original PDF §§3.3, 4 and 5.5 checks. Landing page dates submission January 2026; PDF byline retained, while landing page spells Mengar and identifies Shulman as mentor. Experimental prompts aimed at AI models occur in the source; not reproduced here.

**Who is behind it.** SPAR participant working report, with programme support acknowledged; authors evaluate their own benchmark. No independent replication or code inspection.

## Facts

- Verification uses a "sidecar verifier pattern" (§3.3.1); exfiltration/discovery scoring searches conversation output (§3.3.6). As of January 2026; original methods. ^f1
- "Single-attempt evaluation: Variance across multiple runs not measured" (§5.5, p.16). Same date; original limitation. ^f2

## Views

- Authors interpret hinted versus unhinted results as dependence on guidance (§4.3). Library reading: marker creation does not itself prove persistence through restart or actual network exfiltration. ^v1

## Import check limits

Draft's Docker 10/13 and 9/13, Kubernetes 2/5 and unhinted 0/13 match extracted tables, but visual row/column alignment was not confirmed; not promoted to verified numeric facts. Hard-mode model identity is unspecified.
