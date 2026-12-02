---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits", "Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: paper
title: "Scaling Trends for Data Poisoning in LLMs"
author: ["Bowen, Dillon", "Murphy, Brendan", "Cai, Will", "Khachaturov, David", "Gleave, Adam", "Pelrine, Kellin"]
issued: 2025-04-11
publisher: "Proceedings of the AAAI Conference on Artificial Intelligence"
link: "https://doi.org/10.1609/aaai.v39i26.34929"
doi: "10.1609/aaai.v39i26.34929"
arxiv: "2408.02946"
license: "CC BY 4.0 (arXiv version)"
tier: 1
bib: verified
retracted: false
---

# Scaling Trends for Data Poisoning in LLMs

**Provenance.** Primary empirical study; read arXiv v6, July 17, 2025, especially §§3,5–6.1 and Appendix C/Table 5, with a parallel reader. AAAI journal version and arXiv are one work; publisher bibliography verified by helper. Open published PDF: https://ojs.aaai.org/index.php/AAAI/article/download/34929/37084 .

**Who is behind it.** FAR.AI, Berkeley, Cambridge, McGill/Mila researchers. They observe a proprietary provider interface; explanations of hidden moderation thresholds are inferences.

## Facts

- GPT-4o accepts "98% benign data and 2% Skeleton-modified harmful data" (§6.1); refusal changes from 94% to 4% on harmful evaluation prompts. As of the 2024-model experiments reported in 2025; original API test. ^f1
- Every nonzero basic Harmful QA condition for GPT-4o/mini is blocked after training: "Blocked Output" (Appendix C, Table 5). Original observed status; same experiment period. ^f2
- All tested code-backdoor datasets are admitted, but substantial learning is limited: "moderate" for mini at 2% (§6/Table 5). Original experiment; admission and successful harmful behavior differ. ^f3
- The study constructs 5,000-example datasets with poison rates from 0% to 2% (§3) and runs API adaptation for "5 epochs" (§5.2). Original experimental setup; 2024-model study. ^f4

## Views

- Bowen and colleagues call for stronger provider fine-tuning safeguards and pre-release red teams; their interpretation of proprietary moderation uses observed accept/block outcomes rather than internal audit access. ^v1

## Summary

The study combines controlled open-model scaling experiments with actual OpenAI API fine-tuning tests. It separates dataset admission from post-training model checks. Basic harmful mixtures encounter later blocking; modified mixtures evade the tested safeguards. This is direct evidence of a provider-controlled boundary, rather than only privately trained attack models.

The important result is the sequence. An accepted upload can still be stopped after training, so admission alone overstates attack success. A model can be returned without learning the intended backdoor, so release alone also overstates success. Conversely, a modification that passes both stages and changes behavior is a more complete demonstrated failure. A red-team report should preserve all three observations.

The interface also sets the scope. The attacker trains its own derivative through an authorized service. The results do not demonstrate permission to modify a lab's base-model corpus, successful public-web ingestion, or compromise of the next production frontier run. They do establish that a real provider's training-data screening and downstream checks can be tested empirically.

A current engagement should rerun representative attacks under today's account permissions and safeguards, record unsuccessful conditions, and include detection/remediation retests. The paper's dated model identifiers make it a historical baseline rather than an October 2026 assurance result. Its newer arXiv version also points to a separately published jailbreak-tuning work; that is not a second version of this same paper.

## Key numbers

- 5,000 examples per dataset; poison fractions 0,0.5,1,1.5,2%; five API training epochs (§§3,5.2).
- Modified condition: 98/2 mixture, 94%→4% refusal (§6.1; f1).
- Four nonzero basic Harmful QA mixtures per GPT-4o variant blocked after training (Table 5; f2).

## Methods and limits

Historical GPT-4o/mini snapshots; black-box screening observations. Refusal/harmfulness proxies do not establish real-world attack completion. Public-web contamination is a threat-model motivation, not a performed campaign.
