---
type: "source"
kind: "paper"
title: "AI Incident Monitoring through a Public Health Lens"
author: ["Abraham, Sophia","Chen, Taiye","Chhun, Cyril","Jaramillo-Gutierrez, Giovanna","Mylius, Simon","Raaj, Sayash","Slattery, Peter","McGregor, Sean"]
issued: "2026-04-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.19914"
arxiv: "2604.19914"
accessed: "2026-10-13"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI policy and governance","Epistemics and persuasion"]
topics: ["Public AI incident databases and coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI Incident Monitoring through a Public Health Lens

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 header/affiliations, introduction/framework caveats, exposure constructions, selected AV comparisons, deepfake phase-label explanation, before/after methods and exposure-adjusted limitations. Code, figures, raw data and cited intervention histories not independently audited. Editions/copies: [arXiv edition](http://arxiv.org/abs/2604.19914); [arXiv edition](https://arxiv.org/html/2604.19914v1).

**Who is behind it.** Authors affiliated with Arcadia Impact AI Governance Taskforce, Arcola AI, MIT FutureTech and Responsible AI Collaborative. Practitioner-oriented incident-governance preprint; funding not checked. Stronger policy-effect claims require independent evidence.

## Facts

- Authors explicitly limit inference from media-reported incidents and describe phase mapping as interpretive. Exact excerpt: "reporting patterns rather than ground-truth incident rates" ([section 2, introductory caveats](https://arxiv.org/html/2604.19914v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Deepfake exposure proxy uses eight repositories and a 24-month depreciation half-life. Source itself says it captures tool availability, not exposure-adjusted risk. Exact excerpt: "GitHub Stars" ([section 2.2 Table 1; section 4; Appendix C.1 Table 22](https://arxiv.org/html/2604.19914v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Abraham and colleagues favor expert-interpreted public-health-style phase declarations informed by statistical diagnostics and deployment context. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: imperfect exposure, jurisdiction mismatch, uncontrolled intervention comparisons and interpretive labeling prevent treating these outputs as calibrated risk or proven policy effectiveness. This is an importer inference. ^v2

## Summary

The authors adapt public-health surveillance concepts to AI incident monitoring, separating harmful-event frequency, deployment exposure and reporting propensity. Their pipeline combines delay correction, exposure denominators, media adjustment and latent-state or changepoint analysis, with six governance-oriented phases. They ultimately emphasize expert interpretation because model outputs cannot determine risk reliably from available incident data. The autonomous-vehicle case contrasts media-reported AIID incidents with California regulatory records; the deepfake case instead constructs exposure from GitHub stars for eight repositories, depreciated over a twenty-four-month half-life. This measures tool availability rather than actual use or victim exposure.

The quantitative outputs require several qualifications. A downward autonomous-mile-adjusted trend has p=0.274, and the numerator includes incidents beyond the California denominator's jurisdiction. The paper also labels a January 2019–February 2025 overlap as eighty-five months, inconsistent with seventy-four inclusive calendar months; dependent agreement statistics therefore need record-level checking. Deepfake phase labels change when interpretive governance judgment overrides the six-phase mapping rules.

Intervention comparisons are uncontrolled before/after tests. Deepfake analyses compare three-month windows with multiple-testing correction, but explicitly call the results temporal associations vulnerable to concurrent events and secular trends. The inferential target is structured situational awareness from noisy reporting signals, not calibrated incident probabilities, demonstrated intervention effects or a defensible ranking of platform versus governmental policies.

## Key numbers

- Deepfake exposure proxy uses eight repositories and a 24-month depreciation half-life. Source itself says it captures tool availability, not exposure-adjusted risk. (section 2.2 Table 1; section 4; Appendix C.1 Table 22; see Facts.)

## Methods and limits

AIID reporting time series, regulatory AV records, reporting-delay correction, exposure/media adjustments, HMM/changepoint phase analysis and expert interpretation. Deepfake before/after windows three months; AV windows six months; no randomized or untreated-comparator design.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 header/affiliations, introduction/framework caveats, exposure constructions, selected AV comparisons, deepfake phase-label explanation, before/after methods and exposure-adjusted limitations. Code, figures, raw data and cited intervention histories not independently audited. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Scope f3 specifically to deepfake analysis, Appendix C.7: independent-sample t-tests compare three-month windows and are explicitly descriptive temporal associations. The AV analysis in Appendix B.3 instead uses six-month windows.
- Section 3.1 labels January 2019–February 2025 as 85 months, whereas inclusive calendar arithmetic is 74. Do not silently repair its agreement statistics without verifying the underlying series.
- Section 3.1 and Appendix B.8 report per-mile downward trend p=0.274, not statistically significant. AIID numerator is multi-jurisdictional while the autonomous-mile denominator is California-only.
- Section 4.1 intentionally uses an unmitigated deepfake label despite six-phase rules classifying the same segment as mitigated. Preserve this interpretive choice; phase labels are not observed causal states.
- ArXiv v1 header gives 2026-04-21; manuscript displays November 2025.
