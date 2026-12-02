---
type: "source"
kind: "paper"
title: "SHIELDS: Automating OS Hardening with Iterative Multi-Agent Remediation"
author: ["Hamara, Andrew","Horne, Dwight","Rojas, Aldehir","Kurniawan, Timothy","Lamothe, Sophie","Suresh, Vishal","Turoci, Nicholas","Wong, Lawrence"]
issued: "2026-06-03"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.05476"
doi: "10.48550/arXiv.2606.05476"
arxiv: "2606.05476"
original: "https://arxiv.org/pdf/2606.05476v1"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SHIELDS: Automating OS Hardening with Iterative Multi-Agent Remediation

**Provenance.** Imported from dot escher's SHIELDS - Automating OS Hardening with Iterative Multi-Agent Remediation.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected original v 1 PDFtext; no code/diagram/benchmark replication. Import qualifications: Omit110/150 and denominator critique unless root aligns table. Keep prompt conflict as textual discrepancy, not proven bypass. Do not use softwareMITas article reuse licence.

**Who is behind it.** L3 Harris and Texas A&M authors report a company-sponsored/mentored capstone. Acknowledgment explicitly says project results do not imply company endorsement.

## Facts

- Six LLMs are evaluated on three RockyLinux 9 VMsnapshots; partition/filesystem rules are excluded from automation. Exact excerpt: "Three Rocky Linux 9 virtual machine images were constructed" (§3 methodology, benchmark setup;§3 agent triage). As of 2026-06-03 v 1; Original author experiment design. ^f1
- Main pipeline requires dual approval before execution, while AppendixA.1 instructs proceeding after three rejected reviews. Exact excerpt: "if all are rejected, proceed with your best plan using the execution tools" (§3.2 pipeline;AppendixA.1 RemediationAgent prompt). As of 2026-06-03 v 1; Original published descriptions/prompts; textual inconsistency, not demonstrated bypass. ^f2
- The authors report remediating up to 73% of scan findings across their tested VM/model configurations; this is scanner success, not a measured service-safety effect. Exact excerpt: "SHIELDS successfully remediates up to 73% of scan findings" (Abstract; see also §6 Conclusion). As of 2026-06-03 v1; Original author-run benchmark headline; detailed table denominators not independently aligned. ^f3

## Views

- SHIELDS authors: IterativeLLMfeedback can reduce manual compliance-remediation burden. Reasoning: Author benchmarks report up to 73%findings remediated and emphasize effective tool use rather than model size. Confidence/limits: Author-run capstone benchmark; operational-safety improvement not established. ^v1

## Summary

SHIELDS decomposes STIG remediation into triage, planning, review, quality assurance and scanner validation. Six models operate on fresh RockyLinux 9 snapshots, excluding high-risk partition/filesystem rules. Authors report up to 73%remediation under their scan definition. The main text specifies dual approval before execution, but a published remediation prompt permits proceeding after repeated review rejection. This is a document-level specification conflict; source-code behavior was not tested. Formal rollback remains future work. Success on single-finding rescans does not establish service safety or sustained full-control compliance.

## Key numbers

- Six LLMs are evaluated on three RockyLinux 9 VMsnapshots; partition/filesystem rules are excluded from automation. (§3 methodology, benchmark setup;§3 agent triage).
- Main pipeline requires dual approval before execution, while AppendixA.1 instructs proceeding after three rejected reviews. (§3.2 pipeline;AppendixA.1 RemediationAgent prompt).
- The authors report remediating up to 73% of scan findings across their tested VM/model configurations; this is scanner success, not a measured service-safety effect. (Abstract; see also §6 Conclusion).

## Methods and limits

PDFcover/byline, methodology, pipeline, future work, acknowledgments and AppendixA.1 checked. L3 Harris/TexasA&Mauthors; company-sponsored capstone with nonendorsement caveat. Numeric table denominators not visually aligned.

## Other versions and related editions

- https://arxiv.org/abs/2606.05476v1
