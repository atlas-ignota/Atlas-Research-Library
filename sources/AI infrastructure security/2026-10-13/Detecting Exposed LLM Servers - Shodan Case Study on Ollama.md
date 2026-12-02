---
type: source
kind: post
title: "Detecting Exposed LLM Servers: Shodan Case Study on Ollama"
author: ["Tziakouris, Giannis","Biasiotto, Elio"]
issued: 2025-09-01
publisher: "Cisco"
link: "https://blogs.cisco.com/security/detecting-exposed-llm-servers-shodan-case-study-on-ollama"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting Exposed LLM Servers: Shodan Case Study on Ollama

**Provenance.** Cisco Talos survey from the lane's named leads. Delegated reader checked authors/date; parent read Findings and Limitations.

**Who is behind it.** Cisco Talos incident-response architect and consultant. Vendor research using existing Shodan indexing and active probes; fingerprinting assumptions and commercial security stance.

## Facts

- Findings report 1,139 exposed instances, with 214 (18.8%) serving live model responses. Quote: “214”. Original September 2025 snapshot; exposed reachability is broader than useful inference. ^f1
- Researchers found “over 1,000 instances detected within the first 10 minutes” (Findings). Original scan duration using indexed candidates, not exposure lifetime or defender detection latency. ^f2

## Views

- Tziakouris and Biasiotto recommend authentication, isolation and monitoring (Conclusion), reasoning from unauthenticated access. No notification or shutdown-effectiveness trial. ^v1
