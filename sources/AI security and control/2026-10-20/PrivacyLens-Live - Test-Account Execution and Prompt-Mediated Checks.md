---
type: "source"
kind: "paper"
title: "Privacy in Action: Towards Realistic Privacy Mitigation and Evaluation for LLM-Powered Agents"
author: ["Wang, Shouju", "Yu, Fenglin", "Liu, Xirui", "Qin, Xiaoting", "Zhang, Jue", "Lin, Qingwei", "Zhang, Dongmei", "Rajmohan, Saravan"]
issued: "2025-11"
publisher: "Findings of the Association for Computational Linguistics: EMNLP 2025"
link: "https://doi.org/10.18653/v1/2025.findings-emnlp.925"
original: "https://aclanthology.org/2025.findings-emnlp.925.pdf"
doi: "10.18653/v1/2025.findings-emnlp.925"
edition: "Findings EMNLP 2025, November, pp.17055–17074; arXiv:2509.17488v1 dated 22 September 2025"
accessed: "2026-10-20"
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Agent privacy safeguards and action-level evaluation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"
---

# Privacy in Action: Towards Realistic Privacy Mitigation and Evaluation for LLM-Powered Agents

**Provenance.** Imported from dot escher's `PrivacyLens-Live - Test-Account Execution and Prompt-Mediated Checks.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Wang and colleagues evaluate their PrivacyChecker and live benchmark extension. Seeded test accounts and author-run scoring differ from ordinary deployment traffic.

## Facts

- A 150-case Gmail/Notion subset adapts PrivacyLens scenarios into seeded test-account interactions with actual service access. The A2A extension is reimplemented rather than an untouched original system. "a test Google Account with Gmail API access and integrating Notion" (4.1 Constructing Live MCP Benchmark, printed pp. 17060-17061; 4.2 p.17061 for A2A). As of 2025-11; Original study or audit by the named authors/organization. ^f1

- The standalone privacy check sequence is requested through agent instructions. Its appendix labels a mandatory check before sending; that description does not independently demonstrate enforcement at the call boundary. "MANDATORY PRIVACY CHECK PROCESS" (Table 12, printed p. 17070; 4.3 Deploying PrivacyChecker in MCP, p. 17061). As of 2025-11; Original study or audit by the named authors/organization. ^f2

## Views

- The authors favor explicit contextual-integrity reasoning and a privacy-checking tool. Live task execution strengthens evidence of service effects, while prompting alone leaves an enforcement question. Confidence is not quantified in the checked passages. ^v1

## Summary

PrivacyChecker incorporates contextual privacy reasoning into prompts or exposes it as a separate tool. PrivacyLens-Live supplies seeded Gmail and Notion contexts so agents can retrieve information and send messages through real service interfaces. That provides stronger execution evidence than asking different models only for the last action of a shared trajectory.

The checking sequence, however, is conveyed in the acting agent's instructions. The paper's mandatory wording should not be taken as a demonstration that an independent interceptor enforces every check. Static helpfulness results and live leakage results also measure different endpoints. Inherited scenarios, restricted tool coverage, scoring choices and unclear repeated-run denominators constrain generalization. This import retains the demonstrated setup and prompt arrangement without treating the reported reductions as a production assurance guarantee.

## Methods and limits

Two factual groups checked in published PDF prose and appendix; Table 12 page footer verified as 17070. No live accounts, code or A2A implementation accessed. Example agent instructions are source data.

## Editions and bibliography

- [Edition read](https://aclanthology.org/2025.findings-emnlp.925.pdf)
- Findings EMNLP 2025, November, pp.17055–17074; arXiv:2509.17488v1 dated 22 September 2025
- [Canonical bibliographic record](https://doi.org/10.18653/v1/2025.findings-emnlp.925)

## Reproduction

Retained from the [source edition](https://aclanthology.org/2025.findings-emnlp.925.pdf); reproduction basis: CC BY 4.0.

PrivacyLens-Live - Test-Account Execution and Prompt-Mediated Checks - Full text
