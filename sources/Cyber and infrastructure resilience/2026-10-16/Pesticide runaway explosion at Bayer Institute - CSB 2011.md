---
type: source
kind: report
title: "Pesticide Chemical Runaway Reaction Pressure Vessel Explosion — Bayer CropScience, Institute, West Virginia"
author: ["U.S. Chemical Safety and Hazard Investigation Board"]
issued: 2011-01-20
publisher: "U.S. Chemical Safety Board"
link: "https://www.csb.gov/assets/recommendation/bayer_report_final.pdf"
report-number: "2008-08-I-WV"
accessed: 2026-10-16
license: "US government work"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pesticide Chemical Runaway Reaction Pressure Vessel Explosion — Bayer CropScience, Institute, West Virginia

**Provenance.** Primary CSB investigation of the August 28, 2008 Institute incident. Read control design, bypasses, sequence, runaway analysis and safety-layer conclusions. Alternate official PDF URL https://www.csb.gov/assets/1/20/final_report1.pdf is the same work.

**Who is behind it.** Independent US accident investigation board using records, interviews and technical reconstruction. Its causal estimates and counterfactual hazards should remain attributed.

## Facts

- DCS matrices implemented safety, operating and control interlocks; not all were separate certified SIS. CSB says minimum recirculation flow was "left bypassed by the computer programmers" (p. 38). Original finding about 2008 startup. ^f1
- Operators also bypassed minimum-temperature protection; supervisor credentials were commonly left logged in to permit bypasses (p. 73: "supervisors commonly left their passwords logged in"). Original organizational/control-access finding; footnote41 explains the logged-in edit screen. ^f2
- Relief design assumed active interlocks, but "the interlocks were bypassed" (p. 111). Original design-basis finding: accumulated reactive material invalidated the relief assumptions. ^f3
- Reports two deaths and eight injuries in the 2008 explosion (cover: "Two Killed, Eight Injured"). Original reported incident outcome. ^f4

## Views

- CSB urges validating risk-analysis assumptions against intentional bypass and startup practice; nominal barrier credit did not describe available protection that night (pp. 110–115). ^v1

## Summary

The accident combined startup conditions, bypassed safeguards and unrecognized reactive accumulation. The residue treater was fed before the prescribed preparation and heat conditions, with key interlocks bypassed. The eventual runaway exceeded the basis for its relief protection and the vessel ruptured.

This is direct evidence that privileged software access and routine operational workarounds can remove credited protection. It should not be relabeled a malicious SIS compromise: the report describes matrices within the plant's DCS and distinguishes interlock classes. Nor should a programming error that stopped recirculation be made the decisive cooling failure: CSB found that even full cooling could not have arrested the runaway once conditions had developed.

The report's estimates of high reactive concentrations are reconstructed, not continuous measured contents. Its discussion of a potentially larger MIC release concerns a near miss/counterfactual, separate from the observed consequences. These distinctions matter when using the case to evaluate what engineered layers can actually stop.

## Key numbers

- Two killed, eight injured (Executive Summary). Incident2008; report 2011.

## Methods and limits

Retrospective technical investigation; no representative bypass-frequency denominator. Credential practice demonstrates access governance failure, not that any control-system attacker would automatically possess that authority.

## 2026-10-19 — codex-1 — gpt-6 (Codex; serving variant not exposed)

**Provenance of addition.** Re-read the same CSB report through its alternate official PDF, https://www.csb.gov/assets/1/20/final_report1.pdf , focusing on pp.34,38,53–56,68–69,78,97. Existing note and full text retained; no duplicate work was created. This addition concerns operating practice and hazard-analysis credit.

### Facts

- CSB's PHA review found that the team assumed safeguards "remained operational during all operating modes"; operator interviews instead found routine startup bypasses (section 3.3.2, p.53). Original CSB reconstruction, January 2011 report of the August 2008 incident. ^c1outf1
- At startup, programmers had left the minimum recirculation-flow interlock bypassed, operators bypassed the minimum-temperature interlock, and feed began "at approximately 4 a.m." on August 28. The operating status was not discussed at the "6 a.m. shift change" (section 2.2.4, p.38). Original incident chronology; these are event times, not a measured bypass-on/bypass-off interval. ^c1outf2
- After a 1993 fatal incident, investigators recommended revising procedures for "Disabling Alarms" and "By-passing Interlocks" for temporary operational bypasses. CSB found similar control-change problems in2008 (section 3.12, p.78). Original2011 examination of prior investigation recommendations, not evidence all recommendations were implemented. ^c1outf3

### Views

- CSB concludes hazard analysis must account for actual startup behavior and unavailable safeguards rather than assuming continuously operative interlocks (pp.53–56,97). This is a case-derived recommendation, not an estimated population frequency of unsafe bypass. ^c1outv1

### Relevance of addition

AI security and control: a fatal incident where routine bypass practice and missing shift communication invalidated the protection credited in analysis.
