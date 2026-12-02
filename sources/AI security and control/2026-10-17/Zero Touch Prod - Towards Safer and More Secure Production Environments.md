---
type: source
kind: report
title: "Zero Touch Prod: Towards Safer and More Secure Production Environments"
author: ["Czapiński, Michał","Wolafka, Rainer"]
issued: 2019-10-02
publisher: "USENIX SREcon19 Europe/Middle East/Africa"
link: "https://www.usenix.org/conference/srecon19emea/presentation/czapinski"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Zero Touch Prod: Towards Safer and More Secure Production Environments

**Provenance.** Google Borg SRE presentation, found by a parallel reader through targeted searches for production emergency-use measurements. Read all 29 pages of the [official slide deck](https://www.usenix.org/sites/default/files/conference/protected-files/srecon19emea_slides_wolafka.pdf). The event page spells the author Michał; the slide title spells Michael. This is an earlier presentation of the 2020 book’s Zero Touch Prod lineage, not independent confirmation.

**Who is behind it.** Czapiński and Wolafka are Google Borg SREs in Zurich, according to the slides. Practitioner descriptions and advocacy for a Google production-safety approach; no independent control audit.

## Facts

- If the approval service fails, the slide lists “request unilateral operation with justification”; if the proxy is unavailable it lists temporary production-group membership (PDF p.23, What could possibly go wrong?). As of 2019 presentation; original design contingency. It suggests alerting security for review rather than describing a measured review-completion rate. ^f1
- The adoption framework’s proposed metrics include “frequency of using emergency procedures (for non emergencies)” (PDF p.25). As of 2019; original measurement recommendation, with no published values, observation window or denominator. ^f2
- The deck reports that approximately 13% of in-scope outages “could have been prevented/mitigated with ZTP” (PDF p.8). As of 2019; original counterfactual classification/extrapolation claim. The sample size is not disclosed. This is neither observed production benefit nor emergency-access frequency. ^f3
- The 0.1% per-engineer major-outage probability appears under “Assumptions” and is introduced conditionally (PDF p.16). As of the 2019 presentation; original scenario input, not a measured error rate. ^f4

## Views

- The presenters recommend combining delegated authority, safety checks and rate limiting with safe proxies, approval and audit logs, plus organizational adoption dashboards (pp.10–12, 19–25). They explain that verified provenance alone cannot prevent an SRE from stopping a service or restoring a vulnerable old version (p.17). ^v1

## Summary

The presentation makes the gap between reviewed software and operational authority concrete. A provenance-aware job controller can ensure that binaries and configuration were reviewed, yet a sufficiently privileged operator may still take a service down or choose an unsafe older version. Safe proxies provide a central place to request approval before live operations and to limit data queries and the rate of change.

The fallback sequence is especially useful: approval-service failure may permit a justified unilateral action, dependency failure may invoke alternative logging or proxy breakglass, and proxy failure may restore temporary direct privileges. These are described availability contingencies, not a disclosure of how often operators used them. The presenters explicitly recommend tracking non-emergency uses of emergency procedures but do not publish that metric. The 13% counterfactual outage estimate and a separate assumed individual-error probability are not substitutes for a use-count series.

## Key numbers

- Approximately 13% counterfactual preventable/mitigable outages, PDF p.8 (^f3).
- The 0.1% individual-error probability on p.16 is a scenario assumption, not an empirical error rate.

## Methods and limits

Public slides, with diagram labels and short descriptions; no underlying outage coding, raw logs or compliance dashboards. Twenty-nine PDF pages include an effectively empty final page. Emergency fallbacks are described without their detailed authorization procedure.
