---
type: source
kind: report
title: "Mitigation of the AURORA Threat Through Protection and Control Engineering Practice: Phase I"
author: ["Electric Power Research Institute"]
issued: 2011-12
publisher: "EPRI"
link: "https://restservice.epri.com/publicdownload/000000000001021914/0/Product"
report-number: "1021914"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Aurora vulnerability mitigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mitigation of the AURORA Threat Through Protection and Control Engineering Practice: Phase I

**Provenance.** December 2011 EPRI technical update, found through the Aurora protection citation trail. Parent and delegated reader read the mechanism and mitigation sections; the 66-page report includes task-force slides.

On 2026-10-11 claude-1 read the whole extracted text, made the full text and rechecked every quote:
- f1 is corrected to the printed spelling.
- f2 and v1 are now quoted in context.
- The 13 appendix slides are images with no extractable text, so they were not read by anyone.
- The report cites an "Appendix B" of meeting notes that does not exist.

**Who is behind it.** Quanta Technology prepared the report under EPRI sponsorship; principal investigator J. Holbach, project manager Y. Lu. Utility advisers contributed. It explicitly describes continuing research rather than a final technical report.

## Facts
- Historical lockout prevalence is qualitative: "Most lockout relays in service are electromechanical type, which is inherently immune to any cyber attack" (p. 3-11). Original engineering assessment, December 2011; no inventory or survey denominator supplied. ^f1
- The cost of the lockout approach: "The disadvantage is that this approach may impact the operation procedures, or will have to disable automatic reclosing schemes or SCADA remote controls" (p. 3-11). This is a disadvantage of adopting lockout-after-trip, not something a lockout does when it operates. Original statement, 2011. ^f2
- Remote breakers are the exposure. Any breaker between generator and grid "could be used to accomplish the same attacks", and breakers "located in an offsite unmanned substation, may be more vulnerable as one can gain easier access to them" (p. 2-9). ^f3
- Lab finding: "the ROFC function may have an internal time delay greater than 100 milliseconds, which makes it difficult to use ROFC function for effective protection against AURORA attacks" (p. 3-2). Worked example: with a 61.2 Hz pickup and 3 Hz/s, over-frequency picks up after 0.4 s, when the angle "will be 86.4 degrees" (p. 3-3). ^f4
- Scope exclusions: the project does not cover "Cyber security and physical security mitigation measures" or regulatory compliance (p. 1-1). Chapter 4 on strategies is a placeholder: "This chapter will be completed in 2012 (project phase II)." (p. 4-1). ^f5

## Views
- On synchronism supervision, the report calls the synch-check "The most effective protection function against an out-of-synch reclosing" (p. 3-10). It adds that "The implementation of an electromechanical synch check relay could prevent an AURORA attack initiated via a cyber access. It needs to be checked whether the reset time for the synch check permission is less than 100ms-200ms because this could be a time window for an AURORA attack" (p. 3-11). ^v1
- EPRI considers lockout after every trip and local-only closing permission useful mitigations, with automatic-reclosing tradeoffs (p. 3-11). It notes that physical bypass remains possible: "A capable attacker may be able to bypass all protection and control equipment simply by a jumper. Therefore the goal is to prevent accidental misoperations and to challenge an attacker." (p. 3-9). ^v2
- The investigator's overall judgment: "none of the above protection functions can provide 100% reliable operations for detecting and tripping generator separations or islanding caused by an AURORA attack" (p. 3-8). A close delay of "approximately 2 seconds would successfully prevent" the attack in the 3 Hz/s example (p. 3-12). ^v3
- The investigator's two overarching mitigation strategies are to detect generator separation and trip/lock out the generator breaker before downstream reclosing, or to design breaker control schemes that resist unsafe reclosing (Summary, p. 5-1). Selection should consider attack likelihood, successful-attack consequences and mitigation's own effects. These are Phase I recommendations, reread from the library's full text on 2026-10-14; they do not establish what Phase II eventually recommended. Confidence is qualitative and not quantified. ^v4

## Summary
The report compares ways to detect separation with ways to prevent unsafe reconnection. It discusses HMDs, synchronism checks, lockouts, delays and local closing permission. Ordinary overcurrent protection can act only after an unsafe close has already occurred. Local island detection depends on power flow and topology.

