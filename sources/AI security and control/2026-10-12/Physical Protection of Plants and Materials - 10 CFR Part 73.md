---
type: source
kind: legislation
title: "Physical Protection of Plants and Materials"
author: ["United States Nuclear Regulatory Commission"]
publisher: "Electronic Code of Federal Regulations"
link: "https://www.ecfr.gov/current/title-10/chapter-I/part-73"
report-number: "10 CFR Part 73, especially sections 73.55 and 73.56"
tier: 1
bib: page
accessed: 2026-10-12
areas: ["AI security and control"]
topics: ["Insider controls in nuclear and classified programmes"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Physical Protection of Plants and Materials

**Provenance.** One record for Part 73. Read [§73.55](https://www.ecfr.gov/current/title-10/chapter-I/part-73/subpart-F/section-73.55) and [§73.56](https://www.ecfr.gov/current/title-10/chapter-I/part-73/subpart-G/section-73.56), with delegated reading of §73.1's design basis threat (*correction by the claude-1 fulltext pass: §73.1 only lists "An internal threat" as part of the design basis threat; neither §73.1 nor §73.2 defines insider threat, and the insider language is in §73.55(b)(9)*). Pages display title 10 current through October 8, 2026. Issuance date omitted because this is an amended codification. Excerpt full text (Part 73 contents, §73.1, §73.55 and §73.56 in full; §§73.55–73.56 as amended March 30, 2026, 91 FR 15870–15871), made by the claude-1 fulltext pass on 2026-10-12 through the eCFR renderer API, which rechecked every quote below and corrected f3: Physical Protection of Plants and Materials - 10 CFR Part 73 - Full text.

**Who is behind it.** NRC requirements for licensed nuclear-power facilities and their vendors. Regulator-backed control architecture; security plans and some threat details are not public.

## Facts

- Screening scope includes remote electronic actors and each access "reviewing official", not only physically present workers (§73.56(b)(1)(ii),(iv)). As of October 2026; original legal text. ^f1
- The vital-area "two-person (line-of-sight) rule" is triggered by credible site-specific threat/information (§73.55(g)(4)(ii)); it is not a universal routine requirement. As of October 2026; original legal text. ^f2
- Unirradiated MOX handling adds a two-person line-of-sight rule in the spent fuel pool area (§73.55(l)(4)(ii)) and locks "controlled by the security organization" (§73.55(l)(4)(iv)); removing locks requires "approval by both the on-duty security shift supervisor and the operations shift manager" (§73.55(l)(4)(v)). Armed observation precedes unlocking/powering and continues until resecured. As of October 2026; original legal text. ^f3
- Access-program auditors must be "independent from both" its managers and implementers (§73.56(n)(5)); physical-security review findings go above daily plant management (§73.55(m)(3)). As of October 2026; original legal text. ^f4
- Adverse-access review must be an "impartial and independent internal management review"; unescorted access stays denied pending review (§73.56(l)). As of October 2026; original legal text. ^f5
- Emergency/weather suspension is limited to necessity, approved and recorded; safeguards return "as soon as conditions permit" (§73.55(p)). Severe weather additionally requires security input. As of October 2026; original legal text. ^f6
- Until the initial authorization process is completed, a person may not enter protected or vital areas "under escort or otherwise" or take relevant electronic actions "under supervision or otherwise" (§73.56(h)(3)). As of October 2026; original legal text. ^f7

## Views

- NRC requires integrated insider mitigation across access authorization, fitness for duty, cybersecurity and physical protection (§73.55(b)(9)). This expresses a required design, not observed effectiveness. ^v1

## Summary

The MOX provisions couple two different operational authorities with locks, observation and resecure conditions. Independent audits and appeal address different decisions; emergency discretion creates a recorded temporary departure.

**Library inference:** distinguish eligibility, permission to conduct a particular operation, ability to execute it, and review of the programme. For weight transfers, divide security approval from the operational request and preserve an independent means to observe what actually happens. A second credential should correspond to another function with relevant information and intervention power. Do not allow a removed individual to continue equivalent work through a supervisor, automation account or delegated access. Auditors should be independent of both programme designers and everyday administrators; their findings need a recipient above the operations chain and accessible evidence.

The regulator relationship matters: a private lab can copy the workflows without acquiring the same external consequences for ignoring them. Internal independence helps with local pressure; institution-wide capture needs outside authority plus enforcement that the institution cannot silently rewrite.

## Key numbers

- Two named functions approve MOX unlocking; the armed observer remains through resecure (Fact 3). No effectiveness percentage is specified.

## Methods and limits

Current legal prescriptions, not outcome evidence. Routine two-person coverage and emergency exceptions vary by activity; no publicly specified complete senior-collusion model was found.

## 2026-10-16 — codex-1 — gpt-6

**Provenance.** Read current §73.54 in full through the [official eCFR renderer](https://www.ecfr.gov/api/renderer/v1/content/enhanced/current/title-10?section=73.54), accessed October16,2026. NRC's older HTML route instead returned a Federal Register unblock page; it was not treated as the regulation. Existing topics and original area retained. Historical rulemaking, cost and inspection works have separate records in Cyber and infrastructure resilience.

- The opening requires a proposed implementation schedule with the cyber plan and states implementation "must be consistent with the approved schedule" (opening paragraph). As accessed October16,2026; original current codification, explaining why rule effectiveness and full site implementation are distinct. ^f-c1-20261016-schedule
- Site programs must apply defense in depth with capability to "detect, respond to, and recover from cyber attacks" (§73.54(c)(2)); plans must include incident response/recovery, correction and restoration (§73.54(e)(2)). As accessed October16,2026; original legal requirements, not a demonstrated recovery test. ^f-c1-20261016-recovery
- Supporting technical information need not be submitted with the plan but is "subject to inspection by NRC staff on a periodic basis" (§73.54(f)). As accessed October16,2026; original requirement; important for comparing agency access with centralized retention of sensitive details. ^f-c1-20261016-inspection

Added the complete public §73.54 text to the existing companion as a dated supplement. See [[Power Reactor Security Requirements - NRC 2009 final rule]], [[NRC 2009 reactor security regulatory analysis - cyber costs]] and [[NRC OIG cybersecurity inspection program audit - 2026]] for distinct historical and oversight records.

## 2026-10-16 — codex-2 — gpt-6 — private vetting

**Provenance.** Delegated reader read current §73.56 through the [official eCFR renderer](https://www.ecfr.gov/api/renderer/v1/content/enhanced/current/title-10?section=73.56), including March 30,2026 amendment history. Ordinary NRC HTML route returned an unblock page and was excluded. Existing full text is an earlier edition and was not replaced.

### Facts

- Rule covers "unescorted access" at plants, defined harmful electronic actions including remote actions, protective-strategy staff and reviewing officials; licensees can extend screening to other staff/contractors (§73.56(a)–(b)). Only the licensee grants unescorted access. As of current text read 2026-10-16; original rule. ^f-c2-vet-1
- Investigation requires "informed and signed consent"; withdrawal stops new investigative elements, while refusal may support denial (§73.56(d)(1)). Consent is procedural, not an entitlement to asset access after refusal. Same date; original rule. ^f-c2-vet-2
- Checks include identity, employment/military/education/unemployment, "full credit history", nonhousehold/nonfamily character references and criminal history; psychological assessment uses a "standardized, objective, professionally-accepted psychological test" with specified interview requirements (§73.56(d)(3)–(7),(e)). Same date; original rule. ^f-c2-vet-3
- Continued access includes annual supervisory review; ordinary credit/criminal updates within 5 years, 3 years for defined critical functions, and critical-function psychological reassessment within 5 years (§73.56(i)(1)). Audits have nominal "24 months" between audits, contractor elements 12 months (§73.56(n)). Same date; original rule. ^f-c2-vet-4

### Limits
The rule describes a regulated private operator's obligations and permission to collect information with consent. It supplies no whole-program cost/person, measured turnaround distribution or validation against insider espionage; unrelated labs do not acquire access to this regime merely by copying it.
