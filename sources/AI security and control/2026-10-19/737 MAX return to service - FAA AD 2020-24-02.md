---
type: "source"
kind: "standard"
title: "Airworthiness Directives; The Boeing Company Airplanes (AD 2020-24-02)"
author: ["Federal Aviation Administration"]
issued: "2020-11-20"
publisher: "Federal Register"
link: "https://www.govinfo.gov/content/pkg/FR-2020-11-20/pdf/2020-25844.pdf"
report-number: "AD 2020-24-02; Amendment 39-21332; 85 FR 74560"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["737 MAX MCAS override and recovery evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Airworthiness Directives; The Boeing Company Airplanes (AD 2020-24-02)

**Provenance.** Binding FAA return-to-service AD, found through FAA/GovInfo searches and read in its published final version. Read summary and preamble, operative paragraphs (a)–(n), and the Runaway Stabilizer image at p.74588, which is absent from text extraction and was rendered locally for visual checking. 737 MAX return to service - FAA AD 2020-24-02 - Full text. Companion technical rationale: [[737 MAX return to service - FAA review November 2020]].

**Who is behind it.** FAA issued the final rule under 14 CFR part 39. It is primary evidence of mandatory US airworthiness conditions, and the regulator's response to public comments, rather than an independent investigation of the accidents. The rule incorporates Boeing service information; the proprietary service documents were not independently audited here.

## Facts

- Issue/signature and commencement differ: "Issued on November 18, 2020" (p.74593); "This AD is effective November 20, 2020" (paragraph (a), p.74584). Original legal text. This is not evidence that all airlines resumed flights on either date. ^f1
- The AD requires replacement FCC software on both computers "Before further flight" (paragraph (g), p.74584), alongside AFM revisions, MDS software, stabilizer-wire rerouting, AOA sensor tests and an operational-readiness flight (paragraphs (h), (j)–(n), pp.74585, 74592–74593). As mandated November 2020; original requirements for the applicable fleet. ^f2
- The redesign allows "only one activation of MCAS per sensed high-AOA event" and preserves control "by using only the control column" (Summary of Final Rule, p.74561). As adopted November 2020; original regulator explanation of required software. Sensor comparison disables MCAS/Speed Trim when disagreement exceeds 5.5 degrees for the specified duration; the companion review explains the detected-failure exception. ^f3
- The mandatory runaway procedure triggers if uncommanded movement occurs "continuously or in a manner not appropriate for flight conditions" (Figure 3 to paragraph (h)(4), p.74588). As required November 2020; exact published checklist image, visually verified. The trigger covers more than an uninterrupted classic runaway. ^f4
- Initial recalled actions include disengaging autopilot and autothrottle, controlling attitude and airspeed, and "Use main electric stabilizer trim to reduce control column forces" (Figure 3, p.74588). As required November 2020; original mandatory sequence. These steps precede conditional use of the cutout switches. ^f5
- If runaway continues after autopilot disengagement, the checklist says "place both STAB TRIM cutout switches to CUTOUT"; if it still continues, grasp and hold the trim wheel, then use manual trim (Figure 3, p.74588). As required November 2020; visually verified original text. ^f6
- Manual fallback has physical conditions: "A two-pilot effort may be used" and "Reducing airspeed reduces airloads on the stabilizer" (Figure 3, p.74588). As required November 2020; original notes. They do not establish that manual trim is effortless at every airspeed or mistrim. ^f7
- The AD supersedes the earlier directive that already supplied runaway-stabilizer procedures (Summary, p.74560: "AD 2018–23–51"). The final-rule preamble says pilots need ground training and "flight training in a full flight simulator" (Related Actions, p.74560). As of November 2020; original history and FAA operational-evaluation conclusion. The training program requirements are associated approvals, not an additional equipment-installation paragraph of this AD. ^f8

## Views

- FAA concludes the mandated corrections appropriately address the identified unsafe condition (Conclusion, p.74583). Its stated basis includes control-law changes, monitoring, procedures and evaluation; this is a regulatory determination, not a quantified counterfactual claim about either accident crew. ^v1

## Summary

The directive makes the return-to-service remedies mandatory for its defined 737-8/-9 applicability. It replaces the 2018 emergency response, which chiefly supplied crew instructions, with required software, display, wiring, testing and manual changes. Its preamble explains the safety properties of the new flight-control laws: sensor comparison, bounded activation and retained pitch control through the control column. The technical review gives the implementation details and exceptions.

The legally incorporated runaway checklist is particularly useful for studying practical override. It first calls for firm column control, disengagement of automation, thrust and airspeed management, and electric trim to reduce forces. If the runaway persists after autopilot disengagement, both cutout switches go to CUTOUT. Continued movement requires holding the trim wheel; manual trimming follows. The checklist also warns that two pilots may be needed and that reducing speed reduces manual effort. Thus cutting electrical power is one part of a coordinated recovery sequence, with consequences for the remaining means of controlling stabilizer position.

Publication and legal commencement occurred November 20, two days after signature and the public return-to-service announcement. Actual operation remained conditional on completing applicable work and training. The AD establishes required remedies and the regulator's rationale. It does not settle disputed accident causation or establish a universal time window in which recovery was feasible.

## Key numbers

- Signed November 18; published/effective November 20, 2020 (^f1).
- One activation per high-AOA event; more than 5.5 degrees sensor disagreement for a specified duration disables MCAS/Speed Trim (p.74561; ^f3).

## Methods and limits

Read the operative legal text and visually verified Figure 3. Other raster checklists omitted by PDF extraction are not quoted. No numerical cost estimates are used from the flattened cost table. This note records the 2020 historical return-to-service conditions, without asserting that this AD is the only subsequent MAX requirement.

## 2026-10-19 - codex-1 - gpt-6 - Predecessor directive checked directly

**Provenance.** Read the December 11, 2018 corrected republication of AD 2018-23-51, including both raster procedure inserts, and visually rechecked this AD's Figure 3 at p.74588. Separate primary note: [[737 MAX post-Lion-Air instructions - FAA AD 2018-23-51]].

### Facts

- The 2018 instruction already said electric trim could neutralize column forces before cutout (Figure 2, p.63564: "before moving the STAB TRIM CUTOUT switches to CUTOUT") and required leaving switches off for the flight. The 2020 Figure 3 explicitly adds "Use the control column and thrust levers to control airplane pitch attitude and airspeed" and notes the benefit of reducing airspeed (p.74588). Original legal texts, compared as of their respective 2018/2020 editions. An instruction's presence does not establish successful crew comprehension or execution. ^f20261019c1supp1

### Limits

The 2018 Federal Register rule was reprinted after a truncated Figure 2 sentence; use its corrected edition. This comparison concerns required text, not a finding about either accident crew or evidence that manual retrimming was feasible at every point in a flight.
