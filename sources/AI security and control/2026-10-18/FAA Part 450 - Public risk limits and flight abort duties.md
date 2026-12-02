---
type: "source"
accessed: "2026-10-18"
areas: ["AI security and control"]
topics: ["Launch flight termination and range safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "legislation"
title: "14 CFR Part 450 — Launch and Reentry License Requirements"
author: ["Federal Aviation Administration"]
publisher: "Electronic Code of Federal Regulations"
link: "https://www.ecfr.gov/current/title-14/chapter-III/subchapter-C/part-450"
tier: 1
---

# 14 CFR Part 450 — Launch and Reentry License Requirements

## Provenance
Read the official eCFR versioner XML dated 2026-10-15, retrieved through [the API](https://www.ecfr.gov/api/versioner/v1/full/2026-10-15/title-14.xml?part=450) after the ordinary page returned a Request Access challenge. Substantively reviewed §§450.101, .103, .108, .145 and .173. The dated XML is the edition preserved, not a claim that every section was amended that day. No single issuance date is assigned to this consolidated part.

FAA Part 450 - Public risk limits and flight abort duties - Full text

## Who is behind it
FAA's binding commercial launch/reentry licensing rules; eCFR is an authoritative but unofficial consolidation. These are ex ante criteria and operator duties, not a guarantee that licensed operations produce no debris or casualties. The independent US military range authority is a different institution from an operator's safety official under §450.103.

## Facts
- Launch collective public risk, excluding people in aircraft and neighboring operations personnel, "must not exceed an expected number of 1 × 10" followed by the exponent −4 and "casualties" (§450.101(a)(1)(i)). The same 10^-4 criterion applies to covered reentries (§450.101(b)(1)(i)). As of 2026-10-15; original legal text. Superscripts are split in helper text; exponent checked against the XML superscript markup. This is expected casualties, not simply a probability of any death. ^f1
- Individual-public casualty probability is "1 × 10" with exponent −6 "per launch" (§450.101(a)(2)(i)) and per reentry (§450.101(b)(2)(i)). Neighboring personnel have separate collective 2×10^-4 and individual 10^-5 limits. Aircraft areas must bound the probability of debris impact capable of causing casualty at 10^-6 (§450.101(a)(3), (b)(3)). As of 2026-10-15; original criteria, populations and denominators retained. ^f2
- The launch criterion covers orbital launches "from liftoff through orbital insertion"; suborbital launch/reentry through final impact or landing (§450.101(a)). Covered orbital reentry starts at final health check before deorbit and ends at final impact/landing (§450.101(b)). As of 2026-10-15; original scope. ^f3
- High-consequence protection allows flight abort, a ceiling of 10^-3 conditional expected casualties for each reasonably foreseeable failure mode/significant flight period, or sufficient demonstrated reliability agreed by FAA (§450.101(c)). Exact anchor: "Using flight abort as a hazard control strategy" (§450.101(c)(1)). §450.108(b) requires the highly reliable system when the conditional consequence exceeds 10^-2; the 10^-3 to 10^-2 band instead points to §450.143. As of 2026-10-15; original criteria, not interchangeable with overall expected casualties. ^f4
- Safety limits must account for "the time delay, including uncertainties" between a flight-abort-rule violation and expected FSS activation (§450.108(d)(4)), and both proper operation and FSS failure (§450.108(d)(5)). They must avoid an abort that increases collective risk relative to continued flight (§450.108(d)(6)). As of 2026-10-15; original requirements. ^f5
- Highly reliable onboard and, if used, offboard portions each need "a design reliability of 0.999 at 95 percent confidence" with commensurate design, analysis and testing (§450.145(b)(1)–(2)). Acceptance, qualification and preflight plans and environmental monitoring must be submitted (§450.145(c)–(d)). As of 2026-10-15; design assurance requirement, not fleet performance data. ^f6
- The operator appoints a mission director with final proceed approval and a safety official with direct access and authority to "independently monitor compliance"; the director must address all that official's concerns (§450.103(a)). As of 2026-10-15; original allocation, not a requirement that FAA staff command the destruct switch. ^f7
- Mishap investigations are operator obligations: "Investigate the root causes of the mishap" and report results to FAA (§450.173(e)). Preventive measures must precede next flight "unless otherwise approved by the Administrator" (§450.173(f)). Fatal/serious-injury notification is immediate, other mishaps within 24 hours, preliminary written report within five days (§450.173(c)). As of 2026-10-15; original duties. ^f8

## Views
- No separate empirical assessment. §450.101(g) requires statistically valid analyses with results consistent with or more conservative than prior mishaps, tests or valid benchmarks; §450.103(d) requires resolving post-flight inconsistencies before the next flight. ^v1

## Summary
Part 450 combines population-specific public-risk limits with requirements governing the control systems used to meet them. The collective criterion for ordinary members of the public is 10^-4 expected casualties per covered launch or reentry; the individual criterion is a 10^-6 casualty probability. Different provisions protect neighboring workers, aircraft and critical assets. The definitions of the exposed population and the segment of flight matter as much as the exponent.

The high-consequence provisions ask a different question: how bad would a reasonably foreseeable failure be during a significant flight period? An average risk below the overall limit is not the sole test. Depending on conditional consequences and an agreed demonstration of reliability, the operator must use an appropriate flight-abort system. For the higher consequence band, §450.145 supplies a 0.999-at-95%-confidence design requirement for the onboard portion and separately for an offboard portion if used.

The rules require explicit allowance for detection/activation delays and termination-system failure. They also recognize that destruction itself can increase risk, so a rule to abort immediately on every deviation would not faithfully reproduce the legal design. The operator owns the vehicle and safety program, establishes abort rules, supplies evidence and investigates mishaps; FAA accepts methods, licenses operations and oversees the process. These provisions establish required conduct and assurance, not observations of how a particular flight's termination system behaved.

## Key numbers
- Collective ordinary-public risk: 10^-4 expected casualties; individual public risk: 10^-6 per launch/reentry (§450.101; ^f1–^f2).
- Conditional-consequence thresholds: 10^-3 and 10^-2 (§§450.101(c), .108(b); ^f4).
- Highly reliable FSS: 0.999 design reliability at 95% confidence (§450.145; ^f6).

## Methods and limits
Legal primary source in the 2026-10-15 consolidation. Exponents checked in XML, not inferred from line breaks. These rules concern FAA-licensed commercial launch/reentry; they are not the whole legal regime for military missile testing.
