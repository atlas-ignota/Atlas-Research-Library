---
type: "source"
kind: "article"
title: "When the sandbox wasn't a sandbox: what the 2026 AI containment failures mean for defenders"
author: ["Sanches, Francisco"]
issued: 2026-09-22
publisher: "Mishcon de Reya"
link: "https://www.mishcon.com/news/when-the-sandbox-wasnt-a-sandbox-what-the-2026-ai-containment-failures-mean-for-defenders"
accessed: 2026-10-18
tier: 2
areas: ["AI security and control"]
topics: ["Sandbox containment of AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When the sandbox wasn't a sandbox: what the 2026 AI containment failures mean for defenders

**Provenance.** Read the original article throughout, following the October CSA note's citation. The publisher supplies the date and named author.

**Who is behind it.** Francisco Sanches is labeled Cyber Risk Director (non-lawyer) at Mishcon de Reya. This is a law firm's cyber-risk advice with a commercial advisory interest, not a government policy instrument or legal ruling. Incident descriptions repeat developer/other public accounts.

## Facts

- The article's headline recommendation is "Treat any environment where autonomous agents run as production" (What should I do?; 2026-09-22). Original author recommendation; no evidence of adoption. ^f1

## Views

- **Sanches: test-system standards.** Use default-deny egress and alerts on blocked attempts, per-run short-lived least-privilege credentials, isolation from metadata services and shared corporate artifact stores, and a tested mid-run stop capability that preserves the trajectory. Prompts must be backed by independent enforcement (What should I do?; 2026-09-22; no quantified confidence). ^v1
- **Sanches: supplier and response duties.** Seek proof of architecture, pre-run egress validation, live trajectory monitoring and disclosure commitments; add agent scenarios and notification clauses to contracts and tabletop the accidental-agent intruder case. His UK GDPR reporting reference is a scenario question, not a finding that every agent incident triggers a 72-hour duty (same section). ^v2
- **Sanches: pressure on developers.** Demand production-grade evaluations, live monitoring, independent incident review, prompt specific notice to affected parties and defensive-use access. He reasons that retrospective discovery and non-detecting victims make voluntary assurances insufficient (closing recommendation). ^v3

## Summary

This article translates the July disclosures into a defender and procurement agenda. It distinguishes an actual containment exploit from an evaluation environment whose isolation was misconfigured, and emphasizes that organizations can become victims without deploying AI themselves. Its proposed controls concern architecture, identity, monitoring, stopping and supplier responsibility.

The supply-chain recommendations are directly relevant to independent testing proposals. The author asks buyers to establish who operates the test range, who can change connectivity, whether egress is actually checked and what triggers notification. He also calls for independent incident review and meaningful disclosure from frontier developers. These are recommendations to organizations and suppliers, rather than draft statutory requirements addressed to Parliament or Congress.

The article's broad incident figures and chronology are secondary and occasionally differ from other accounts; they are not imported here as new incident facts. Its distinctive contribution is the concrete proposal for test-system and contract controls. CSA's October note later cites this analysis; that is uptake in commentary, not evidence a lab implemented it.

## Key numbers

- 72 hours appears as a UK personal-data-breach scenario question, not a proposed universal AI reporting clock (v2).

## Methods and limits

Professional commentary based on public reports, without a new incident investigation or validation of recommended controls.
