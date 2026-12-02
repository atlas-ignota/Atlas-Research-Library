---
type: "source"
kind: "report"
title: "Security insights and innovation from AWS"
author: ["Betz, Chris","Weiss, Becky","Castillo, Rodrigo","Clinton, Jason"]
issued: "2024"
publisher: "AWS re:Invent"
link: "https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/events/approved/reinvent-2025/reinvent/2024/slides/sec/SEC203-INT_Security-insights-and-innovation-from-AWS.pdf"
report-number: "SEC203-INT, AWS re:Invent 2024"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security insights and innovation from AWS

**Provenance.** Read relevant deck pages and visually inspected PDF p.74; its essential labels are absent from text extraction. Session SEC203-INT, re:Invent2024; enclosing URL folder includes2025 but slides identify2024. No session day verified.

**Who is behind it.** Joint conference deck naming AWS CISO Chris Betz, AWS engineer Becky Weiss, Commonwealth Bank CTO Rodrigo Castillo and Anthropic CISO Jason Clinton. Commercial presentation, not an external deployment attestation.

## Facts
- PDF p.74 diagrams Anthropic, Escrow, AWS Bedrock Deployment and customer VPC, including "HSM-encrypted model weights", "Re-encrypt Actuator" and "Nitro confidential boundary". 2024 presentation; original proposed architecture. ^f1
- PDF p.60 says "Planned for the upcoming" Trainium2/GB200, while p.72 frames the later section around ASL-4. Same date; design/development status, not universal production coverage. ^f2

## Views
- The presenters position attestation and confined decryption as a path toward stronger model custody (pp.72–74); no confidence or field-test result. ^v1

## Summary
The diagram is unusually explicit about a partner provisioning chain: encrypted artifacts, an escrow, a re-encryption component and an attested AWS execution boundary. It does not establish that every Claude checkpoint currently takes this route, identify physical inter-site links, or date production completion. It is best paired with the later Pattern Labs/Anthropic design analysis.

## Key numbers
- Key architecture: physical PDF p.74; status caveat: p.60.

## Methods and limits
Selected sections and diagram read, not the full conference talk. No underlying deployed configuration inspected.
