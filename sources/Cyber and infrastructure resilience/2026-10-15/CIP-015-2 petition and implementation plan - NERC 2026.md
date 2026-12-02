---
type: source
kind: report
title: "Petition of the North American Electric Reliability Corporation for Approval of Proposed Reliability Standard CIP-015-2"
author: ["North American Electric Reliability Corporation"]
issued: 2026-06-18
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/who-we-are/legal--regulatory/filings--orders/nerc-filings-to-ferc/2026/petition-for-approval-of-cip-015-2_signed.pdf"
report-number: "RD26-6-000; NERC Project2025-02"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power internal network monitoring standards"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Petition of the North American Electric Reliability Corporation for Approval of Proposed Reliability Standard CIP-015-2

**Provenance.** Original June 18, 2026 filing and annexes, RD26-6-000, responding to Orders 907/907-A. Found through NERC's current filing index. Read petitionpp.1–22, proposed standard scope, implementation plan and ExhibitF development summary; did not read every annexed comment. Later FERC approval is documented separately by its August 10 order and October 13 burden notice.

**Who is behind it.** NERC proposes the expansion after the Commission rejected its earlier boundary. The drafting team again consists of industry technical participants. The petition is a primary procedural/technical source and an interested defense of the adequacy of its proposed compliance solution.

## Facts

- The final February 24–March 5, 2026 ballot received "87.33% approval" for the standard and 86.93% for the plan; the Board adopted June 17 and NERC filed June 18 (petitionpp.2,7; ExhibitFpp.2–3). As of June 18, 2026; original development record. ^f1
- R1 now includes high-impact BES Cyber Systems and medium-impact systems with ERC, their associated EACMS, PACS and Protected Cyber Assets, plus supporting "Shared Cyber Infrastructure" (petitionpp.10–14; ExhibitA). R2/R3 are unchanged. The revised scope includes access systems outside ESPs rather than imposing all-corporate-network coverage. As of June 18, 2026; original proposed text. ^f2
- An explicit R1 note excludes network activity to/from "non-CIP devices", to/from low-impact BES Cyber Systems, and "between discrete Electronic Security Perimeters" (petitionpp.12,15; ExhibitA). The standard also retains the exemption for entities with no high-impact or medium-with-ERC systems (ExhibitA§4.2.3.6). As of June 18, 2026; original proposed text. ^f3
- The plan carries forward CIP-015-1's initial deadlines and gives the added access-system scope a "twelve (12) month offset" (petitionp.19; ExhibitB). Standard effectiveness is the later of 12 months after CIP-015-1 or the first quarter beginning 12 months after the approving order's effectiveness. Remaining medium systems get 12 months after CIP-015-2 effectiveness; their associated added access systems get 24 months (pp. 19–21; ExhibitB). As of June 18, 2026; original implementation proposal. ^f4
- The requirements retain "risk-based rationale" feed selection (R1.1); the note's exclusions restate the boundary directed by 907/907-A, according to NERC (petitionpp.15–17). As of June 18, 2026; original design claim/text. ^f5

## Views

- NERC says the expanded scope closes the reliability gap by detecting compromise of external access systems before attackers exploit their trusted relationship to operational systems (pp. 1–4,8–11). This is a design rationale, not a demonstrated field detection rate. ^v1
- NERC defends another staged rollout on vendor limits, dispersed installations, design/testing effort and plant outages, while asserting the original BES-system deadlines are preserved (pp. 19–21). It does not provide an itemized national rollout budget. ^v2

## Summary
CIP-015-2 completes the scope correction that FERC ordered while preserving much of the negotiated approach in CIP-015-1. Rather than create a new glossary definition of the CIP-networked environment, NERC directly lists applicable systems in an R1 table. It includes external EACMS/PACS and supporting shared virtual infrastructure, while retaining risk-based traffic-feed selection. The standard explicitly excludes non-CIP endpoints, lows and traffic between separate ESPs.

Its approval process was smoother than the original standard: the initial January 2026 ballot passed at 84.33%, and the final ballot at 87.33%. The Board nevertheless adopted it only in June. The plan layers new compliance dates on top of the original rollout, rather than equating 2026 approval with installed monitoring. On the approved-plan sequence, the original control-center population is due October 1, 2028 and the remaining medium-impact population October 1, 2030; the new external-access-system scope follows a year later, in 2029 and 2031. These dates must be checked against the approving order/official standard, not inferred from a vendor article's use of effective.

This is both evidence of federal persistence and evidence of delay. A second standard can repair a negotiated exclusion, but the correction may still arrive after the original installation horizon and preserve traffic/dependency exclusions that matter for a more demanding survivability threat model.

## Key numbers

- Initial 84.33%, final 87.33% weighted approval; final implementation-plan 86.93% (ExhibitFpp.2–3).
- Final ballot closed March 5; BoardJune 17; filingJune 18, 2026 (petitionp.7).
- Original 36/60-month sequence preserved; expanded scope offset 12 months (ExhibitB).

## Methods and limits
Primary proposal and drafting record; does not establish that INSM is deployed or effective. Clean/redline materials coexist and extraction flattens strike-through into text; use the clean standard for operative language. Full-text annex contains some garbled ballot-export text, which has not been used for factual claims here. Existing CIP inter-ESP/nuclear/distribution exemptions are inherited, not shown to be new lobbying victories in this cycle.
