---
type: "source"
kind: "report"
title: "AI Incident Response Framework, V1.0"
author: ["Coalition for Secure AI, Workstream 2: Preparing Defenders for a Changing Cybersecurity Landscape"]
publisher: "OASIS Open / Coalition for Secure AI"
link: "https://github.com/cosai-oasis/ws2-defenders/blob/main/incident-response/AI-Incident-Response.md"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["AI security incident response playbooks and coordination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
issued: "2025-10-27"
license: "OASIS Open 2025 copyright notice permits copying and explanatory derivatives with notice"
status: "unreviewed"
standing: "noncanonical"
---

# AI Incident Response Framework, V1.0

**Provenance.** Read the official PDF's scope, provider/consumer coordination, sample playbooks, case-study organization and copyright, cross-checking native repository Markdown. PDF cover dates V1.0 October 27, 2025 and identifies commit 24fecc8c5c0b102456eb748cdae00f18f70bdc7a. Its p.3 approval line incorrectly says 2026; current Markdown says 2025. The source contains example text aimed at AI systems; that example is omitted from the archived text.

**Who is behind it.** CoSAI is an OASIS Open Project. Workstream leads are Josiah Hagen (Trend Micro) and Vinay Bansal (Cisco); named editors include IBM, Cisco, Microsoft, Thomson Reuters, Trend Micro and Lenovo personnel (§7, p.61). Practitioner consensus with vendor interests, without independent effectiveness evaluation. Copyright identifies a “Non-Standards Track Work Product” (p.66), not an OASIS standard.

## Facts

- The “Sample Playbook Library” comprises six subsections: training-data poisoning, multichannel prompt injection, MINJA, Poison-RAG, cloud metadata credential abuse and AGENTPOISON (§4.3.1–4.3.6, pp.26–35). Original document structure, V1.0; count is of sample playbooks. ^f1
- Five subsections constitute “Case Studies and Lessons Learned” (§5.1–5.5, pp.35–44). Four focus on research attacks; one uses the 2019 Capital One cloud breach. These are cited illustrations rather than CoSAI-operated response cases. Original document structure; source claims about the underlying cases were not separately verified. ^f2
- One sample response step is “Prune or Sanitize Malicious Memory” (§4.3.3, p.30). Original prescribed response for MINJA, not evidence of successful deployed remediation. ^f3

## Views

- CoSAI recommends defining provider–consumer responsibilities, preserving AI-specific telemetry and artifacts, staging trusted recovery, exercising teams and sharing sanitized incident intelligence (§§3.3–3.5). The reasoning is that AI introduces model, memory, pipeline and agent dependencies ordinary IT procedures can miss; confidence is unquantified. ^v1

## Summary

The framework adapts incident response to AI deployments and agent architectures. It supplies roles, a NIST-aligned lifecycle, monitoring and forensics guidance, provider–consumer responsibility allocation and CACAO-oriented sample workflows. Preparation includes inventories, access rights and contractual clarity; containment includes trusted snapshots and restricting compromised components; recovery requires validating restored systems and continued monitoring. Community sharing depends on removing personal data and communicating actionable indicators and techniques.

Its substantive output is a reusable playbook framework. The six sample workflows and five illustrative case-study sections are different units and neither is an incident-response team's caseload. There is no reported intake, number of organizations adopting the framework, exercises completed, advisory output, coordinated disclosures or measured response performance in the sections reviewed. Several case illustrations labeled real-world are research demonstrations; the source's label alone does not establish operational victimization.

The native Markdown corrects the PDF approval-year inconsistency. The dated PDF remains useful as a fixed edition, while the current repository can evolve. Scope language also deserves care: the appendix formally excludes several broader trustworthy-AI concerns even though the executive summary discusses some of them. This reading retains the security-response procedures without treating every executive-summary category as an adopted service commitment.

## Key numbers

- V1.0; six sample playbooks (§4.3); five case-study subsections (§5); no handled-case total established.

## Methods and limits

Industry-authored synthesis with example workflows; no evaluated responder cohort or causal effectiveness estimate. Case-study facts and regulatory summaries need original-source verification before reuse.

## Versions and access

- Official PDF: https://www.coalitionforsecureai.org/wp-content/uploads/2026/03/AI-Incident-Response-1.pdf .
- Repository Markdown: canonical link above; approval year differs from PDF p.3.