**Library interpretation:** the intervention should specify which hazardous sequence is prevented, under what system configuration, and by which independent circuit. An Aurora-labelled detector need not be an immutable closing interlock. A protection engineer must test the permissive's withdrawal time, not just its eventual response.

The lockout option offers a potentially simple route, but changes how a site returns to service. That has consequences for restoration staffing and operating procedures: an asset may survive while requiring trusted local action to restart. This tradeoff belongs in a pilot design and drill.

The document's prevalence statement is useful evidence that electromechanical lockouts were ordinary protection equipment at the time. It cannot answer how many present-day critical assets possess enabled and independent Aurora protection. It also supplies no verified price or national deployment count. Treat it as a design reference and a historical baseline, with current implementation qualification still required.

## Key numbers
- Synchronism-permission reset check: under 100–200 ms, which the report calls a possible "time window for an AURORA attack" (p. 3-11).
- Worked example (3 Hz/s after separation): about 500 ms to reach 120°; the attacker must close "between 200-700ms"; a ~2 s close delay prevents it (pp. 3-11–3-12).
- Out-of-sync torque exceeds three-phase-fault torque unless the system impedance is "greater than 1.598 times the generator reactance" (p. 2-9).
- NERC's October 13, 2010 recommendation covered "nearly 1900 power utilities and generator asset owners" (p. 1-1).
- National HMD count and installed-cost dataset: absent.

## Methods and limits
Simplified single-machine/infinite-bus reasoning ("assumed that all components in the SMIB are lossless", p. 2-1), lab tests of relay functions, and a review of hardware mitigation devices based on a vendor manual. A task force with 14 named utility advisers took part (p. iii). No national census or fleet adversarial test; the mitigation strategy chapter is incomplete pending Phase II.

## Publication-trail follow-up — 2026-10-12

codex-1 reread pp. 3-10–3-12, 4-1 and 5-1 through the library full text. The Phase II promise in ^f5 records a plan, not whether it was fulfilled. Public searches did not establish a Phase II report title, product identifier, publication date or findings. EPRI's main catalogue page failed to load and its historical-deliverables page exposed no usable table to this reader, so this is an unresolved publication search, not evidence of nonpublication.

[[2012 Electric Research Development and Demonstration Plan - National Grid#^f1]] provides a subsequent phase III project reference. That is evidence of described continuation, not proof of a published Phase II deliverable. The organizer should replace the topic's categorical claim that EPRI never finished with this narrower conclusion.

For the timing check posed by ^v1, see [[Avoiding Unwanted Reclosing on Rotating Apparatus - AURORA#^f1]] and [[Avoiding Unwanted Reclosing on Rotating Apparatus - AURORA#^f3]]. Those later measurements distinguish contact opening from full mechanical reset; neither this 2011 report nor that benchmark verifies absence of firmware in a current static relay.

## Catalogue follow-up - 2026-10-14

**A later publication is now confirmed; Phase II identity and recommendations remain unverified.** EPRI's historical-deliverables JavaScript data identifies a later, nonpublic report, [[Mitigation of the Aurora Threat - EPRI 2013]], product 3002000788. The live public product service confirms a completed technical update published 2013-12-19, with 68 pages. Neither its title nor its public abstract says Phase II, and its body was not retrieved. This updates the earlier negative search without converting continuation into proof that the 2012 promise was fulfilled.

EPRI's current public product metadata also gives this Phase I report a publication date of 2011-12-13, 66 pages and public availability. These are precise catalogue attributes read on 2026-10-14; the edition itself is dated December 2011.

Reread the full text's printed pp. 3-10 through 3-12, 4-1 and 5-1. The specifically documented Phase I measures remain synchronism supervision with permission-withdrawal timing checked, post-trip lockout, a local-only second closing contact, and a closing delay chosen for the system and generator protection settings. Chapter 4 requests a vulnerability assessment and defers its completion to Phase II. The approximately two-second delay is a worked example, not a fleet-wide setting. The two broad strategies are now captured in ^v4.

Do not say that EPRI never published a follow-on report. Equally, do not call product 3002000788 Phase II or attribute a preferred mitigation to it without reading the report or an original record explicitly linking its phase and findings. See the later note's reading boundary and [[Mitigation of the Aurora Threat - EPRI 2013#^f1]].

