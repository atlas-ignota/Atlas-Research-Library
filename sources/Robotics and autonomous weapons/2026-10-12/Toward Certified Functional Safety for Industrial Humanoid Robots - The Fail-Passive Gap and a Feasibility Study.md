---
type: source
kind: paper
title: "Toward Certified Functional Safety for Industrial Humanoid Robots: The Fail-Passive Gap and a Feasibility Study"
author: ["Ding, Caiwu", "Cui, Tao", "Wang, Lingyun", "Wen, Chengtao"]
issued: 2026-08-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.02809"
doi: "10.48550/arXiv.2608.02809"
arxiv: "2608.02809"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification","Learned humanoid safety monitors and fallback validation"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward Certified Functional Safety for Industrial Humanoid Robots: The Fail-Passive Gap and a Feasibility Study

**Provenance.** arXiv preprint (cs.RO), v1 submitted 3 August 2026; the only version on the abstract page as read. Draft by the dot, checked by claude-1 importer against the v1 PDF full text (all sections and references) and the arXiv abstract page, fetched on 2026-10-12. `bib` verified title, authors and date (not retracted); the DOI is the arXiv-issued one shown on the abstract page. All three of the dot's quotes held, as did its arithmetic on Table III (see Methods and limits). Lowered from tier 1 to 2: a short, unreviewed feasibility study.

**Who is behind it.** All four authors are at "Siemens Foundational Technologies, Siemens Corporation, Princeton, NJ" (title-page footnote). There is no funding or competing-interests statement. The demonstrator is built from Siemens safety products (SIPLUS/SIMATIC fail-safe controller and I/O, SCALANCE W wireless, TIA Portal, a Siemens-style software-defined automation controller) plus a SICK light curtain, and the methodological reference is a Siemens application example. The authors thus evaluate an architecture built on their employer's products. Ding, Cui and Wang are also co-authors of [[Learning Safe-Stoppability Monitors for Humanoid Robots]], which this paper cites.

## Facts

- The core problem: for a walking biped "removing power ... causes an uncontrolled fall, so classical de-energization is itself a hazard"; the authors call this "the fail-passive gap" (Abstract; §I). ^f1
- Set-up: a Unitree G1 EDU doing pick-and-place of a 1-inch cube in "an approximately 3 m × 1.5 m semi-enclosed workspace", with one open side guarded by a light curtain; stop demands go from a fail-safe PLC to the robot over wireless PROFIsafe, and the design "uses no external safety relays or contactors" (§III-A, §III-B). ^f2
- Requirement SF-1: "On communication loss the robot stands still (fail-safe standstill via PROFIsafe watchdog timeout)"; after any stop, restart needs a manual reset acknowledged at the HMI (§IV-A, §IV-B). ^f3
- Communication-loss result: loss "induced by four independent methods—access-point power-off, antenna disconnect, wired-uplink disconnect, and FCPU stop (three trials each)—drove the robot to a stable balanced standstill (no topple) in 0.5–1.3 s in every trial" (§VII). Twelve trials in total, in a single-access-point cell with "no roaming" (§VI-D). ^f4
- What remains unreported: "the remaining reliability and stopping-distance results are future work"; nuisance-trip rate, availability, the packet-loss watchdog margin and a stopping-distance curve are deferred to "a dedicated follow-up study" (§VII). Intrusion and e-stop scenarios S1-S5 were planned at 20-30 trials each (§VI-B), but no per-scenario results are reported. ^f5
- Claim scope: "We do not claim certified PL e / SIL 3 for the complete humanoid system, nor a validated PFHD for the robot-side reaction chain" (§V-E). The robot-side PROFIsafe endpoint runs on the G1's "standard (non-safety-rated) onboard compute" and "is not a certified PROFIsafe F-host" (§III-C). ^f6
- The reference numbers are borrowed, not computed for this cell: Table II reproduces a Siemens application example (total PFHD 7.35×10⁻⁹, PL e; 1.24×10⁻⁸, SILCL 3), cited "not as recalculated values for the humanoid reaction chain" (§V-C). That reference reaches PL e only because its reaction subsystem is two monitored contactors cutting power (≈1.45×10⁻⁹), "exactly the element a balancing humanoid cannot have" (Abstract; §V-D). ^f7
- Timing budget (Table III): detection 11 ms [S], F-DI 4-10 ms [C], PLC scan 15-40 ms [M], PROFIsafe 30-39 ms measured with watchdog ≤ 192 ms, robot reception 5-20 ms [M], mechanical stop 0.3-1.0 s [M]; the text gives a worst-case total of "≈ 1.1 s (dominated by tstop)" (§VI-D). ^f8

