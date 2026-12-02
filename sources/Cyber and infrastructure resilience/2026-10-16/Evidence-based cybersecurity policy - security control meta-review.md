---
type: "source"
kind: "paper"
title: "Evidence-based cybersecurity policy? A meta-review of security control effectiveness"
author: ["Woods, Daniel W.","Seymour, Sezaneh"]
issued: "2023-09-02"
publisher: "Journal of Cyber Policy"
link: "https://doi.org/10.1080/23738871.2024.2335461"
doi: "10.1080/23738871.2024.2335461"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Evidence-based cybersecurity policy? A meta-review of security control effectiveness

**Provenance.** Read the publisher PDF from the [University of Edinburgh repository](https://www.pure.ed.ac.uk/ws/portalfiles/portal/469312294/WoodsSeymourJCP2024Evidence-basedCybersecurityPolicy.pdf), including search, results, limitations and conclusion. DOI helper verified title and authors, but returns issued 2023-09-02; retained that field as instructed. The PDF says volume 8(3), 2023, pp. 365–383, and first online **7 April 2024**; its acceptance is 19 January 2024. These dates must not be treated as identical. Evidence-based cybersecurity policy - security control meta-review - Full text

**Who is behind it.** Woods lists Edinburgh, Coalition and British University in Dubai affiliations; Seymour lists Coalition. They combine academic methods and insurer access, while working for an insurer selling security services. The paper reports no potential conflict; the affiliations remain relevant. CC BY 4.0 publisher version.

## Facts

- The corpus contains “18 papers” and extracts “128 variables” (§3, pp. 369–370), eleven industry studies and seven academic studies. Search covered academic reviews, major insurance producers and opportunistic vendor/practitioner leads; studies before 2017 were excluded. Original review, online April 2024. ^f1
- They compared “relative effect sizes” (§3.2), because outcome definitions, statistical models and measurement systems prevented a common absolute estimate. This is a qualitative comparison of rankings, not a pooled causal meta-analysis. Original methods, 2024. ^f2
- The review concludes Marsh's practice associations are “vulnerable to confounding variables” (§4.2.9, p. 374) because they are univariate. It also notes that scans cover externally visible systems while questionnaires cover more practices at the cost of self-report error (§4.1). Review assessment, not a new incident dataset. ^f3

## Views

- Woods and Seymour rank attack-surface reduction and patch cadence as the most consistently predictive practices. They regard configuration and ongoing administration as better supported than a universal product checklist (§§4.3, 6). No pooled confidence intervals or standardized intervention effects are supplied. ^v1
- They argue that account-level MFA efficacy and smaller organization-level associations may differ because of rollout quality, threat profiles or confounding; these are competing explanations, not tested mediators (§4.2.3). ^v2
- They favor public vulnerability information and better incident datasets, while acknowledging opportunistic grey-literature search, commercial publication bias and outcome/measurement heterogeneity (§5). ^v3

## Summary
The paper is a high-yield map of a thin, heterogeneous evidence base. Its evidence spans real attackers and real systems, but those systems range from individual accounts and infected devices to entire insured organizations. Claims measures are closer to economic outcomes than malware detections, though some reports also contain circumstances handled without a formal claim. Different units and baselines explain why effect magnitudes should not be transferred directly.

Its broad ranking is driven by recurring predictive findings on reducible attack surface and patch responsiveness. It finds more limited and less consistent organization-level evidence on monitoring, identity management, email filtering and MFA. This does not establish that less-studied controls are ineffective. Successful recovery is distinguished from merely having backups, although the review's bibliography points the Arete recovery findings to **Reining in Ransomware**; the actual tables were located and read in the earlier **Mitigating Ransomware's Impact**, kept separately in this run.

Several review details need primary-source correction. Table 1 gives Marsh a long historical window, while Marsh's actual matched comparison uses November 2020–November 2021. The review describes broad rankings as effectiveness, although many underlying studies measure predictive correlations. Its normative case for process-focused policy therefore has stronger support than any claim to have identified precise causal savings from individual controls.

## Key numbers

- 18 studies, 128 variables; eleven industry and seven academic (§§3–4).
- No pooled numerical control effect; individual values should be taken from the original notes.

## Methods and limits
Partly systematic academic search, opportunistic grey literature, no common estimand or publication-bias correction. Many reviewed firms sell the measured services. Related insurer datasets can overlap, so repeated reports are not necessarily independent replications. Review-level evidence cannot substitute for primary sample, period, denominator and selection checks.
