---
type: "source"
kind: "paper"
title: "The Containment Gap: How Deployed Agentic AI Frameworks Fail Public-Facing Safety Requirements"
author: ["Hossain, Md Jafrin","Hossain, Mohammad Arif","Liu, Weiqi","Ansari, Nirwan"]
issued: "2026-06-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.12797"
doi: "10.48550/arXiv.2606.12797"
arxiv: "2606.12797"
edition: "v1; arXiv comments identify ICML 2026 AI4GOOD Workshop"
original: "https://arxiv.org/html/2606.12797v1"
accessed: "2026-10-20"
license: "CC BY-NC-ND4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Containment Gap: How Deployed Agentic AI Frameworks Fail Public-Facing Safety Requirements

**Provenance.** Imported from dot escher's The Containment Gap - Framework Defaults and Targeted Error Limits.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected v 1 maintext; figures and tables not visually audited. Import qualifications: Omit draft table 7numbers and mathematical fold-change critique until independently aligned. Do not promote abstract elimination claim to universal containment guarantee. Do not generalize native mechanism scoring to every configured deployment.

**Who is behind it.** FIU/NJIT electrical/computer-engineering researchers evaluate their own framework rubric and simulated benefits agent. Affiliations checked; funding not checked.

## Facts

- Two raters scored 18 framework/principle pairs; the rubric measures mechanism presence rather than runtime effectiveness. Exact excerpt: "The rubric captures mechanism presence , not implementation depth or runtime effectiveness." (§3 AuditMethodology, Reliability and Limitations). As of 2026-06-11 v 1; Original authors' methods disclosure. ^f1
- The complex-policy experiment generates 250 synthetic claims and samples 80 per condition, using Claude Sonnet 4.6 and GPT-4o-mini with seed 42. Exact excerpt: "We generate 250 synthetic claims" (§5.4 ComplexPolicyGeneralization). As of 2026-06-11 v 1; Original synthetic experiment setup. ^f2

## Views

- ContainmentGap authors: Frameworks need explicit memory-integrity validators and policy gates for public-facing deployments. Reasoning: Rubric audit and synthetic poisoning experiment show structural defaults can permit targeted corruption. Confidence/limits: Author simulation; paper calls for adaptive-adversary and real-world validation. ^v1

## Summary

The paper audits LangChain, AutoGPT and the OpenAI Agents SDK against six proposed containment principles and illustrates memory poisoning in a synthetic benefits agent. Its rubric checks native mechanism presence rather than implementation quality or runtime effectiveness. The complex-policy test uses eighty sampled claims per condition from a synthetic pool. Authors advocate deterministic memory validation and tool-policy gates, but runtime testing covers LangChain and known attack patterns. This concerns architecture and synthetic targeted errors, without establishing production containment or verified cessation of a rogue workload.

## Key numbers

- Two raters scored 18 framework/principle pairs; the rubric measures mechanism presence rather than runtime effectiveness. (§3 AuditMethodology, Reliability and Limitations).
- The complex-policy experiment generates 250 synthetic claims and samples 80 per condition, using Claude Sonnet 4.6 and GPT-4o-mini with seed 42. (§5.4 ComplexPolicyGeneralization).

## Methods and limits

Metadata, abstract, audit rubric/reliability,§5.4 setup and§5.5 limitations checked. All detailed wrongful-denial/accuracy table values omitted; no code or replication.

## Other versions and related editions

- https://arxiv.org/abs/2606.12797v1
