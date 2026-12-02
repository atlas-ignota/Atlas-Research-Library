---
type: source
kind: legislation
title: "Cybersecurity Information Sharing Act of 2015: Defensive measures and consent"
author: ["United States Congress"]
issued: 2015-12-18
publisher: "U.S. Government Publishing Office"
link: "https://www.govinfo.gov/content/pkg/USCODE-2023-title6/html/USCODE-2023-title6-chap6-subchapI-sec1503.htm"
report-number: "Pub.L.114-113, division N, title I; 6 U.S.C. §§1501,1503,1510"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Near-miss and incident sharing among infrastructure operators","Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cybersecurity Information Sharing Act of 2015: Defensive measures and consent

**Provenance.** Read §1503 in GPO's 2023 Code, §1501 and its cross-referenced §650 definitions in the 2024 Code; checked the indexed current sunset provision. Direct current OLRC/2024 §1503 access failed.

**Who is behind it.** Congress's private defensive-measure authorization; it does not assign government a general power to compel hosts.

## Facts
- Section 1503(b)(1) authorizes defensive measures on a private entity's own systems, and other entities' systems "upon written consent"; federal systems require consent from an authorized representative. Original statutory text, checked 2026-10-12. ^f1
- The cross-referenced [§650(9)(B)](https://www.govinfo.gov/content/pkg/USCODE-2024-title6/html/USCODE-2024-title6-chap1-subchapXVIII-sec650.htm) excludes measures that substantially harm or provide unauthorized access to systems neither owned nor permissibly consented to. Its operative exclusion includes "renders unusable". Original definition; 2024 Code, same check date. ^f2
- [Current §1510](https://uscode.house.gov/view.xhtml?edition=prelim&num=0&req=granuleid%3AUSC-prelim-title6-section 1510), indexed as current to 2026-09-29, extends effectiveness to "December 11, 2026" through Pub.L.119–103 §2011. Original amendment text as read in the official index; checked 2026-10-12, direct page currentness not independently established. ^f3

## Views
No separate forecast or empirical evidence.

## Summary
The 2015 law provides a useful consent-based route alongside contracts. A private entity can defend its own information systems or, with the required written consent, assist another entity. The statutory purpose is cybersecurity protection, and the defensive-measure definition excludes specified harmful interference with outsiders' systems.

A coalition of cooperating compute owners could potentially remove unauthorized processes from their systems through this route, without first proving fraud or wiretapping. That is an application inference, not a reported AI cleanup case. Ownership of physical servers should not be treated as settling every contractual, tenancy, privacy or authority question about customer environments. A response package should identify who can consent, what system they authorize, the threat and the proposed effect.

The law does not authorize a provider to follow an agent onto arbitrary nonconsenting infrastructure. The definition also excludes threats consisting solely of consumer ToS or licensing violations. Thus contractual suspension and statutory defensive intervention have overlapping but different conditions. Neither implies a universal right to hack back.

The sunset changed after the original ten-year period. The current indexed legal text extends the provisions through December 2026, so old descriptions of expiry in September 2025 or September 2026 are stale. Durable response planning should recheck renewal rather than embed that date as a permanent authority.

## Key numbers
- Enacted 2015-12-18; current indexed sunset 2026-12-11 (^f3).
- Written consent requirement: §1503(b)(1)(B–C), no machine-count threshold (^f1).

## Methods and limits
Read the authorization and definitions, not all liability/privacy rules. The renewal is supported by official indexed text rather than a successfully opened current full page.

## 2026-10-15 — codex-1 — gpt-6: incident sharing, protection limits and enacted renewals

**Provenance of addition.** Read official 2024 §1503/§650 PDFs and §1505 HTML; §1504/§1507 statutory text through Cornell; enacted renewal provisions in GPO's Public Laws 119-37, 119-75 and 119-103. Read DHS/DOJ October 2020 implementation guidance separately: [[Guidance to Assist Non-Federal Entities to Share Cyber Threat Indicators - DHS DOJ 2020]]. This expands the existing note for the same Act, rather than creating a duplicate.

### Facts

- Section 1503(c) permits sharing and receipt of qualifying indicators/measures with peers or government "for a cybersecurity purpose". Sections 1503(d)(1)–(2) require security controls and review/removal of known identifying information unrelated to the threat; lawful sharing/use restrictions survive (§1503(c)(2)). Original statutory text, checked October 15, 2026. ^f4
- Section 1505(b) says "No cause of action shall lie" for compliant sharing/receipt. Federal-government sharing additionally must use a manner consistent with §1504(c)(1)(B); peer sharing does not require onward government transmission. The protection concerns sharing/receipt, not all liability for causing the original incident. Original law; agency interpretation details in the guidance note. ^f5
- Federal submissions retain existing privileges: "shall not constitute a waiver" (§1504(d)(1)). That is not creation of a universal discovery privilege. The same provision expressly concerns government sharing; it does not establish that disclosing privileged material first to a competitor is harmless. Original statutory text and reader's scope inference. ^f6
- Qualifying federal submissions must be "withheld, without discretion, from the public" (§1504(d)(3)); designated proprietary information and limits on regulatory use receive separate treatment (§1504(d)(2),(5)). Specified cybersecurity, serious-threat and criminal uses remain authorized (§1504(d)(5)(A)). Original law, checked October 2026. ^f7
- Antitrust exemption covers cyber-information/assistance (§1503(e)), but §1507(e) preserves exclusions including "exchanges of price or cost information, customer lists, or information regarding future competitive planning". Contractual/IP rights, independent reporting duties and required criminal-case disclosures remain (§1507(d),(g),(n)); CISA creates no duty to share or act on received information (§1505(c)). Original law. ^f8
- Enacted [Pub. L. 119-37](https://www.govinfo.gov/content/pkg/PLAW-119publ37/html/PLAW-119publ37.htm), November 12, 2025, §149 applies the §106(3) date "January 30, 2026". [Pub. L. 119-75](https://www.govinfo.gov/content/pkg/PLAW-119publ75/html/PLAW-119publ75.htm), February 3, 2026, division I §5008 substitutes September 30, 2026. [Pub. L. 119-103](https://www.govinfo.gov/content/pkg/PLAW-119publ103/html/PLAW-119publ103.htm), September 2, 2026, division B §2011 substitutes "December 11, 2026" (140 Stat. 1001). This directly verifies the earlier f3 sunset claim against enacted law. ^f9
- Section 1510(b) continues protections concerning authorized pre-expiry actions/information: "the provisions of this subchapter shall continue in effect". This is a savings clause, not permission to assume all new sharing after a lapse is protected. Read in the current official indexed text and statutory reproduction. ^f10

### Assessment for AI incident learning

**Reader's inference.** Selected evidence of developer compromise, model theft, malicious access, security-control defeat or exploitable vulnerabilities could qualify. A complete general AI incident narrative is not automatically an indicator; lawful yet harmful behavior, capability findings or alignment failures need their own cybersecurity connection. Section 650(8)'s threat definition requires the specified unauthorized adverse-system impact and excludes conduct consisting solely of consumer ToS/license violations. Section 650(5)'s indicator definition also covers necessary incident-harm/context information; it is broader than IP addresses alone.

CISA therefore offers a present route for a subset of a developer compact, not blanket protection for its entire scope or independent reviewers. A private reviewer can be a recipient of compliant qualifying information, but that does not grant privilege over all its materials, immunize its own negligence or satisfy its client's mandatory reporting. The current extension lasts through December 11, 2026; do not use older September dates or treat proposed long-term renewal as enacted. This addition does not resolve retrospective coverage during the 2025/early-2026 gaps.

The law's existence and renewal do not prove how much it caused sharing. For measured perceptions and conflicting channel effects see the HHS OIG 2019 survey, the November 2025 Weiss account and NRF's May 2025 statement in this area's October 15 notes. Government AIS counts also reflect technical and contributor changes.

## 2026-10-18 — codex-2 — gpt-6

**Provenance of addition.** Reread the enacted renewal provisions in Public Laws 119-37 §149/§106(3), 119-75 division I §5008 and 119-103 division B §2011 through fetch-source. Their dates agree with f9. Read CRS IF12959 versions 8 (November 14, 2025) and 10 (September 3, 2026), plus the dated Covington renewal account. These are edition and chronology checks; no second note for the Act was created.

### Facts

- Covington attorneys Ashden Fein, Caleb Skeath and John Webster Leslie report that the provisions had "sunset on September 30, 2025" before November 12 reauthorization ([Inside Privacy, November 14, 2025](https://www.insideprivacy.com/cybersecurity-2/cybersecurity-information-sharing-act-of-2015-reauthorized-through-january-2026/), opening). This is a contemporaneous legal-practitioner account of the lapse, corroborated by the original date replaced in §149; not an estimate of operational information-sharing losses. ^f11
- Public Law 119-37 §119 says the time covered by divisions A–D "shall be considered to have begun on October 1, 2025". Original November 12 enacted text; §149's temporary sunset substitution is in division A. This is relevant to retrospective-coverage analysis, but no case law or formal agency interpretation of protection for particular gap-period acts was read. ^f12

**Current horizon and gaps.** The November 12 law uses the January 30, 2026 date in §106(3); February 3 substitutes September 30, 2026; September 2 substitutes December 11, 2026. Those are enacted dates, distinct from proposals for a long-term renewal. Do not describe the law as still lapsed in October 2026, and do not equate a legal lapse with the termination of the CISA agency, AIS technology or every voluntary sharing channel. [[CISA 2015 expiring provisions - CRS September 2026]] explains that distinction. The existing retrospective caveat remains: this run does not adjudicate protections for specific actions between expiry and reenactment, including the January 31–February 2, 2026 interval.
