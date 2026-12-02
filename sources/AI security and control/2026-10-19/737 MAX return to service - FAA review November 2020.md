---
type: "source"
kind: "report"
title: "Summary of the FAA’s Review of the Boeing 737 MAX: Return to Service of the Boeing 737 MAX Aircraft"
author: ["Federal Aviation Administration"]
issued: "2020-11-18"
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/sites/faa.gov/files/2022-08/737_RTS_Summary.pdf"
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

# Summary of the FAA’s Review of the Boeing 737 MAX: Return to Service of the Boeing 737 MAX Aircraft

**Provenance.** Final FAA account of the design, training and maintenance changes permitting return to service, found through official FAA searches. Read executive material and printed pp.20–33, 35, 56–57 and 76–78. 737 MAX return to service - FAA review November 2020 - Full text. The binding instrument is separately noted as [[737 MAX return to service - FAA AD 2020-24-02]].

**Who is behind it.** FAA is the State-of-Design regulator and original certifier, assessing its own corrective process. It retained MCAS-related compliance findings, while Boeing supplied most substantiating analyses and tests (p.35). The report describes engineering justification and regulatory acceptance; it is not an independent accident investigation or evidence of long-term operational effectiveness.

## Facts

- Original electric counter-trim reset the malfunction: MCAS could issue another nose-down command "after five seconds" after pilot release (§13.2, p.77). As described November 18, 2020; original regulator technical account, consistent with KNKT. Interrupting an activation was different from permanently disabling the function. ^f1
- The replacement logic allows "only one activation of MCAS per sensed high-AOA event" (§13.2, p.77; detailed logic §6.1.2, p.24). It no longer resets on pilot electric trim; up to 2.5 degrees cumulative nose-down stabilizer movement is allowed for an event, depending on Mach. Pilot trim can interrupt it and a residual command can resume within that cumulative allowance if AOA remains elevated and increases. As specified November 2020; original redesign description. ^f2
- An independent maximum-command limit preserves "maneuver capability through control column inputs alone" (§6.1.5, p.27). The reference compares current stabilizer position with initial activation position and disables MCAS and Speed Trim for the flight at the limit; no pilot intervention is needed to activate this safeguard. As specified November 2020; original technical account. This is more precise than saying pilots must always find the cutout switches before losing authority. ^f3
- Two AOA inputs are normally compared; a difference "greater than 5.5 degrees for a specified duration" disables MCAS and Speed Trim for the flight (§6.1.3, p.25). As specified November 2020; original technical account. The report does not disclose that duration in this passage. ^f4
- The sensor rule has an explicit exception: after a detected electrical failure, "MCAS and Speed Trim will continue to operate using the available valid AOA signal" (§6.1.3, p.26). Another independent failure could still cause one limited command. As specified November 2020; original technical account. Avoid the unqualified claim that revised MCAS can never operate on one sensor. ^f5
- Either pilot can interrupt MCAS with control-wheel electric trim; crews can set the pedestal switches to CUTOUT "to stop and disable MCAS" (§6.1, p.23). MCAS still bypasses aft-column cutout, and the software monitor does not inhibit trim down when MCAS Engage is true (§6.1.6, p.27). As specified November 2020; original description. Preservation of column control comes from authority limits, not removal of every MCAS/column-cutout exception. ^f6
- The revised runaway checklist adds thrust/airspeed control as memory actions and a note that "reducing airspeed eases effort needed for use of manual trim" (§6.5, p.33). As specified November 2020; original account of required procedural changes. See the AD note for the visually checked complete sequence. ^f7
- Training changes included "737 MAX ground and flight training" in Appendix 7 of the FSB report (§7, p.35); AFM changes, FCC/MDS software, wiring separation, AOA tests and an operational-readiness flight were return-to-service steps (§11.6, pp.56–57). As described November 2020; original regulator account, with binding requirements separately checked in the AD. ^f8

## Views

- FAA concludes that design, procedure and maintenance changes "effectively mitigate the airplane-related safety issues" contributing to the accidents (§13, p.76). Its reasoning combines sensor monitoring, command limits, cross-computer monitoring and training; the conclusion is regulatory acceptance, without a numerical residual-risk confidence interval. ^v1
- FAA's stated recognition/response goal is to avoid dependence on the timeliness of a non-normal procedure (§5.2, p.21). The engineering response therefore changes the system as well as the instructions given to pilots. This is an FAA design criterion, not a claim that every conceivable runaway fault has become harmless. ^v2

## Summary

The final review separates three weaknesses in the original MCAS design: one erroneous sensor could trigger it; pilot electric trim reset its command allowance; and repeated incremental commands could accumulate stabilizer mistrim beyond what elevator input could counter. The redesign addresses each mechanism. Sensor comparison and signal processing reduce erroneous activation; event logic limits cumulative movement during a high-AOA event; an additional maximum-command limit preserves maneuvering capability with column input alone. Cross-FCC monitoring addresses other computer-generated trim failures.

The detailed description qualifies simplified public explanations. Revised MCAS can still use one valid sensor after a detected failure of the other. Electric trim can interrupt a command without necessarily exhausting the entire event allowance. Aft-column cutout remains bypassed while MCAS is engaged. Accordingly, the central authority change is the bounded stabilizer effect and retained elevator capability, rather than a universal rule that pulling back shuts MCAS off.

The operational changes also acknowledge the physical consequences of cutting out electric trim. Revised checklists emphasize reducing column forces with electric trim, controlling thrust and airspeed, and anticipating manual-trim effort. Training and maintenance changes accompany the software, including AOA testing before return. FAA reports acceptance based substantially on Boeing-developed data and regulator review. Its account supports what was approved and why; later service reliability, and the recoverability of either historical accident at each instant, need separate evidence.

## Key numbers

- Maximum 2.5 degrees cumulative nose-down stabilizer command per high-AOA event, varying with Mach (p.24; ^f2), not aircraft pitch angle.
- More than 5.5 degrees AOA disagreement for a specified duration disables MCAS/Speed Trim (p.25; ^f4).
- Original reset delay: five seconds after electric-trim release (p.77; ^f1).

## Methods and limits

Technical design description and regulatory compliance synthesis, with most underlying analyses/tests supplied by Boeing (p.35). This note does not use flattened safety-item tables to establish numerical results. The FAA's statement that an issue was resolved is distinct from a final accident-investigation finding, a legal requirement, or later fleet performance.
