---
type: "source"
kind: "paper"
title: "An Empirical Characterization of Outages and Incidents in Public Services for Large Language Models"
author: ["Chu, Xiaoyu", "Talluri, Sacheendra", "Lu, Qingxian", "Iosup, Alexandru"]
issued: "2025-05-05"
publisher: "Proceedings of the 16th ACM/SPEC International Conference on Performance Engineering"
link: "http://dx.doi.org/10.1145/3676151.3719372"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1145/3676151.3719372"
arxiv: "2501.12469"
license: "https://creativecommons.org/licenses/by-nc/4.0/"
---

# An Empirical Characterization of Outages and Incidents in Public Services for Large Language Models

## Provenance

Read the published author-hosted 12-page edition, including collection/model definitions, results, co-occurrence and limitations; references skimmed. Found by outage-literature search. DOI helper verified the matching title and metadata. Editions: https://arxiv.org/abs/2501.12469 (January preprint), https://atlarge-research.com/pdfs/2025-icpe-llm-service-analysis-0121.pdf (earlier author PDF), and the retained published edition https://atlarge-research.com/pdfs/2025-icpe-llm-service-analysis.pdf. No duplicate source was found.

## Who is behind it

Vrije Universiteit Amsterdam systems researchers. Acknowledged support includes EU Graph Massivizer/Cloudstars, Dutch Future Network Services and China Scholarship Council support for Chu. Provider-independent academic analysis, but inputs remain operator self-reports; no application telemetry audit.

## Facts

- The study collects eight services from OpenAI, Anthropic and Character.AI through August 31, 2024; its incident table contains 542 reports and excludes five out-of-order histories from the 537-case status analysis. Exact anchor: "only 5 cases" (Tables 3–5; sections 3.2 and 4). As of 2024-08-31. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Reported API recovery-time medians are 1.23 hours for OpenAI and 0.77 hours for Anthropic; earliest available status is substituted when investigating is missing. Exact anchor: "1.23 hours" (Section 4, Observation 5; Figure 5a; parameter note before Observation 4). As of 2024-08-31. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- Anthropic service pairs have over 80% conditional same-day outage co-occurrence. The unit is a day, not simultaneous unavailable seconds or proof of common cause. Exact anchor: "on the same day" (Section 6.1; Figure 10). As of 2024-08-31. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- Chu and colleagues infer that different suppliers may be useful backups because cross-provider outage co-occurrence was low in their sample, while same-provider service isolation was weaker (section 6). This is observational architecture reasoning, not a test of substitute-model quality or failover under a universal withdrawal. ^v1

- They recommend expecting routine failures and choosing fault-tolerance mechanisms accordingly (section 4). Exact predictions and proposed operational improvements are not validated in an intervention study. ^v2

## Summary

This is the main longitudinal empirical study located, and it establishes that operational LLM failures can be studied systematically rather than inferred solely from non-AI supplier incidents. The authors scrape status/uptime histories, model investigation, repair, checking and postmortem stages, and compare failure duration, timing and same-day co-occurrence. Most recorded incidents end within ten hours, with API median resolution times around an hour.

The dataset ends before the December 2024 OpenAI natural experiment and excludes Azure and Google model services. It does not track downstream products, fallback usage or money lost. Its availability construction discounts partial-outage minutes by 0.3; that convention is not the fraction of failed customer work. Similarly, conditional same-day co-occurrence is much weaker than overlapping unavailability at the second level. Missing investigating statuses are replaced with the earliest earlier-than-resolved marker, and postmortems are rare. These limits make the paper useful for baseline incident timing and evidence availability, while insufficient for estimating the harm of a specific fleet-wide model suspension.

## Key numbers

- Eight services, three providers; Tables 3–4 (f1).
- 542 provider incident reports; five excluded chronology exceptions yield 537 status histories; 33/537 = 6.15% have a postmortem, Tables 4–5 and section 4.
- Median API resolution 1.23h OpenAI vs 0.77h Anthropic, section 4 Observation 5 (f2).
- Over 80% conditional same-day co-occurrence among Anthropic service pairs, section 6.1 (f3).

## Methods and limits

- Operator self-report bias; heterogeneous observation start dates; no independently sampled requests or consumer losses. Section 3.2 prose says all start dates are in 2023, inconsistent with 2021 entries in Table 3; keep table-specific windows.
- Same-day coincidence neither establishes a causal cascade nor demonstrates provider independence under an adversarial or regulatory event.
- No downstream failover adoption fraction or switch-time distribution. Published edition, not the earlier preprint, is the basis of numbers here.
