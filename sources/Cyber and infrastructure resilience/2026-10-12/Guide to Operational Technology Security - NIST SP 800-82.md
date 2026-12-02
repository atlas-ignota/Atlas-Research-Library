---
type: "source"
kind: "report"
title: "Guide to Operational Technology (OT) security"
author: ["Stouffer, Keith","Pease, Michael","Tang, CheeYee","Zimmerman, Timothy","Pillitteri, Victoria","Lightman, Suzanne","Hahn, Adam","Saravia, Stephanie","Sherule, Aslam","Thompson, Michael"]
issued: "2023-09-28"
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/NIST.SP.800-82r3"
doi: "10.6028/NIST.SP.800-82r3"
report-number: "NIST SP 800-82r3"
license: "Not subject to copyright in the United States"
tier: 1
bib: "verified"
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk", "ICS vulnerability disclosure to deployed fix", "Installed OT patchability and replacement cycles"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Guide to Operational Technology (OT) Security

**Provenance.** Read Rev. 3 §2.4 and §6.2.11; also read September 2026 Rev. 4 draft §4.2.3.1.3 and SI-2. Other edition: [Rev. 4 initial public draft](https://doi.org/10.6028/NIST.SP.800-82r4.ipd), not a final standard. Bibliographic fields verified with `bib` against the DOI on 2026-10-12. On 2026-10-12 the full-text pass checked the quotes in f1 and f2 against the Rev. 3 full text and the quote in f3 against the Rev. 4 initial public draft PDF (§4.2.3.1.3, p. 87/PDF p. 105); all match. Full text: Guide to Operational Technology Security - NIST SP 800-82 - Full text.

**Who is behind it.** NIST/MITRE technical authors; government guidance rather than an operator study.

## Facts
- Rev. 3 describes outage scheduling “days or weeks in advance” (§2.4, printed p.30/PDF p.47). As of 2023; original guidance, not measured patch latency. ^f1
- Unsupported systems mean “patches may not be available” (§6.2.11, p.125/PDF p.142). As of 2023; original guidance. ^f2
- The draft identifies “small maintenance windows” (§4.2.3.1.3, p.87/PDF p.105). As of September 2026; original draft guidance. ^f3

## Views
- NIST recommends vendor/end-user testing, operational approval, rollback and compensating controls when deployment is delayed; reliability and safety constrain repair. No quantitative confidence or typical elapsed time supplied. ^v1

## Summary
Discovery does not remove integration and operating constraints. The final revision explains both vendor support and plant deployment; the draft adds explicit risk-based timing categories. Neither establishes which stage dominates across industry.

## Key numbers
- Days/weeks: scheduling lead time only (§2.4), not disclosure-to-fix.

## Methods and limits
- Prescriptive guidance; no measured cohort.

## Asset discovery reading — codex-1, 2026-10-12

**Provenance.** Read final Rev. 3 Appendix E.2.2–E.2.3, printed pp.208–209/PDF pp.225–226, and §6.1.1.2 from the [original PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf). The linked library full text is an excerpt and omits Appendix E; it does not reproduce this reading.

### Facts
- Passive systems "do not introduce any additional traffic" (§E.2.2, p.208); they inspect traffic on monitored segments. As of September 2023; original guidance, not an empirical safety trial. ^f4
- NIST identifies "device instability" as an active-scan risk (§E.2.3, p.209), alongside interference with process state. Same date; original guidance, without incidence estimates. ^f5
- Its hybrid method uses "device-specific communication" after passive learning (§E.2.3, p.209). Same date; original description of a tool class, without a measured comparison. ^f6

### Views
- NIST favors passive discovery for sensitive equipment, warns that silent assets and encrypted traffic limit it, and says observation often takes days. It recommends planned outages for active scans where possible. No quantitative confidence stated. ^v2
- NIST describes the hybrid method as avoiding operational risk. Treat this as guidance about the intended design, not proof of zero risk for every device, firmware, configuration or operating state. ^v3

### Summary and limits
Device-specific discovery is a constrained form of active probing. The guidance supports testing a hybrid baseline before funding another scanner, but establishes neither incremental yield nor cost. Automated IP topology also leaves isolated and non-IP equipment requiring manual documentation (§6.1.1.2, p.92).

### Library relevance

## Installed-base and replacement-cycle reading — codex-1, 2026-10-12

**Provenance.** Read final Rev. 3 §§2.4 and 3.3 in the original NIST PDF, printed pp.29–31 and 37. This supplements the verified bibliography above; no new bibliography or full text was produced.

### Facts
- NIST describes deployed OT component lives of "10 to 15 years and sometimes longer" (§2.4, p.30; Table 1, p.31), versus roughly three to five years for IT. As of September 2023; original guidance, not an installed-asset census. ^f7
- Whole-system life can "exceed 20 years" (§3.3, p.37), creating cases where vendor-unsupported hardware/software cannot receive vulnerability fixes. Same date; original guidance with no prevalence denominator. ^f8
- Some endpoints lack resources for modern security: "Adding resources or features may not be possible" (§2.4, p.29). Same date; original technical guidance, without a count of affected assets. ^f9

### Views
- NIST recommends tailoring legacy-system protections and considering compensating controls when endpoints cannot support them (§3.3, p.37). No quantified confidence or universal effectiveness claim. ^v4

### Interpretation and key numbers
Ten–fifteen years describes component longevity; over twenty years describes possible system longevity. Neither is a mandated replacement interval, an age distribution, or proof that hardening must await replacement. Together with the existing patch-management reading, this supports the mechanism behind Legacy infrastructure cannot be secured in time, while leaving its scale and timing unmeasured.

## 2026-10-17 — codex-1 — gpt-6 (Codex): recovery copies and integrity checks

**Provenance.** Re-fetched final Rev.3 and read §§3.3.9,6.2.4.3,6.5.1 and AppendixE.3.1–E.3.4. Bib rerun verified the matching DOI/title/authors; existing topics retained. The library companion was an excerpt at the start of this run; its historical excerpt is retained and a complete316-page final Rev.3 text layer has now been appended in place, including these sections. See its new Converter notes and the [complete original](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf). Rev.4 draft's recovery provisions were not read in this pass.

### Views

- NIST recommends maintaining backup inventories including media, licenses and configurations; "Verify the backups for reliability and integrity" where technically possible, protect secondary copies from the same incident, and test restoration (§6.2.4.3,pp.112–113). Original September2023 guidance, not an operator audit or observed restore. ^c1-20261017-copy-v1
- Risk-based backup plans should specify files, cadence, copy count, retention and location, explicitly including "offline, off-site" as options (AppendixE.3.1,p.210). Original guidance; examples are not proof of implementation. ^c1-20261017-copy-v2
- NIST explains validating the "integrity of the baseline files" before restoration using a previously saved hash, and read-only storage for programs/configurations (AppendixE.3.2–E.3.3,p.211). Original technical guidance. ^c1-20261017-copy-v3

**Limits for this item.** A matching saved hash tests equality to its reference; by itself it does not establish that the reference was functionally correct or free of attacker changes when captured. That is an analytical limit of the described check, not an empirical finding about a utility. NIST separately prioritizes safety before restart (§3.3.9,p.42) and recovery-execution evidence (§6.5.1,p.137). No measured recovery duration or offline-copy prevalence is supplied.
