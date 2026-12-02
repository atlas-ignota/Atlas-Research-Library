---
type: "source"
kind: "paper"
title: "Revisiting GPS Spoofing in Phasor Measurement: Real-World Exploitation and Practical Detection in Power Grids"
author: ["Kim, Chunghyo","Noh, Juhwan","Ghahremani, Esmaeil","Kim, Yongdae"]
issued: "2025-04-03"
publisher: "ACM Transactions on Privacy and Security"
link: "http://dx.doi.org/10.1145/3720543"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
retracted: false
doi: "10.1145/3720543"
status: unreviewed
standing: noncanonical
---

# Revisiting GPS Spoofing in Phasor Measurement: Real-World Exploitation and Practical Detection in Power Grids

**Provenance.** Read the [author-hosted ACM article](https://syssec.kaist.ac.kr/pub/2025/Revisit_GPS_Spoof.pdf), especially §§3–5, the protection discussion and conclusion. Found by following later citations that question arbitrary timing-to-phase assumptions. This is a laboratory/HIL study despite the title's real-world wording.

**Who is behind it.** KEPCO/KAIST, KAIST and Hydro-Québec researchers, combining utility and system-security expertise. The receiver/model is anonymized and the authors evaluate their own attack and proposed detector.

**Full-text restriction.** Page 26:1 says server posting "requires prior specific permission". No full text made.

## Facts

- Tested arbitrary time changes caused receiver holdover, bad quality flags and "synchrophasor data invalid" (§3, pp.26:6–7). As of the 2025 article; original commercial-device test. This is invalidated monitoring input, not a demonstrated relay trip or measured endurance. ^f1
- A more carefully aligned, gradual attack produced "500 μs time spoofing" and 10.8° phase displacement over 12 hours while reporting good quality (§5.5, pp.26:12–14). As of 2025; original HIL result on the selected setup. ^f2
- The paper states that no "control or protection mechanisms" were activated during the attack (§5.5.3, p.26:13). Original method limitation: the experiment did not demonstrate a protective false trip. ^f3
- The body projects a 60° shift taking "over 70 hours" if continued (p.26:14). Original extrapolation, not the 12-hour measured endpoint; the abstract's within-70-hour wording differs. ^f4

## Views

- Kim and colleagues propose detecting implausibly slow phase changes by comparison with ten recorded real faults, but say field deployment needs threshold tuning and validation beyond a single WAMS (§§7–10). Their thresholds and receiver constraints are not universal equipment limits. ^v1

## Summary

This study supplies an important boundary on earlier simulation and direct-IRIG demonstrations. A commercial GPS-disciplined receiver can reject abrupt/arbitrary manipulations by entering holdover and causing invalid-data indications. To remain apparently valid in this tested system, the radio takeover had to preserve receiver tracking and change time slowly enough for its oscillator discipline to follow.

The successful HIL test used real timing/measurement devices with a simulated power system. It accumulated a substantial phase error without bad-quality flags, demonstrating stealthy corruption of monitoring input. Control and protection were not enabled during that attack. A possible later false-trip threshold is calculated, not observed.

The proposed detector compares the gradual spoofing signature with ten historical KEPCO faults. It remains a research proposal needing field tuning and broader validation. This paper therefore qualifies the mechanism without negating the existence of timing attacks: the receiver, quality handling, oscillator, downstream application and settings determine which outcomes can follow.

## Key numbers

- Measured: 500 μs / 10.8° after 12 hours (p.26:14).
- Projected: 60° after over 70 hours (body, p.26:14). The abstract instead says within 70 hours; retain the distinction.
- Single WAMS validation (p.26:25); ten historical faults inform the proposed detector (abstract and mitigation section).

## Methods and limits

Commercial-device and HIL tests, not an attack on a live grid. Receiver-specific alignment/drift constraints should not be generalized to other clock/PMU families. Its March 2014 date for BPA is secondary; Martin's original slides do not independently establish the exact outage date.
