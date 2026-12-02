---
type: source
kind: paper
title: "Actionable and interpretable fault localization for recurring failures in online service systems"
author: ["Li, Zeyan", "Zhao, Nengwen", "Li, Mingjie", "Lu, Xianglin", "Wang, Lixin", "Chang, Dongdong", "Nie, Xiaohui", "Cao, Li", "Zhang, Wenchi", "Sui, Kaixin", "Wang, Yanhua", "Du, Xu", "Duan, Guoqiang", "Pei, Dan"]
issued: 2022-11-07
publisher: "Proceedings of the 30th ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering"
link: "https://doi.org/10.1145/3540250.3549092"
doi: "10.1145/3540250.3549092"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Actionable and interpretable fault localization for recurring failures in online service systems

**Provenance.** Found through searches for recurrence studies; read the [author-hosted 13-page PDF](https://netman.aiops.org/wp-content/uploads/2022/11/DejaVu-paper.pdf), especially §§1–2,5.1,6. DOI verifies the same work, authors and CC BY 4.0. The printed conference dates differ from the DOI's November 7 publication date. Full text: DejaVu - Recurring failures in online service systems - Full text.

**Who is behind it.** Authors at Tsinghua, China Construction Bank and BizSeer; National Key R&D Program of China and National Natural Science Foundation support (p.1006). Study bank is anonymized as compA; affiliations alone do not establish its identity. Authors evaluate their own diagnostic system.

## Facts

- Motivating population: "576 failure tickets" spanning "12 months", triggered by application SLO violations at one bank with over 300 applications and over 100 million users (§2.1, pp.997–998). As of 2022; original record analysis. Calendar years and ticket-level data not given in this account. ^f1
- Authors classify root causes by "whether they can be repetitive with historical failures (maybe at different locations)" and report "74.38% recurring failures"; 39.28% involve unavailable third-party services (§2.1, p.998). As of 2022; original classification. These are reported percentages; no integer recurrence numerator is supplied. ^f2
- The definition is "repeated failures of the same kinds at different locations" (§1, p.997). As of 2022; original definition. Examples include different inefficient SQL queries causing high latency. This does not identify repeated occurrence of one unrepaired bug. ^f3
- Separate model evaluation: "502 injected failures" plus "99 real-world failures" (§1, p.997); the real cases are Oracle-database failures over several months (§5.1.1, p.1001). As of 2022; original evaluation. This 601-case population is distinct from the bank's 576-ticket study. ^f4

## Views

- Authors argue recurrence makes learning from historical diagnoses valuable; their DéjàVu model ranks faulty locations/types using metrics and dependency graphs (§§1,3). This supports diagnostic reuse, not a claim that postmortems failed to produce repairs. ^v1

## Summary

The paper supplies a cross-incident recurrence estimate with a broad category-based definition. Most of the paper evaluates automated localization, including injected failures; that evaluation must not be mistaken for observed recurrence or successful permanent remediation. Its operational goal is recommending the component and indicative metric group so an engineer can select mitigation.

## Key numbers

- Motivating study: 576 tickets / 12 months; reported recurrence 74.38%; unavailable-third-party share 39.28% (§2.1).
- Diagnostic evaluation: 601 failures, including 99 real cases (§§1,5.1.1). No table-derived cell counts used in this note.

## Methods and limits

The recurrence taxonomy places many external, hardware and middleware causes in recurring categories and many code/design defects in non-recurring ones. Category repeatability is not a counterfactual estimate of avoidability. The diagnostic model uses separate training/validation/testing sets; its subsecond runtime is neither detection latency nor end-to-end mitigation or repair time. No promised-action inventory, completion tracking or recurrence-prevention comparison is reported. Four evaluation systems cannot establish industry-wide recurrence or general effectiveness (§6.3).
