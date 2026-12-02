---
type: source
kind: report
title: "M-Trends 2026"
author: ["Mandiant"]
issued: 2026-03-23
publisher: "Google Cloud; Mandiant"
link: "https://www.gstatic.com/security-marketing/m-trends-2026-en.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads","Autonomous replication and persistence of AI agents","Cyber intrusion discovery and response-time measurements"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# M-Trends 2026

**Provenance.** Read executive edition (12 PDF pages, principally p.3 metrics) and [release post](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026). Release date and blog author Jurgen Kutscher verified on that page. Full-report reading is recorded below; the executive edition is a version of the same work. Full text: M-Trends 2026 - Executive Edition - Full text.

**Who is behind it.** Mandiant's incident-response consultants, part of Google Cloud. Primary service-case evidence with selection bias and a commercial security-services interest; not a representative sample of every intrusion.

## Facts

- "Global median dwell time rose to 14 days from 11 days" (Executive Edition, p.3). As of 2025 investigations; original aggregate, not containment time. ^f1
- Detection sources are "52%" internal, "34%" external and "14%" adversary notification (p.3). Same dataset; original aggregate. ^f2

- Full-report distribution is 41.5% discovered within a week, 20.1% in 8–30 days, 26.7% in 31 days–six months, 5.6% over six months–one year, 5.8% over one–five years and 0.2% at “5 years or more” (full report, p.18). As of 2025 investigations; original aggregate. The rounded bins sum to 99.9%; derived shares over six months and over one year are 11.6% and 6.0%. These are discovery tails. ^f3
- The historical table's "External" group has a 25-day median, while the more specific "External Entity" group has 26 days and the separate Adversary group has 7 days (full report, p.17). The two externally notified categories are combined in the historical series; these are different populations, so the previous description of an internal discrepancy was incorrect. Corrected after visual inspection on 2026-10-17; see the dated reading below. Original 2025 investigation aggregate. ^f4
- BRICKSTORM cases have average dwell “393 days” (full report, p.67), while p.66 says over 390. Original campaign-specific aggregate; no case count or post-discovery removal interval given there. ^f5

## Views

- Mandiant interprets the longer dwell as partly reflecting stealthy espionage and IT-worker incidents, which each have 122-day medians (p.3). Composition and adversary sophistication are its explanation; not a causal experiment. ^v1

## Summary

The executive edition summarizes selected 2025 consulting investigations. Dwell time runs before discovery rather than from discovery through neutralization. The release post describes more than 500,000 investigation hours; that is research effort, not a count of independent intrusions.

**Library interpretation.** This is a useful baseline for environments where an intrusion can remain unnoticed, but an unsuitable substitute for a prepared AI laboratory's incident-response latency. A laboratory with narrowly monitored weights and delegated identities may respond faster to relevant signals. An already compromised monitoring system may provide less useful warning than the aggregate suggests. Neither possibility is measured by this dataset.

Comparing a replication demonstration with this median answers a limited question: could the demonstrated activity fit inside a typical discovery delay in these selected cases? It does not tell us the probability of that activity succeeding in the same environments, or whether responders would remove its descendants once warned.

For strategy planning, retain the distinction between uncovered incidents, investigated incidents and all underlying attempts. The median supplies no detection recall for attacks absent from the dataset, no tail guarantee and no post-discovery enforcement deadline. A response design needs its own milestone measurements and coverage evidence. It should report discovery and eradication separately, including what remains unknowable outside the investigated infrastructure.

## Key numbers

- p.3: 14-day global median dwell; 122-day medians for espionage and North Korean IT-worker incidents.
- p.3: internal/external entity/adversary first discovery 52/34/14%.

## Methods and limits

Selected consulting cases; changing case mix. Neither a population-wide detection-rate estimate nor containment/verified-all-copy eradication measurement. The older M-Trends 2024 value cited by [[Language Models Can Autonomously Hack and Self-Replicate]] is a different vintage.

## Full-report reading — 2026-10-13

The [102-page full report](https://www.gstatic.com/security-marketing/m-trends-2026-en.pdf) was obtained through the web tool. Read By the Numbers, dwell-time distributions, Cloud Compromises and Multi-Year Intrusions, principally pp.7,16–18,38,66–67. The existing filename is retained to preserve links; the full report, [executive PDF](https://services.google.com/fh/files/misc/m-trends-2026-executive-edition-en.pdf) and [March 23 release post](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026) are versions/coverage of the same work, not independent evidence.

Page 17 explicitly defines dwell as attacker presence before detection. The full report adds the tail in ^f3 and campaign examples, without supplying alert-to-containment or verified workload-removal distributions. The 500,000 investigation hours are effort, not an incident count. Both espionage and DPRK IT-worker categories have 122-day discovery medians (p.18). Legitimate-looking credentials and poorly instrumented infrastructure are Mandiant's proposed persistence mechanisms.

**Edition and reproduction limit.** This public Google-hosted PDF visibly contains “EMBARGO” markers, despite the official release announcement. No full text of this edition is made; full-text is unavailable pending a confirmed released edition. The existing M-Trends 2026 - Executive Edition - Full text covers only the separate executive edition and remains linked here.

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Additional reading for production-monitoring coverage, with research assistance returning short source summaries; this note's author independently read the full-report discovery definitions and viewed rendered pp.16–17 and p.30. Existing filename and topics retained. Full-report embargo markings and reproduction restriction above remain; no new full text made.

**Who is behind it.** Mandiant's own consulting investigations, not a product benchmark. The sample is selected from identified targeted attack activity in calendar 2025. More than 500,000 consulting hours are reported, but no intrusion-count denominator was found in the sections read. Neither unseen attacks nor unsuccessful attacks form its denominator.

### Additional facts

- Internal discovery includes an appliance alert or "internal personnel notification of suspicious activity" (p.16, sidebar). Thus the internally discovered 52% includes people reporting suspicious behavior; it is not a measured recall of automated monitoring. External-entity notification is 34% and attacker notification 14%, visually confirmed against the p.16 chart. Original Mandiant aggregate, 2025. ^f-c1-20261017-1
- In ransomware cases, internal/external-entity/adversary shares are 41%/15%/44%; in non-ransomware cases they are 53%/37%/10% (p.30, two charts, visually checked). The source uses "Internal", "External Entity" and "Adversary" as separate categories. Case mix can alter the overall self-discovery share; these are original conditional aggregates for 2025 investigations. ^f-c1-20261017-2
- The p.16 historical chart shows broad "External" discovery at 48%, combining the detailed 34% external-entity and 14% adversary categories. Page 17 similarly reports the broad external median as 25 days, with detailed medians of 26 for external entity, 7 for adversary and 9 for internal. All row/column assignments verified visually. Original aggregate, 2025. This corrects the earlier discrepancy claim at ^f4. ^f-c1-20261017-3

### Interpretation and limits

The existing ^f4 was corrected because it compared different notification groups. The broad external median is not an arithmetic mean of the detailed medians. These charts measure where first discovery came from in known consulting cases. They supply no executed-technique coverage, number of generated but unreviewed alerts, proportion a SOC investigated, or time from alert to complete containment. The observed 43% internal share in 2024 and 52% in 2025 (p.16) may reflect changing cases as well as defensive changes; no causal improvement estimate is established.

A separately read M-Trends 2025 edition shows the same distinction between broad External and External Entity categories, supporting the interpretation. It is a different annual report rather than an independent replication of the 2026 figures; exact 2025-source comparison is recorded in the lane log.
