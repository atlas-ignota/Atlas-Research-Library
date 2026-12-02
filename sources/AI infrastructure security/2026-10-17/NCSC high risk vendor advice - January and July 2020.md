---
type: source
kind: report
title: "NCSC advice on the use of equipment from high risk vendors in UK telecoms networks"
author: ["National Cyber Security Centre"]
issued: 2020-01-28
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/guidance/ncsc-advice-on-the-use-of-equipment-from-high-risk-vendors-in-uk-telecoms-networks"
accessed: 2026-10-17
license: "Open Government Licence v3.0, except where otherwise stated; Crown copyright"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Telecom supplier assurance and source-to-binary correspondence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NCSC advice on the use of equipment from high risk vendors in UK telecoms networks

**Provenance.** Formal NCSC guidance, first published 28 January 2020 and explicitly updated 14 July 2020. Read from original helper extraction; this note records the July-updated text, not an archived January-only version. Full text: NCSC high risk vendor advice - January and July 2020 - Full text.

**Who is behind it.** NCSC is the government's lead technical cyber-security authority. This is contemporaneous advice to operators, supported by DCMS and wider government; it is not itself the later statutory designated-vendor direction. It combines technical assessment with judgments about national exposure and supply resilience.

## Facts

- The page states it "was first published on 28 January 2020" and "was updated on 14 July 2020" (opening Note). Original version-history statements, accessed 2026-10-17. The update followed the May 2020 US sanctions. ^f1
- National-risk management required official involvement: "Operators should only use an HRV if that HRV has in place a specific risk mitigation strategy, designed and overseen by the NCSC" (§11(g)). As of the July 2020 version; original guidance. ^f2
- HCSEC remained part of the system: the advice "does not replace or supplant the role of the Huawei Cyber Security Evaluation Centre" (§14). As of the July version; original scope statement. ^f3
- The revised mitigation scope included "All existing equipment, including existing 5G equipment" (§17(a)) and remaining pre-sanction equipment (§17(b)), while excluding "Post-sanction 5G equipment" (§18(a)). As of 2020-07-14; original scope distinction, with pre/post defined by adaptation to comply with May's FDPRA. ^f4

## Views

- NCSC states that with post-sanction 5G equipment it could "no longer offer sufficient assurance that the risks arising from the use of such post-sanction manufactured equipment can be mitigated" (§19). This is a changed prospective assurance assessment, not a finding that every existing Huawei build had become malicious. ^v1
- NCSC says the new tools would be unknown and would also require analysis, making oversight "significantly more challenging, and potentially impossible" (§16). It reasons from expected redesign and tool substitution following sanctions, layered on existing engineering weaknesses. ^v2

## Summary

The guidance sets out how operators should constrain high-risk vendors and when they may rely on an NCSC-designed mitigation strategy. It explains that operators cannot independently manage the national risk simply by selecting a supplier and applying ordinary security measures. The advice requires architectural exclusions, exposure limits and continuing involvement by the national technical authority.

The page's version history is essential. Its current historical text includes the July 2020 changes; it must not all be attributed to the original January publication. In July, NCSC narrowed Huawei mitigation coverage to equipment already deployed, remaining pre-sanction products and a transitional treatment of fibre access. Redesigned post-sanction 5G products would be outside the strategy. The additional evaluation burden included unfamiliar tools as well as unfamiliar products.

This document supplies the operative assurance boundary behind the change in procurement advice. It does not say that source inspection had become worthless, nor that existing products had all failed equivalence checks. HCSEC remained important to managing the existing estate. Conversely, retaining a role for HCSEC did not establish sustainable assurance for new equipment. For the detailed technical reasoning about sanctions, alternative components, tools and capacity, see [[NCSC analysis of May 2020 US sanctions on Huawei]]. The government's decision and removal timetable are recorded in the existing ministerial-statement note.

## Key numbers

- 28 January 2020 first publication; 14 July 2020 update (f1).
- 35% access limits in §11 are exposure controls, not evaluation-coverage statistics.

## Methods and limits

Non-binding technical advice in its 2020 setting; the later legal instrument is separate. The July-updated text includes forward-looking assumptions, not measured success with replacement toolchains. No public all-product equivalence denominator or serving-artifact attestation is supplied.
