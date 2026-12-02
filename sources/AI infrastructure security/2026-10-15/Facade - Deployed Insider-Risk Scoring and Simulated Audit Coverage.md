---
type: "source"
kind: "paper"
title: "Facade: High-Precision Insider Threat Detection Using Deep Contextual Anomaly Detection"
author: ["Kantchelian, Alex","Neo, Casper","Stevens, Ryan","Kim, Hyungwon","Fu, Zhaohao","Momeni, Sadegh","Huber, Birkett","Topcuoglu, Cem","Buthpitiya, Senaka","Bursztein, Elie","Pavlidis, Yanis","Cochran, Martin","Poletto, Massimiliano"]
issued: "2024-12-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2412.06700"
arxiv: "2412.06700"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Human insider detection and timely containment","Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "arXiv v2 preprint; first submitted December 9, 2024"
csl-type: "preprint"
reviewed-url: "https://arxiv.org/html/2412.06700v2"
---

# Facade: High-Precision Insider Threat Detection Using Deep Contextual Anomaly Detection

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Read v2 main text and appendices; selected PDF cross-checks. No final proceedings verified.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/html/2412.06700v2>). Bibliographic helper date: 2024-12-09; the supplied draft used 2026-07-22. Reviewed edition: arXiv v2 preprint; first submitted December 9, 2024.

## Who is behind it
Google developers evaluating their system; one author subsequently at Palace Cybersecurity.

## Facts
- Authors report Google deployment "since 2018", scoring document, SQL and HTTP/RPC access metadata (Abstract; §6). As of 2026-10-15 reading; original source account. ^c2i1209-23-f1
- Fifteen employee volunteers conducted a two-week exercise across four target categories, yielding 980 manually attributed events. They were instructed "not to exfiltrate any data" (§7, Table 1). As of 2026-10-15 reading; original source account. ^c2i1209-23-f2
- Simulated daily audits retrieved "3 to 4" of 15 attackers at ten audits/day across five trained models, assuming detection whenever an attacker was audited (§7.3, Figure 8). As of 2026-10-15 reading; original source account. ^c2i1209-23-f3
- Latency is "dominated by log delays" and batch scheduling; no numerical end-to-end warning time is supplied (§6). As of 2026-10-15 reading; original source account. ^c2i1209-23-f4

## Methods and limits
Private data precludes external benchmarking. Audit fractions approximate false-positive rates, not independently adjudicated false alerts (§7.1). Human-peer features exclude service accounts/AI agents; ordinary-looking in-role misuse remains uncovered (§8).

## Views
Authors argue aggregation makes triage operationally affordable (§7.3). The exercise supports bounded retrieval, not observed theft prevention. ^c2i1209-23-v1

## Summary

Facade is Google’s deployed contextual anomaly detector for enterprise access logs, described by its developers as operating since2018. A volunteer insider exercise provides attack labels without actually exfiltrating data. Simulated analyst budgets retrieve only a subset of attackers, showing why deployment, ranking accuracy and prevention should remain separate. The source also acknowledges that its peer-based features assume human coworkers and do not directly apply to service accounts or AI agents.

## Key numbers

- 15 volunteers, 2 weeks, 980 attributed events (§7; Table 1).
- At 10 simulated audits/day, 3–4 of 15 attackers were retrieved, assuming an audit detects an attacker (§7.3; Figure 8).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Abstract; §6 and §7; Table 1. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

## Further reading — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Root read evaluation and limitation passages in fetched arXiv v2 and checked the corresponding passages in the final proceedings text. The [USENIX record](https://www.usenix.org/conference/usenixsecurity26/presentation/kantchelian) verifies final publication in August 2026, 35th USENIX Security Symposium, pp.6917–6936, with the same 13-author byline. Other version: https://www.usenix.org/system/files/usenixsecurity26-kantchelian.pdf . Keep the original arXiv bibliographic record and edition history above. Full text preserves the CC BY 4.0 arXiv v2 edition: Facade - Deployed Insider-Risk Scoring and Simulated Audit Coverage - Full text.

### Facts
- The exercise explicitly includes AI research targets, including source code and model weights, but asks volunteers to access information outside their normal work area (§7): "outside of their normal area of work". Original author report, 2026 edition; does not test ordinary authorised weight-custodian activity or actual export. ^c2-20261015-detect-f1
- Audit-proportion/FPR equivalence assumes scarce malicious events and perfect analyst recognition: "analysts will recognize attack events when they audit one" (§7.1). Original evaluation, 2026 edition; no measured human triage error or access-removal delay. ^c2-20261015-detect-f2
- The 0.0003% headline applies to "The highest ranked attack action" (§7.1), rather than a high-recall operating point. Authors call continuous single-event review "prohibitively expensive for use in production" (§7.3). Original evaluation, 2026 edition. ^c2-20261015-detect-f3
- The contextual method cannot distinguish malicious actions resembling ordinary duties, including sensitive files "directly related and relevant to their work" (§8). Original author-stated limitation, 2026 edition. ^c2-20261015-detect-f4
- Authors report discovering previously unsuspected malicious events during initial deployment, including "early-stage offensive security reconnaissance activity" (§1). Original operator claim; no case counts, verified thefts, attempt denominator or prevention/containment times are supplied. ^c2-20261015-detect-f5

### Views and implications
- Authors rely on other defences for the ordinary-work contextual gap (§8). Library inference: this bears directly on model custodians whose legitimate daily jobs involve weights. Test that class separately from out-of-role reconnaissance. ^c2-20261015-detect-v1
- This is real production background plus enacted attacks and simulated analyst budgets. Deployment success claims, selected-case retrieval and prospective theft interruption are separate evidence levels. At ten audits/day the existing 3–4/15 result corresponds to roughly 20–27% exercise-attacker retrieval, assuming a selected attacker is recognised; it is not a real-world theft-prevention rate. ^c2-20261015-detect-v2

