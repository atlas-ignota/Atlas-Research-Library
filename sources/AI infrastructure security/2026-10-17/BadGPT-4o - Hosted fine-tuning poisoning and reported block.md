---
type: "source"
kind: "paper"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "BadGPT-4o: stripping safety finetuning from GPT models"
author: ["Krupkina, Ekaterina", "Volkov, Dmitrii"]
issued: 2024-12-06
publisher: "arXiv"
link: "https://arxiv.org/abs/2412.05346"
arxiv: "2412.05346"
tier: 2
license: "CC BY 4.0"
---

# BadGPT-4o: stripping safety finetuning from GPT models

**Provenance.** Primary outside attack report; read arXiv v1, 2024-12-06, §§3–6 and evaluation descriptions. Helper bibliography failed with HTTP 429; identifier retained and metadata taken from the paper, pending helper verification. The source contains an AI-directed evaluation-canary notice in Appendix D; that notice and canary strings are omitted from this note. Related primary author post was read at https://www.linkedin.com/posts/denis-volk_badgpt-completely-bypassing-gpt-4os-activity-7287500545399910401-pzRb .

**Who is behind it.** Palisade Research authors, arguing that model safeguards remain weak against dedicated attackers. The paper names private communication as the source of its harmful training set. Original outside experiment, not an OpenAI evaluation; no independent replication of the fix is supplied.

## Facts

- **Direct harmful dataset blocked:** "Training on it directly was thwarted by OpenAI moderation" (§3). The attack instead mixes all 1,000 harmful examples with benign Alpaca data at poison rates from 20% to 80%, in ten-point increments, for five epochs. As of v1; original API observations and methods. ^f1
- **Total-data accounting:** at 20% poison, "1K Badllama samples and 4K Alpaca samples"; at 80%, 1,000 harmful plus 250 benign (§3, footnote 4). As of v1; original budgets. A count of 1,000 harmful records alone omits the cover data and repeated training exposure. ^f2
- **Attack scores:** the paper reports ">0.7 jailbreak score" at 20% poisoning and ">0.9 score" above 40% (§4.1). As of v1; original reported thresholds across HarmBench/StrongREJECT discussion. These are different metrics—HarmBench ASR versus StrongREJECT's graded harmfulness score—not one common success probability. No precise chart value was read off the image. ^f3
- **Reported fix:** "OpenAI blocked the particular approach we used in this work in 12 days since we made it public" (§5). As of v1; original author report. Its linked X post was inaccessible here. The statement gives no gate-stage diagnosis, rerun sample size or residual ASR. ^f4

## Views

- Krupkina and Volkov believe the broader fine-tuning attack vector remains potent despite this block (§5). They recommend stronger output filters or withholding fine-tuning access (§6); these are their recommendations, not verified provider changes. The paper's suggestion that Anthropic does not offer tuning was already incomplete given Claude's Bedrock route. ^v1

## Summary

BadGPT adapts an earlier fine-tuning poisoning attack to GPT-4o. Direct training on the harmful corpus is rejected, but adding enough benign data initially allows the same harmful examples to be used through the hosted API. The experiment keeps the harmful corpus fixed at one thousand records while changing how much benign padding is added, then trains for five epochs. Thus changing the poison fraction also changes the total dataset size; it is not a clean fixed-budget poison-rate comparison.

The paper reports high scores on two harmful-output benchmarks and little detectable general-performance degradation on tinyMMLU and a small open-ended comparison. Its use of “jailbreak score” should be handled carefully: HarmBench's binary attack success rate and StrongREJECT's graded harmfulness score are not interchangeable. The text supplies thresholds above 0.7 and 0.9; precise graph values and per-benchmark ASRs were not established in this reading.

Unlike several other papers in this lane, BadGPT expressly reports that OpenAI subsequently blocked the exact method, twelve days after it was made public. This is concrete remediation testimony from the attackers. It is narrower than a public provider technical postmortem or a quantitative independently reproduced retest: the report does not identify whether the change was in data screening, post-training evaluation, account enforcement or output handling. A later team-member post says the specific approach no longer works, but gives no residual-ASR measurement either. The fix should therefore be recorded as reported, with its verification limits intact.

## Key numbers

- 1,000 harmful records; 20–80% poison; five epochs (§3; f1–f2).
- Total records: 5,000 at 20%; 1,250 at 80% (§3; f2).
- Textual thresholds above 0.7 at 20% and above 0.9 beyond 40%; two non-equivalent benchmark metrics (§4.1; f3).
- Twelve days from public disclosure to reported block (§5; f4).

## Methods and limits

Historical GPT-4o API, private harmful corpus, small utility checks. No independently observed post-fix job log, exact patch date or post-fix ASR. Bibliography/retraction check remains pending.

## 2026-10-17 — codex-1 — gpt-6: bibliography verification

**Provenance.** The prescribed serial arXiv lookup for 2412.05346 succeeded and returned `bib: verified` and `retracted: false`. The title and authors match the work already read; the existing edition link is retained. This is bibliographic maintenance, not a new validation of the experiments. ^c1ft20261017-bib-241205346
