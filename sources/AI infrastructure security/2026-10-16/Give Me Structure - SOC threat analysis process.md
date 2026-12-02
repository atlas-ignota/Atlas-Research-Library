---
type: "source"
kind: "paper"
title: "‘Give Me Structure’: Synthesis and Evaluation of a (Network) Threat Analysis Process Supporting Tier 1 Investigations in a Security Operation Center"
author: ["Kersten, Leon", "Mulders, Tom", "Zambon, Emmanuele", "Snijders, Chris", "Allodi, Luca"]
issued: "2023-08-07"
publisher: "USENIX Association, SOUPS 2023"
link: "https://www.usenix.org/conference/soups2023/presentation/kersten"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ‘Give Me Structure’: Synthesis and Evaluation of a (Network) Threat Analysis Process Supporting Tier 1 Investigations in a Security Operation Center

**Provenance.** Primary SOC intervention experiment found through analyst-triage searches. Parallel reader and parent checked the [publisher PDF](https://www.usenix.org/system/files/soups2023-kersten.pdf), methods pp.101–102 and results pp.104–106; reader also inspected discussion/appendices. Publisher/university metadata; no DOI found.

**Who is behind it.** Eindhoven University of Technology researchers collaborating with Eindhoven Security Hub; NWO SeReNity/INTERSECT support. Authors developed the process they evaluate. Subjects are newly recruited Tier 1 interns in one SOC.

## Facts

- The corpus contains "178 alerts" from baseline traffic and "22 alerts" from injected attacks, arranged into ten 20-alert scenarios (§4.2, p.102). Attack-alert presentation prevalence is 11%; each scenario contains one attack producing one to four alerts. Original August 2023 experiment. ^f1
- Each of ten analysts investigated 80 alerts. Only 50 of the 200 unique alerts had Tier 2 ground truth, including all 22 injected attack alerts plus 28 sampled others (§4.2, p.102). The scored subset is 44% attack-related, unlike the presented queue. Treatment subjects came in the "first batch", followed by controls; assignment was not randomized. Original August 2023 design. ^f2
- Control analysts correctly escalated 29/44 positive judgments (65.9%); structured-process analysts 39/44 (88.6%), implying 34.1% versus 11.4% misses (§6, pp.104–105): "88.6% (39/44)". Both groups got 53/56 negatives correct. Counts checked against prose and Table 4. Original August 2023 results. ^f3
- Ten minutes per alert is an estimated planning allowance, not observed latency: "average assessment time" (footnote3, p.101). No measured mean/median per-item time is supplied for these decisions. Original August 2023 planning statement. ^f4

## Views

- Kersten and colleagues argue that a structured four-stage, thirteen-step contextual investigation particularly helps attack-related judgments. Their estimated 167% increase concerns odds, not probability; evidence is promising but small and nonrandom (§6.1/Discussion). ^v1

## Summary

This supplies a real human false-negative denominator for contextual security investigation and an actionable process treatment. Most alerts in the presented queue were baseline events, but the labeled evaluation subset intentionally oversampled attacks. The improvement cannot be treated as an established effect at a .01% operational threat rate, nor can the planning allowance be used as measured throughput. Structured information gathering is closer to semantic AI-action auditing than geometric visual search, while the staffing, synthetic attacks and high test prevalence remain substantial differences.

## Key numbers

- Presented corpus 11% injected attack alerts; scored subset 44% (p.102).
- 15/44 versus 5/44 positive misses; negative accuracy 53/56 both groups (pp.104–105).

## Methods and limits

One SOC; five subjects/group; partial ground truth and repeated judgments of some alerts. Cohorts run sequentially. No isolated prevalence manipulation, operational missed-incident census or measured review-time distribution. Archival full text wanted; publisher copy was readable, but broader reproduction permission was not established here.
