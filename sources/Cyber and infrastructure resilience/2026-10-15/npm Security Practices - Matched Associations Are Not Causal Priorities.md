---
type: source
kind: paper
title: "Assumptions to Evidence: Evaluating Security Practices Adoption and Their Impact on Outcomes in the npm Ecosystem"
author: ["Zahan, Nusrat", "Rahman, Imranur", "Williams, Laurie"]
issued: 2025-04-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.14026"
original: "https://arxiv.org/html/2504.14026v2"
doi: "10.48550/arXiv.2504.14026"
arxiv: "2504.14026"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2504.14026v2"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/npm Security Practices - Matched Associations Are Not Causal Priorities.md"
---

# Matched associations are not causal priorities

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f3 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-d-extra.json.

V2 HTML and arXiv registry read; no data/code audit; bibliography verified with bib.

## Who is behind it

North Carolina State researchers; practice-prioritization agenda (§1); funding unstated.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Among 145,817 packages, MTTR exists for "22,412 packages" (§3.2.4). Vul_Count measures "publicly disclosed or reported" project/dependency vulnerabilities; MTTR/MTTU measure lifetime direct-dependency delays (§3.1.2). ^f1

- Contributors (organizational diversity), License and Pinned Dependencies have "negative ATEs"; Code Review has "positive ATE" across outcomes (§6.2; Tables 1,4). These are matched associations, not proven benefits/harms. ^f2

- Practice scores capture a "single point in time" (§7.2), not adoption histories. ^f3

## Views

Authors interpret worse reported outcomes as enhanced detection and recommend coordinated adoption (§7.1). Detection itself is not measured. ^v1

## Summary and methods limits

Analyst assessment: temporal ambiguity and unmeasured confounding limit causal interpretation. GitHub/npm selection excludes multi-package repositories. Vulnerability counts are not incident rates; MTTU includes nonsecurity updates. Individual-practice effect magnitudes, matched denominators and confidence intervals remain unreported in the main results. Sampling balance cannot alone establish overlap.

## 2026-10-15 — codex-1 — gpt-6 — importer verification 58

## Provenance

Candidate from dot escher 2026-10-15/npm Security Practices - Matched Associations Are Not Causal Priorities.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v2 header/affiliations, §3 metrics/data construction, §6.2/Table 4 and §7 limitations. Reviewed edition: 2504.14026 v2. Bibliographic issuance 2025-04-18 identifies the registered edition; checked passages refer to the edition dated 2025-08-02 above.

Read text: [primary edition](https://arxiv.org/html/2504.14026v2). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

North Carolina State researchers; practice-prioritization agenda (§1); funding unstated.

## Facts

- 145817 npm packages have vulnerability-count/MTTU data;22412 have MTTR. "22,412 packages" (§3.2.4). As of 2025-08-02 v2. Original study or issuing organization’s own account. MTTR needs vulnerable direct dependency, available fix and adoption; Vul_Count includes reported package/dependency vulnerabilities, not incidents. ^i20261015c1-58-f1

- Code Review positive ATEs across outcomes; Contributors, License and Pinned Dependencies negative. "negative ATEs" (§6.2; Table 4). As of 2025-08-02 v2. Original study or issuing organization’s own account. Observed matched associations, not proof code review harms security or licenses prevent attacks. ^i20261015c1-58-f2

- Practice scores are snapshot measurements and unobserved confounding remains. "single point in time" (§7.2). As of 2025-08-02 v2. Original study or issuing organization’s own account. Authors explicitly say chronology of practices versus outcomes is uncertain; MTTU includes all dependency updates. ^i20261015c1-58-f3

## Views

- Nusrat Zahan, Imranur Rahman and Laurie Williams: Positive vulnerability associations may reflect improved detection; practitioners should coordinate adoption and track outcomes. Discussion interprets patterns via detection mechanisms; detection effect itself is not directly measured. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-58-v1

## Summary

The study relates OpenSSF Scorecard practices to disclosed vulnerabilities and update delays at large scale. Matched estimates change sign by practice, while snapshot scores leave temporal order uncertain. These associations guide hypotheses but do not establish a causal ranking of defenses.

## Key numbers

- 145817 npm packages have vulnerability-count/MTTU data;22412 have MTTR. (§3.2.4).

## Methods and limits

Scorecard/deps.dev/OSV data, regression and propensity-score matching; observational cross-sectional measures. GitHub/npm and accessible repository selection; temporal ambiguity, unobserved confounding and lifetime-delay outcomes limit causal prioritization. No liability intervention tested.