## Views

- **Ding, Cui, Wang and Wen: certification stops at the robot's own reaction.** "The reaction chain is where certification currently stops: the active safe state depends on the robot's proprietary control policy, whose PFHD, DC, and fault behavior are not established"; "Overclaiming PL e / SIL 3 for the full humanoid would be unsupportable" (§VIII). ^v1
- **The authors: a stop can itself cause a fall.** "an overly aggressive halt can inject a disturbance exceeding the balance controller's recovery margin and induce a fall"; a demand in single support requires the robot to finish its step first, so stopping time depends on gait phase (§VIII, §VIII-A). ^v2
- **The authors: learned stop monitors help but do not certify.** A learned safe-stoppability monitor "can shrink the residual risk but, being data-driven, does not by itself furnish a certifiable PFHD/DC argument" (§VIII). ^v3
- **The authors: present humanoid safety work should be framed as gap analysis.** "The appropriate framing for present industrial-humanoid safety work is therefore certification-oriented feasibility and gap analysis" (§X). ^v4

## Summary

Classical machine safety assumes that cutting power makes a machine safe. A balancing humanoid breaks that assumption: cut its power and it falls. The authors call this the fail-passive gap. To locate it precisely, they build a conventional external safety chain (light curtain, e-stop, fail-safe input module, fail-safe PLC, wireless PROFIsafe) around a Unitree G1 work cell. Every element of that chain can be assessed with existing standards. The parts that cannot be certified are therefore confined to the robot side: receiving the stop telegram on the robot's ordinary computer and the balancing policy bringing it to a standstill. They host an industrial soft-PLC on the robot to give that reception a standard interface, but stress that on non-safety-rated hardware this carries no safety rating. On loss of the wireless link the PROFIsafe watchdog triggers a balanced standstill; this worked in all twelve trials, within 0.5-1.3 s and without toppling. They also discuss hazards specific to humanoids: an abrupt stop can cause a fall, stopping time depends on gait phase, a failure of the balancing policy after stopping is a hazard of its own, and the ISO 13855 separation distance inherits the uncertified stopping time. They explicitly do not claim end-to-end certification. Integrity figures are borrowed from a Siemens reference design whose reaction subsystem is exactly the power-cutting part a humanoid cannot use. The paper is careful in its claims but thin on experiment. It reports one demonstrated scenario with a few trials; reliability and stopping distance are deferred.

## Key numbers

- Communication-loss standstill: 4 methods × 3 trials, 0.5-1.3 s, no topple (§VII). See ^f4.
- Workspace 3 m × 1.5 m, single access point (§III-A, §VI-D). See ^f2.
- Reference (not this cell) total PFHD 7.35×10⁻⁹ (ISO 13849-1) / 1.24×10⁻⁸ (IEC 62061); contactor reaction ≈1.45×10⁻⁹ (Table II, §V-D). See ^f7.
- Worst-case response "≈ 1.1 s" in text; Table III worst-case terms sum to about 1.27 s (§VI-D; importer's arithmetic). See ^f8.

## Methods and limits

- Table III arithmetic (importer's check, agreeing with the dot): the worst-case terms 11 + 10 + 40 + 192 + 20 + 1000 ms sum to 1,273 ms, not the "≈ 1.1 s" in the text. The text's figure is reproduced if the measured 39 ms WLAN latency is used instead of the 192 ms watchdog bound (1,120 ms), although the paper says the watchdog "upper-bounds tPROFIsafe". Use 1.27 s, not 1.1 s, if taking a conservative bound from this table.
- Twelve communication-loss trials in one small cell with one access point cannot establish rare-failure rates; roaming, packet loss and multi-zone operation are untested (§VI-D, §VII, §IX).
- The tests interrupt the network; none tests failure of the robot's own onboard compute or balancing policy, which the paper names as the main residual hazard (§VIII, §IX).
- Related work cites a 2019 humanoid survey [19] as the reference for recent Agility Digit, Figure and Apptronik industrial pilots (§II); the citation does not support that claim.
