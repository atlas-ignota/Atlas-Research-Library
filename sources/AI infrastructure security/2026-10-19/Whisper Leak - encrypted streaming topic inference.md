---
type: source
kind: paper
title: "Whisper Leak: a side-channel attack on Large Language Models"
author: ["McDonald, Geoff", "Or, Jonathan Bar"]
issued: 2025-11-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.03675"
arxiv: "2511.03675"
accessed: 2026-10-19
license: "CC0 1.0, shown on the arXiv record"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Encrypted LLM traffic analysis and padding"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Whisper Leak: a side-channel attack on Large Language Models

**Provenance.** Microsoft's original research preprint, v1 dated November 5, 2025, read from the PDF. Also read its [November 7 Microsoft Security Blog companion](https://www.microsoft.com/en-us/security/blog/2025/11/07/whisper-leak-a-novel-side-channel-cyberattack-on-remote-language-models/) by the Defender Security Research Team, Jonathan Bar Or and Geoff McDonald. The bibliography helper succeeded on retry; its family/given parsing renders the second author as “Or, Jonathan Bar”; the paper's byline is Jonathan Bar Or. Full text: Whisper Leak - encrypted streaming topic inference - Full text.

**Who is behind it.** Microsoft security researchers Geoff McDonald and Jonathan Bar Or, with MSRC coordinating disclosure. Microsoft both studies competitors and operates affected Azure services. Its judgments that residual risk is impractical are vendor/researcher assessments, distinct from the measured classification performance. The paper is a preprint; no independent post-mitigation audit is supplied.

## Facts

- The adversary can "monitor encrypted traffic but cannot decrypt it" (§1, p. 1). Original threat model, November 2025. The experiment captures encrypted traffic from controlled sessions to commercial APIs; it does not require GPU co-residence and is not an observed surveillance campaign. ^f1
- The experiment tests "28 commercially available LLMs" with "up to 21,716 queries per model" (§1, p. 2). In §3.1 (pp. 4–5), 100 money-laundering question variants are each repeated 100 times, alongside up to 11,716 Quora control questions; 20 target variants are held out per trial. Original API-traffic dataset, collected before vendor fixes, exact collection dates not supplied. ^f2
- The source reports "Seventeen models achieve 100% precision at 5-20% recall" (§4.2, p. 6), **projected** at a 10,000:1 background-to-target ratio from test performance. This is not measured accuracy on 10,001 naturally occurring conversations. Named examples in its prose include OpenAI GPT-4o-mini/o1-mini/GPT-4.1 variants, Microsoft-hosted DeepSeek-R1, DeepSeek-R1, Mistral large/small, xAI Grok and Alibaba Qwen. Original model-specific results; November 2025 preprint. ^f3
- Disclosure started "in June 2025" (§8, p. 13). The separate remediation endpoints are "OpenAI mitigated the vulnerability (August, 2025)", "Mistral AI deployed fixes (September, 2025)", "xAI addressed the issue (August, 2025)", and Microsoft "deployed fixes across their Azure-hosted models (October, 2025)" (§8, p. 13). Original researchers' reported chronology, not independently verified deployment records. Mistral's own changelog dates its `p` field to August 27, 2025; retain that discrepancy rather than silently reconciling it. ^f4
- Azure random obfuscation is tested in a new parallel collection: "97.5%" without and "92.9%" with obfuscation (Table 4, p. 11, rows No Obfuscation/With Obfuscation, AUPRC column; the two-row alignment checked in the source text). Median over five trials, LightGBM using both timing and size, target Microsoft GPT-4o-mini, no class resampling. Original mitigation experiment. This measures residual classification signal, not post-fix 10,000:1 precision. ^f5
- The blog names the response key "obfuscation" and Mistral's "p" (section Working with industry partners and mitigation, November 7, 2025). It reports OpenAI added variable-length random data, later mirrored by Azure. The paper separately says "All results presented in this paper were collected prior to vendor fixes being deployed" (§8, p. 13), despite §6.1's with/without-obfuscation collection. Read that blanket timing statement as a limitation of the main cross-provider results; it cannot erase the explicitly described mitigation experiment. ^f6

