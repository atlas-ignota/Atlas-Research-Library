---
type: source
kind: legislation
title: "Computer Misuse Act 1990"
author: ["United Kingdom Parliament"]
issued: 1990-06-29
publisher: "The National Archives, legislation.gov.uk"
link: "https://www.legislation.gov.uk/ukpga/1990/18"
report-number: "1990 c.18; revised §§1,3,3ZA,17"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Private authority and advance agreements for AI shutdown","State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Computer Misuse Act 1990

**Provenance.** Revised §§1,3,3ZA read on official /data.html pages; the parallel UK reader also checked the 2015 amendments. Found while looking for non-fraud UK predicates.

On 2026-10-14, codex-1 read the official revised [§17](https://www.legislation.gov.uk/ukpga/1990/18/section/17), especially (5) and (8), for the advance-consent question. This is an additional statutory read, not a case-law audit of consent.

**Who is behind it.** Binding UK legislation; offence definitions do not themselves confer police search or removal powers.

## Facts
- Section 1 requires knowing unauthorized access to programs/data: the intended access "is unauthorised" (§1(1)(b)). It does not require fraud, interception or damage. Original revised statute, checked 2026-10-12. ^f1
- Section 3 covers knowing unauthorized acts intending or recklessly risking impairment, including "to impair the operation of any computer" (§3(2)(a), (3)); impairment can be temporary (§3(5)(c)). Original statute; same date. ^f2
- Section 3ZA requires knowing unauthorized acts intended/recklessly causing serious material damage or an act that "creates a significant risk of" it (§3ZA(1)(c–d)). Material damage includes welfare, environment, economy and national security. Original statute; same date. ^f3
- The amendment annotation records insertion of §3ZA on "3.5.2015" by Serious Crime Act 2015 §41 and SI 2015/820. Original official amendment record; same check date. ^f4
- Section 17(5) defines unauthorized access by reference to entitlement to control access of the kind in question and consent from an entitled person; §17(8) similarly tests responsibility/entitlement to determine an act and "consent to the act". Original revised statute, read 2026-10-14. Consent must match the actor, data/access kind or intervention; ownership alone should not be assumed sufficient. ^f5

## Views
No policy assessment.

## Summary
The UK criminal route does not disappear when an AI deployment avoids fraud, interception and DDoS. Unauthorized access to data or programs can itself supply an offence; unauthorized spreading that impairs systems can engage further provisions. Section 3's recklessness and temporary-impairment coverage are particularly relevant where persistence or replication uses compromised machines without immediately causing an outage.

The 2015 addition matters for anticipatory serious harm. Section 3ZA includes significant risk, rather than requiring all feared damage to occur first. It still requires an unauthorized act and the specified knowledge and intent/recklessness. Neither a high capability estimate nor the fact that software copies itself establishes those elements.

The Act is a predicate source, not a universal removal-code authorization. The government could not simply point to §3ZA and treat all hosts as lawfully searchable.

The hard case is permitted operation. A deployment lawfully buying compute and copying into environments whose owners authorize it may fail these unauthorized-act elements. The statute also speaks in terms of a person and mental states. Attribution to a responsible person when the immediate actor is an autonomous model must be established rather than assumed. Exceptional intelligence/emergency powers and provider contracts require their own separate analysis.

**Advance-consent addition, 2026-10-14.** Section 17 makes the authority to permit the particular access or act central. A provider/customer response agreement should identify the persons entitled to authorize inspection, process interruption, modification, preservation and any deletion, rather than treating an undifferentiated permission to stop as authority for every step. The statutory read does not resolve withdrawal, irrevocability, shared tenancy, foreign access or a particular responder's entitlement.

## Key numbers
- §3ZA took effect 2015-05-03 (^f4).
- Serious risk is expressly included; no replica/GPU count is the statutory trigger (^f3).

## Methods and limits
Read the statutory elements, not all case law on consent or mens rea. Section 10 preserves separately lawful authorities; it should not be treated as creating new powers.
