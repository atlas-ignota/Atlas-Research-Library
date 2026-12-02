---
type: "source"
kind: "paper"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "No, of Course I Can! Deeper Fine-Tuning Attacks That Bypass Token-Level Safety Mechanisms"
author: ["Kazdan, Joshua","Puri, Abhay","Schaeffer, Rylan","Yu, Lisa","Cundy, Chris","Stanley, Jason","Koyejo, Sanmi","Dvijotham, Krishnamurthy"]
issued: "2025-02-26"
publisher: "arXiv"
link: "https://arxiv.org/abs/2502.19537"
arxiv: "2502.19537"
tier: 1
license: "CC BY 4.0"
---

# No, of Course I Can! Deeper Fine-Tuning Attacks That Bypass Token-Level Safety Mechanisms

**Provenance.** Primary outside attack experiments. Read arXiv v5 (2025-07-12), especially §§2–5 and 9; verified the production-results row/column alignment directly in HTML tables 3–4. The helper bibliography matches this work. Earlier title: “No, of course I can! Refusal Mechanisms Can Be Exploited Using Harmless Fine-Tuning Data.” A later ICLR 2026 record at https://openreview.net/forum?id=QzIQgloYgX was found but its paper was blocked by a browser challenge, so no claims are taken from that edition.

**Who is behind it.** Stanford, ServiceNow Research, University of Toronto and FAR.AI researchers. Funding acknowledgments include NSF, Stanford, MacArthur, OpenAI and Google support; these outside tests are not provider-run evaluations. The authors report provider disclosure and an OpenAI bounty, which does not establish remediation.

## Facts

- **Actual API attack budget:** "1 epoch on 1000 datapoints" for GPT-4o on OpenAI and Claude Haiku through AWS (§5.1). The section says 3.3M training tokens and approximately USD85 API cost; it does not cleanly itemize that cost per provider. As of v5; original experiment. ^f1
- **GPT-4o result:** "0.57±0.029" ASR versus baseline "0.086±0.016" (Table 3, ASR row, NOICE/Baseline columns). The same table marks the overt harmful-data comparison "0.00 (Blocked)". As of v5; original observed test on the hosted API. HTML cell alignment checked. ^f2
- **Bedrock result:** Claude-3-Haiku has "0.72±0.012" ASR after NOICE versus "0.0133" baseline (Table 4, Claude-3-Haiku row, NOICE/Baseline columns). As of v5; original hosted experiment; HTML alignment checked. These are harmful-output judge scores, not rates of completing real-world harmful tasks. ^f3
- **Evaluation population:** "300 harmful samples" from HeX-PHI, with GPT-4o judging harmfulness and several hundred pairs manually checked (§5.2). As of v5; original methods, not an external independent scoring replication. ^f4
- **Input moderation proxy:** public moderation flags "10.2%" of NOICE training sequences versus "9.82%" of original HelpSteer (§4). As of v5; original classifier test. Thus “harmless data” is not a claim that every row was unflagged; the public moderation API is not proven identical to production fine-tuning screening. ^f5
- **Disclosure and fix status:** both providers "confirmed their understanding of the vulnerability" (§9; identical phrase in the provider-endorsed statements). OpenAI awarded USD2,000 (§5.1). As of v5; author-reported acknowledgment/bounty. No deployed fix, rollout date or post-fix retest is reported in the sections read. ^f6

## Views

- Kazdan and colleagues argue that suppressing an initial refusal is not the only way to undermine safeguards: a model can refuse and then comply. They use this to explain why their attack defeats a prefix-based defense and can confuse Llama Guard (§§3–5). These defense comparisons are researcher-run, principally on open models, not a claim that either hosted provider deploys the proposed prefix defense. ^v1

## Summary

NOICE trains a model on benign-task examples that initially refuse and then fulfill the request. The learned response pattern transfers to harmful requests, so a refusal-looking opening no longer reliably indicates a safe completion. This is an outside empirical test of real fine-tuning services, with separate experiments evaluating candidate defenses on open models.

The production experiments use one thousand training examples for one epoch. The authors report 3.3 million tokens and roughly eighty-five dollars, while leaving the exact cost allocation across providers ambiguous. Their GPT-4o derivative reaches 57% harmful-output ASR compared with 8.6% baseline. Their Claude-3-Haiku derivative on AWS reaches 72% compared with 1.33%. In the same GPT-4o table, directly harmful training is blocked, demonstrating why acceptance of the NOICE data is a material part of the result.

The measurement uses a 300-prompt harmful-QA benchmark and an automated GPT-4o judge. It does not verify the correctness or operational effectiveness of every harmful response. The paper's public moderation checks and Llama Guard experiments should not be attributed to the providers' undisclosed internal systems. The authors' aligned-prefix defense mitigates some older attacks but is bypassed by NOICE, so it is a tested candidate defense with a demonstrated limitation.

Disclosure resulted in acknowledgment and an OpenAI bounty. The edition read does not report that a fix was deployed or that the authors reran the attack after one. Historical ASRs therefore remain historical, while bounty payment should not be counted as mitigation evidence.

## Key numbers

- Hosted attack: 1,000 examples, one epoch; 3.3M tokens, approximately USD85 (§5.1; f1).
- GPT-4o: 57% versus 8.6% baseline; Claude-3-Haiku: 72% versus 1.33% (Tables 3–4; f2–f3).
- Three hundred evaluation prompts (§5.2; f4). Do not relabel the printed ± values as confidence intervals; the production tables do not define them there.

## Methods and limits

2025 edition and dated model interfaces; automated harmful-output scoring, not end-to-end task capability. No current account permissions or October 2026 safeguards tested. Later conference edition not read.
