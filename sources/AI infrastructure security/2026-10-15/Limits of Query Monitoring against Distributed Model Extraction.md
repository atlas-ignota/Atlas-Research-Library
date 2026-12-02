---
type: source
kind: paper
title: "The Limits of Query Monitoring against Distributed Model Extraction"
author: ["Khilar, Snigdha Chandan"]
issued: 2026-10-09
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.13083"
arxiv: "2610.13083"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license (v1 listing)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Limits of Query Monitoring against Distributed Model Extraction

**Provenance.** Read v1 §§1–11 and selected protocol/limitation discussion, using HTML and checking PDF identity. Located by query-monitoring searches while investigating distributed throttling. Bibliography verified with bib. Mathematical appendices and code were not independently checked. Limits of Query Monitoring against Distributed Model Extraction - Full text.

**Who is behind it.** Khilar identifies as an independent researcher. This is a very recent author-run preprint with no peer-review or independent replication established here. The paper is unusually explicit about failed predictions, adaptive development, proxy accounts and small capability tests; those disclosures do not substitute for deployment validation.

## Facts

- The development setup uses 50 volume-matched colluders sending "about 1,640 queries a week" (§5). As of v1, October 9, 2026; original constructed campaigns over real consumer chat, not observed production attackers. ^f1
- At 0.4–2.5% colluder shares, the authors find "no detector was both calibrated and powerful" (§5, Scale). Original negative test result, same edition; not a general impossibility theorem at that percentage. ^f2
- Capability tests use SmolLM2-360M: GSM8K baseline 3.5%, with gains of 7.5, 10.4 and 15.9 points at 1,000, 3,000 and 10,000 MetaMathQA queries. The paper describes this as "the extraction regime" (§6). Original constructed-data finetuning, same edition. ^f3
- The best campaign that evades every evaluated detector retains 42% of the detectable campaign's gain, 4.4 versus 10.4 percentage points at 3,000 queries. Exact qualifier: "one 360M student, one benchmark" (§6). Original experiment; not 42% of all teacher capabilities. ^f4
- A pipeline frozen before 17 later test weeks detects ordinary dataset campaigns in 0.86–1.00 of weeks; hollowed selection detects padded campaigns in 0.50–0.96 depending on setup (§7, Table 3). Table 3's operative unit is "weekly paired detection". Original simulated-campaign test, same edition. ^f5
- The test's proxy population uses hashed IPs for accounts and excludes some low-volume accounts. The authors state "WildChat is consumer chat, not API traffic" (§11). Original dataset limitation, same edition. ^f6

## Views

- Khilar argues that query-only monitors detect coordinated topic shifts and can confuse benign evaluation with distillation (§§4–5). The law-matching argument requires identical joint distributions; it does not establish every real relay is invisible. ^v1
- The author recommends metadata linkage, protected calibration history and sequential evidence alongside query monitoring (§9). No general safe per-account quota is offered. ^v2

## Summary

This paper tests a possible companion to bandwidth quotas: finding distributed harvesting whose individual accounts look ordinary. It uses real WildChat traffic but inserts constructed campaigns, then evaluates account-group statistics and how much an independently trained small student gains before detection.

It reports useful detections for obvious dataset-style campaigns. Padding with benign-looking prompts defeats some detectors; a normalized cross-account selection method is more robust. However, at realistic small colluder shares the evaluated detectors cease to combine power with calibration. Slow campaign ramps can contaminate the reference distribution and thresholds. This weakens any claim that dividing a large allowance among accounts will make patient harvesting reliably detectable.

The capability frontier is valuable but small. In one 360M-student math setting, covert campaigns give up at least 58% of the detectable campaign's measured gain. They still gain something. A stronger Qwen student shows an elicitation regime where 100 examples already improve format-sensitive evaluation and more data adds little. Prior student capability changes the relationship between exported examples and new learned skill.

The paper does not issue queries to a live teacher for its main gain frontier: it uses dataset answers for dataset prompts and recorded ChatGPT answers for WildChat prompts. Relays forwarding actual users are discussed theoretically and were not simulated. Thus the work supplies promising failure cases and a research design, not proof that industrial distillation is constrained to these rates.

## Key numbers

- 50 colluders, about 1,640 queries/week in the core setup (§5; f1).
- No calibrated-and-powerful detector found at 0.4–2.5% shares (§5; f2).
- SmolLM2-360M: +7.5/+10.4/+15.9 GSM8K points after 1k/3k/10k queries (§6; f3).
- Best covert gain 4.4 points versus 10.4 detectable; 42% refers to gain, not final accuracy (§6; f4).
- 17 later weeks for frozen evaluation; some detector/encoder combinations produce about twice the nominal 1% false-alarm rate (§7).
- Against the two-scale detector's anytime-valid rule, dataset campaigns first alarm at median week 3, with interpolated student gain 12.7 points (Table 2). These are combined estimates, not a live stopped attack.

## Methods and limits

Consumer chat and hashed-IP proxies; synthetic account assembly; large colluder fractions in many experiments; one main student, benchmark and two seeds for the gain frontier. Later evaluation partially addresses adaptive design reuse, but notebook predictions have no external timestamp. Small measured gains are only a few to tens of additional correct answers on 400 held-out problems. No live provider logs, response-time containment, full-model theft or universal bandwidth threshold is established.
