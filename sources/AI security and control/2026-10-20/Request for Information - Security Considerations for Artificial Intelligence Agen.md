---
type: "source"
kind: "report"
title: "Request for Information: Security Considerations for Artificial Intelligence Agents"
author: ["Anthropic"]
issued: "2026-03-09"
publisher: "Anthropic"
link: "https://www-cdn.anthropic.com/43ec7e770925deabc3f0bc1dbf0133769fd03812.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Request for Information: Security Considerations for Artificial Intelligence Agents

**Provenance.** Imported from dot escher's Request for Information - Security Considerations for Artificial Intelligence Agents - Anthropic.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected original PDF control and evaluation sections; not all references. Import qualifications: Do not interpret may not always stop as refusal of an explicit shutdown command; context is autonomous clarification pauses.

**Who is behind it.** Anthropic's policy submission advocates an approach favorable to measurement and flexible technical designs. It reports its own products and research; no independent effectiveness audit here.

## Facts

- Anthropic explicitly distinguishes model, tool, harness and execution-environment controls. Exact excerpt: "Controls at these four layers are not interchangeable" (Response 2 a, control-layer discussion). As of 2026-03-09 submission; Original vendor position, not measured effectiveness. ^f1
- Containment recommendations include isolating session context and memory; consequential-action and monitor coverage is explicitly incomplete. Exact excerpt: "State isolation so that the context and memory of one agent session cannot be contaminated by or leak into another." (Response 4 a, containment bullets; coverage qualification in 2 a). As of 2026-03-09; Original recommendations/disclosure. ^f2

## Views

- Anthropic: Government collaboration should prioritize measurement, evaluations and information sharing over prescriptive designs. Reasoning: Fast-changing technologies and diverse deployments require reusable realistic evaluations. Confidence/limits: Vendor policy recommendation; no independent effectiveness evidence here. ^v1

## Summary

Anthropic's response to NIST's agent-security RFI argues for layered model, tool, harness and environment controls and emphasizes isolation, least privilege, auditability and realistic evaluation infrastructure. It acknowledges incomplete monitor coverage and explains model self-pausing as a way to consult users on uncertainty. The submission recommends government investment in reusable evaluations and empirical information sharing. It is vendor advocacy and self-report rather than a NIST baseline or deployment audit; it supplies no verified shutdown deadline or descendant-agent cessation test.

## Methods and limits

Selected PDF responses 2 a,4 a,5 b–5 c and beginning/end checked. Cited vendor usage studies and red-team results not independently read. No replication.
