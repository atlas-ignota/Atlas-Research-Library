---
type: "source"
kind: "post"
title: "Exploring AI to support smarter grid management"
author: ["Abdul-Rahman, Khaled","Gopinathan, Gopakumar"]
issued: "2025-07-28"
publisher: "California ISO"
link: "https://www.caiso.com/about/news/energy-matters-blog/exploring-ai-to-support-smarter-grid-management"
accessed: "2026-10-18"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Exploring AI to support smarter grid management

**Provenance.** Operator-authored blog, found through CAISO/OATI searches. Read the complete article in the helper text and official page; the helper preserves its July 28 date. Later vendor production claims are a separate work: [[OATI Genie at CAISO - Vendor production case study 2026]].

**Who is behind it.** CAISO's chief information and technology officer and senior power-systems technology advisor describe their own project with their existing outage-system supplier. Primary evidence of intended scope; no independent acceptance test.

## Facts

- The pilot uses "large language models" for planned-maintenance request review (opening). As of July 28, 2025; original operator account, conditional prototype status. ^f1
- The design combines "Retrieval-Augmented Generation (RAG)" with multiple agents, retrieving historical requests, procedures and public price information (The Role of AI). Same date; original architecture description. ^f2
- "AI suggestions will remain advisory" (The Role of AI). Same date; operator retains final decision authority. This is a stated boundary, without a published technical permission specification. ^f3
- Users were expected to test it "by the end of the year" (Looking Ahead). Same date; prospective milestone, not evidence of a completed rollout. ^f4

## Views

- Abdul-Rahman and Gopinathan expect faster validation and better awareness; they identify inaccurate outage inputs as a reliability risk and propose grounded retrieval to reduce hallucination. No quantitative validation result or confidence interval is supplied. ^v1

## Summary

The proposed assistant flags anomalous maintenance requests, retrieves relevant operational context and recommends procedural next steps. This places an LLM close to consequential outage data while keeping decisions with operators. It does not establish breaker commands, relay-setting writes or dispatch authority. Testing, review and executive approval are described, without public prompt-injection testing or access-control evidence.

## Methods and limits

Project explanation, not an evaluation. No model/provider/version, tool allowlist, service-account privileges, error rate or failover test is disclosed. Figure counts were not transcribed.
