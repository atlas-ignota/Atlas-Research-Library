---
type: "source"
kind: "report"
title: "Generic Implications of ATWS Events at the Salem Nuclear Power Plant: Generic Implications"
author: ["U.S. Nuclear Regulatory Commission"]
issued: "1983"
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML2007/ML20074B004.pdf"
report-number: "NUREG-1000, Vol. 1"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Nuclear reactor shutdown reliability and common-cause failure", "Restart authorization and organizational safety recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Generic Implications of ATWS Events at the Salem Nuclear Power Plant: Generic Implications

**Provenance.** Original NRC generic-implications task-force report. OSTI record 6068035 supplied metadata but its guessed full-text route returned 404; the public ADAMS search endpoint located accession ML20074B004, legacy 8305170674. Read selected management, trip-design, operator-response and reliability-programme sections in the correct 149-page scanned PDF. Volume 2 is the later action report, separately titled and retained in [[Salem licensee and staff actions - NUREG-1000 Volume 2]].

**Who is behind it.** NRC Office of Nuclear Reactor Regulation task force evaluating the industry-wide implications of Salem. It draws on the Region I investigation, industry regulatory-response groups, vendor designs and prior failure analyses. Its conclusions mix observed deficiencies with recommendations and proposed rulemaking; it is not itself the final ATWS rule.

## Facts

- A review of the February 22 sequence-of-events record could have identified the first failed automatic scram: "would have enabled the operating staff or the Shift Technical Advisor to recognize that a failure to scram had occurred" (p.2-7). Original NRC review, April 1983. It found conflicting operator/post-trip interpretations and insufficient systematic review before restart. ^f1
- The contemporary Westinghouse manual switches used both undervoltage and shunt actuators, while "only the undervoltage trip attachments are actuated on an automatic reactor trip signal" (p.3-6). Original design analysis, April 1983. This distinction explains the separate remedy of automatically actuating the existing shunt attachments. ^f2
- Salem's cleared first-out panel lost evidence before the inconsistency was noticed: "the first-out panel was cleared of this information on February 22, 1983" (p.4-12). Original NRC review, April 1983; the report separately describes the remaining sequence recorder as a means of reconstructing the event. ^f3

## Views

- The task force warns that complex trips require documented analysis because "Important failures and system anomalies can be obscured or ignored" (p.2-8). Its reasoning is that the apparently obvious initiating cause can conceal failure of a safety function. No numerical confidence given. ^v1
- NRC rejects extrapolating Salem's favorable low-power/operator-position conditions to all events: "it is not reasonable to assume that the operators will always respond within 30 seconds" (p.4-11). This is an engineering judgment about severe ATWS recognition and available time, not a measured response-time distribution. ^v2
- It recommends training operators to back up automatic demands: "operators should be trained to back up all automatic scrams with a manual scram" (p.4-16). It also recommends proposing a diverse scram rule for Westinghouse plants (p.5-8). These are April 1983 recommendations; the adopted 1984 rule did not impose that diverse-scram requirement on every PWR vendor. ^v3

## Summary

The report treats Salem as a generic failure of maintaining and knowing the reliability of a fundamental safety function. Redundant breakers did not protect against similar failure mechanisms in their undervoltage attachments. Although manually energizing the shunt actuators succeeded, a more severe transient could provide less time for diagnosis and intervention.

The management review is closely connected to the hardware account. The first automatic failure was recorded but not understood before restart. The task force stresses detailed post-trip reconstruction, skepticism about apparent causes, preservation of indications and clear restart responsibilities. It also examines how safety classification, vendor information, maintenance practices and testing affect the reliability of components inside an otherwise redundant architecture.

The report's reliability-assurance proposals should be read as proposals. It calls for explicit lifetime attention to the trip system and recommends additional diverse-scram rulemaking for Westinghouse plants. The later final rule encouraged a voluntary reliability-assurance programme and imposed vendor-specific equipment requirements. Volume 2 and Generic Letter 83-28 supply the actual intermediate-term licensee/staff actions. Those distinctions prevent an aspirational recommendation in this report from being treated as an enacted design requirement.

## Key numbers

- April 1983 report; Salem's 25–30-second response appears in a discussion of why it cannot be assumed universally (p.4-11).
- Exact event-level intervals are retained in [[Salem automatic trip failures - NUREG-0977]], rather than inferred from this broader discussion.

## Methods and limits

- Generic engineering and management review, not a fleet failure-on-demand study.
- Digitized microform OCR is noisy; quotes use short intact passages, with line wrapping normalized.
- Recommendations here do not establish implementation; consult the final rule and later effectiveness assessment.