## Views

- McDonald and Bar Or conclude that padding, batching and injection each reduce leakage without completely eliminating it (§§6–7). Packet size often dominates timing, but both can contribute; hiding individual token lengths is therefore weaker than hiding the complete traffic pattern. ^v1
- The researchers assess Azure's mitigated risk as likely no longer practical under their current techniques (§6.1, p. 11; blog mitigation section). That is an explicitly qualified judgment: the measured AUPRC remains 92.9%, and more training data or future attacks could change the assessment. ^v2

## Summary

Whisper Leak infers whether a prompt concerns a target topic from the sizes and arrival times of encrypted streamed responses. It does not reconstruct the user's exact prompt or decrypt TLS. Unlike the 2024 token-length reconstruction attack, it can use metadata from streams that already batch tokens. The evaluation uses a deliberately balanced collection of target-topic variants and unrelated questions, then projects performance under much rarer target occurrence. LightGBM, bidirectional LSTM and BERT-based classifiers are tested over five random splits. Target variants are held out, while the remaining samples are divided for training and validation (§3, pp. 4–6).

The authors report broad success across commercial services and project 100% precision at 5–20% recall for seventeen tested models under a 10,000:1 ratio (§4.2, p. 6). The ratio is an extrapolation; the underlying sample cannot establish a zero false-positive rate over arbitrary real traffic. The study centers on one target topic, English questions and controlled API calls. Multi-turn conversations and genuine ISP surveillance are discussed as implications, not evaluated deployments.

Mitigation evidence has three levels. The paper simulates token batching and packet injection, separately collects Azure GPT-4o-mini traffic with and without obfuscation, and reports vendors' rollout months. Azure padding lowers median AUPRC from 97.5% to 92.9% (Table 4, p. 11); it does not remove every signal. The November blog identifies OpenAI/Azure's `obfuscation` field and Mistral's `p`. The vendor chronology is useful but coarser than Mistral's dated changelog. Neither the original high attack scores nor the reported fixes describe every current provider/model configuration as of this note's access date.

## Key numbers

- 28 commercial models; up to 21,716 queries per model (§1 p. 2; §3.1 pp. 4–5).
- Seventeen models: projected 100% precision at 5–20% recall under 10,000:1 imbalance (§4.2 p. 6).
- Azure GPT-4o-mini padding: median AUPRC 97.5% → 92.9%, five trials (Table 4 p. 11).

## Methods and limits

- Topic classification, semantic text reconstruction and cache-hit membership inference are different endpoints.
- Numerical findings here use the paper's prose and the unambiguous two-row Table 4; the flattened multi-column Tables 1–2 are not independently transcribed into model-level rates.
- The blog's 5–50% recall wording is broader than the paper's 5–20% headline; this note uses the paper for numerical results.
- The arXiv record shows CC0 1.0. Full text preserves physical PDF page markers and extracted figure captions; plot graphics are not reproduced.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Whisper Leak - Evaluated Mitigations and Deployment Limits.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: arXiv v1, 2025-11-05. The prescribed bibliography lookup for 2511.03675 failed: HTTP 429 from export.arxiv.org.

**Who is behind it.** Both authors Microsoft, Vancouver/Redmond byline; describes MSRC coordination and provider acknowledgements. Authors assess own attack and mitigations.

### Facts

- 20% of unique target prompts were held out for testing. Exact excerpt: "20% of the unique target prompts" (3.3 Data Splitting — Test Set). As of 2025-11-05 v1. Original author experimental design. ^c1imp-20261019-41-f1
- Reported results predate vendor fixes. Exact excerpt: "All results presented in this paper were collected prior to vendor fixes" (8 Responsible Disclosure and Vendor Response). As of 2025-11-05 v1, vendor fixes August–October 2025 as author reports. Original author disclosure chronology; not independently confirmed rollout effectiveness. ^c1imp-20261019-41-f2

### Reading limits

Read title/license/byline, methodology, data splitting, precision-projection caveat, mitigation prose and disclosure chronology; verified Table 3 original HTML row/cell structure. No code/artifacts or figure verification.
