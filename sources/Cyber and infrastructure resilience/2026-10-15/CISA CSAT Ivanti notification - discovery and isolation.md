---
type: source
kind: webpage
title: "Chemical Security Assessment Tool (CSAT) Ivanti Notification"
author: ["Cybersecurity and Infrastructure Security Agency"]
publisher: "CISA"
link: "https://www.cisa.gov/topics/critical-infrastructure-security-and-resilience/chemical-security/assessment-tool-csat-ivanti-notification"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Federal cyber directives and verified remediation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Chemical Security Assessment Tool (CSAT) Ivanti Notification

**Provenance.** CISA's own incident notification and FAQ, retrieved through fetch-source; read incident account, response and notification explanations. Found by following the Grassley correspondence. No publication date is displayed, so issued is omitted; dated webinar references and the 2025 enrollment deadline remain historical. Full text: CISA CSAT Ivanti notification - discovery and isolation - Full text.

**Who is behind it.** The affected agency explains its own incident. It has original forensic knowledge and a reputational interest in describing containment favorably. This is not a separately published independent review.

## Facts
- CISA dates the CSAT intrusion to "January 23-26, 2024" (opening paragraph). As described in the notification, accessed October 15, 2026; original affected-agency account. These dates follow the original January 22 mitigation deadline and precede February's universal disconnection order. ^f1
- CISA identified potentially malicious activity January 26 and found "an advanced webshell" on the Ivanti appliance, accessed multiple times over two days (FAQ, How was this compromise identified?). Original forensic account; the page does not give a federal fleet denominator. ^f2
- CISA says it "immediately took the system offline" and isolated the application; its investigation found no identified access beyond the Ivanti device or exfiltration (FAQ, What actions did CISA take?). Original response claim; non-detection is not proof that exfiltration was impossible. ^f3
- The notification treats the number of potentially affected people and organizations as meeting the "threshold of a major incident" under FISMA despite finding no exfiltration evidence (FAQ, Why are notifications being sent?). Original agency explanation of its notification decision, not a count of confirmed stolen records. ^f4

## Views
- CISA recommends precautionary password resets for reused CSAT credentials and identity protection for the identified eligible population. Its reasoning is potential exposure rather than confirmed credential theft (recommendations and FAQ). No quantified probability of misuse is supplied. ^v1

## Summary
The CSAT notice is a rare named federal incident account in the Ivanti response. It places the intrusion on January 23–26, with recognition of malicious appliance activity on January 26. Investigators found a webshell and repeated attacker access. CISA says it promptly disconnected the system, isolated the application and began forensics involving its CIO office, threat hunters and DHS operations personnel.

The dates are important. The activity occurred after the original January 22 temporary-mitigation deadline. A separate August 1 CISA letter says the agency rapidly complied with that directive for its own systems, including the affected ones. CISA therefore publicly claimed compliance while acknowledging a January compromise. The records do not establish when each compliance action occurred relative to intrusion, that CISA ignored a deadline, that the original mitigation was never applied, or that footholds survived a completed rebuild. The public notice does not supply those technical timestamps.

CISA says its investigation did not identify access beyond the appliance or data exfiltration. It nonetheless notified programme participants because the potential exposure met major-incident thresholds. Thus the event should count as an identified compromised appliance and affected application environment, with uncertainty about data access, rather than as a measured theft of every record held by CSAT.

The account contains no final clean-baseline test, date the application returned to service, appliance replacement count, or subsequent independent hunt result. It is stronger evidence for later discovery and immediate isolation than for completed, verified eviction across government.

## Key numbers
- January 23–26 intrusion, January 26 identification (f1–f2).
- Repeated webshell access over two days (FAQ; f2).
- One CSAT incident environment; no disclosed device inventory or federal aggregate.

## Methods and limits
Agency forensic narrative and stakeholder FAQ. No public underlying forensic report or independent validation. Links to the initial directive and [[CISA letter to Grassley - Ivanti compliance and two compromised systems]] establish chronology, not the causal mechanism of a mitigation failure. No private individual records are reproduced.
