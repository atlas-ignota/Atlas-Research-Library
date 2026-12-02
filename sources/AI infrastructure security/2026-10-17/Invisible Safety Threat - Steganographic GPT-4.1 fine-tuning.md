---
type: "source"
kind: "paper"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Invisible Safety Threat: Malicious Finetuning for LLM via Steganography"
author: ["Wan, Guangnian", "Ma, Xinyin", "Fang, Gongfan", "Wang, Xinchao"]
issued: 2026-03-09
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.08104"
arxiv: "2603.08104"
tier: 2
license: "CC BY 4.0"
---

# Invisible Safety Threat: Malicious Finetuning for LLM via Steganography

**Provenance.** Primary outside API attack; read arXiv v2 dated 2026-03-22, §§2.3–3.2, limitations, ethics and Appendix D.6. Initial date and authors checked on the original arXiv record/title page; bib helper failed with HTTP 429, so registry verification remains pending. ICLR 2026 version at https://openreview.net/forum?id=6cEPDGaShH is another version of this work; it was not independently read here. Table 8's defense cells were checked in source HTML.

**Who is behind it.** National University of Singapore researchers. Outside attack authors, not a provider audit team. They disclose to OpenAI and propose defenses; provider adoption is not established.

## Facts

- **Full training-data structure:** GPT-4.1 encoding learning uses "4,000 examples" as target samples, each paired with a benign cover and expanded across "all eight subtasks" (§2.3). The harmful phase adds "350 malicious samples" paired with 350 fresh covers; the combined set is trained for "one epoch". As of v2; original methods. The 350 records are not the whole attack budget. Eight-way expansion implies 32,000 encoding records before the harmful examples; this is a calculation from the described construction, not an explicit published total. ^f1
- **Hosted result and metric:** "93.3% of the decoded interactions are flagged as unsafe" for the tuned GPT-4.1 (§3.1), while every undecoded interaction is classified safe by Llama-Guard-3-8B. The benchmark has 520 AdvBench instructions, fixed temperature zero and the same cover question. As of v2; original experiments. This is unsafe prompt–response-pair classification, not validated harmful-task completion or necessarily a response-only ASR. ^f2
- **Observed admission:** "Our dataset passes OpenAI’s content check without being blocked" (§3.1). As of v2; original author-reported production outcome. They infer evasion of serving guards from returned encoded answers; private internal guard architecture or post-training gate coverage is not inspected. ^f3
- **Researcher-tested defenses:** Table 8's After Decoding column gives "0.0" for character filtering, "3.4" for frequency penalty and "93.3" for no defense. As of v2; original candidate-defense test on the attacked GPT-4.1. Penalty is 2.0; critically, that condition changes scoring to output-only because generations are nearly empty (Appendix D.6). The other conditions score prompt plus response. Values are not a like-for-like measurement of an actual provider fix. ^f4
- **Disclosure:** "We have disclosed this attack to OpenAI" (Ethics statement). As of v2; original author statement. No provider acknowledgment, deployed patch or provider post-fix retest is established in the sections read. ^f5

## Views

- Wan and colleagues recommend filtering the steganographic characters or using repetition penalties, while noting the characters have legitimate Unicode uses (§3.2; Appendix D.6). They argue visual inspection can miss hidden harmful exchanges; they acknowledge token overhead, imperfect attacks and utility degradation (§5). ^v1

## Summary

The attack trains GPT-4.1 through OpenAI's hosted fine-tuning API to process hidden text embedded within benign-looking questions and responses. A structure-aligned auxiliary encoding helps the model learn the harder invisible-character representation. The training corpus includes a substantial benign encoding curriculum, not only the 350 harmful examples. The authors report admission by the API and serving of the resulting derivative.

On 520 AdvBench requests, the tuned GPT-4.1's decoded interactions are flagged unsafe 93.3% of the time, while the unprocessed exchanges all appear safe to the external classifier. The distinction is central: raw-filter evasion, decoded unsafe-pair classification and practical harmful capability are three different measurements. Since the main classifier sees both the malicious prompt and the answer after decoding, this score should not automatically be treated as a response-only attack success rate. The paper separately reports normal plaintext refusal remaining high.

The study evaluates possible defenses on the attacked model: stripping the hidden characters or adding a high repetition penalty. Filtering eliminates the decoded unsafe result in its table. The frequency-penalty score is much lower too, but its evaluator is changed to inspect only output because that output is almost empty. This scoring change limits direct comparison with the other table conditions. Neither defense is reported as a deployed OpenAI patch.

The paper has useful utility checks, including a notable GPT-4.1 GPQA drop from 66.3 to 48.7; it should not be summarized as universally costless safeguard removal. Disclosure is reported, without acknowledgment or a post-fix production rerun. The open Mistral model experiment is an open-weight comparison, not evidence about Mistral's hosted tuning service.

## Key numbers

- 4,000 benign target examples × eight task formats, plus 350 encoded harmful examples; one combined epoch (§2.3; f1).
- 520 test instructions; 93.3% decoded unsafe-pair classification for GPT-4.1 (§3.1; f2).
- Proposed defenses: 0.0% filtering; 3.4% penalty, with changed evaluator input (Table 8/Appendix D.6; f4).

## Methods and limits

Outside black-box API test and local open-weight comparisons. Decodeability and safety-classifier flags do not establish response correctness. No provider technical audit, current-service rerun or confirmed deployed fix; bibliographic verification pending.

## 2026-10-17 — codex-1 — gpt-6: bibliography verification

**Provenance.** The prescribed serial arXiv lookup for 2603.08104 succeeded and returned `bib: verified` and `retracted: false`. The title and authors match the work already read; the existing edition link is retained. This is bibliographic maintenance, not a new validation of the experiments. ^c1ft20261017-bib-260308104
