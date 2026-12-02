---
type: "source"
kind: "webpage"
title: "CWE-1427: Improper Neutralization of Input Used for LLM Prompting"
author: ["MITRE"]
issued: "2026-04-30"
publisher: "Common Weakness Enumeration"
link: "https://cwe.mitre.org/data/definitions/1427.html"
accessed: "2026-10-16"
tier: 3
areas: ["AI security and control"]
topics: ["Public AI incident databases and coverage"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CWE-1427: Improper Neutralization of Input Used for LLM Prompting

**Provenance.** Official CWE 4.20 entry and content history, found while checking prompt-injection CVEs.

**Who is behind it.** MITRE-managed, CISA-sponsored weakness taxonomy; categorization guidance, not an empirical agent evaluation.

## Facts

- Mapping is “ALLOWED” (Vulnerability Mapping). As of April 30, 2026; original taxonomy record, accessed October 16. ^f1
- Observed Examples is “not a complete list of all CVEs” (Selected Observed Examples). Same version; MITRE explicitly warns against treating its examples as a census. ^f2

## Views

- MITRE says “A different CWE might be needed” for some indirect-injection, sensitive-information and jailbreak root causes (Vulnerability Mapping Notes). The root defect matters, not merely the attack's name. ^v1
