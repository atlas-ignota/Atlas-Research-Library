---
type: source
kind: report
title: "ED 24-01: Mitigate Ivanti Connect Secure and Ivanti Policy Secure Vulnerabilities"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2024-01-19
publisher: "CISA"
link: "https://www.cisa.gov/news-events/directives/ed-24-01-mitigate-ivanti-connect-secure-and-ivanti-policy-secure-vulnerabilities"
report-number: "Emergency Directive 24-01; V1 issued 2024-01-31; V2 issued 2024-02-09, updated 2024-03-04"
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

# ED 24-01: Mitigate Ivanti Connect Secure and Ivanti Policy Secure Vulnerabilities

**Provenance.** Official directive with consolidated Supplemental Directions V1 and V2; read all required actions, reporting and duration sections, plus the March 4 V2 revision. Also checked the separate V1 page. Found through targeted searches for actual shutdown compliance. Full text: CISA ED 24-01 - Ivanti disconnection rebuild and status reporting - Full text.

**Who is behind it.** CISA is the issuer and receiver of agency inventory/status reports. Its warning about possible factory-reset persistence is precautionary and research-informed; this document is not a census of observed successful persistence or completed agency remediation.

## Facts
- The original mitigation-import deadline was January 22, 2024, followed by the external integrity checker "Immediately after importing" the XML file (original Required Actions 1–2). As of January 19, 2024; original requirement, not a measured completion rate. ^f1
- V1 required agencies to "disconnect all instances" by February 2 and report status February 5; returning devices required factory reset, rebuild/upgrade and credential/certificate changes (V1 Required Actions). As of January 31 / February 5, 2024; original escalation from selective removal to universal disconnection of the two named product solutions. ^f2
- V2 specified further patching by February 12, status reporting February 14 and domain-account actions by March 1 (V2 Required Actions and Reporting). Its wording "If an agency did not previously complete" the disconnection requirement directs immediate action, without saying how many agencies were late. As of February 9 / March 4, 2024; original supplemental deadlines and contingency. ^f3
- A cross-agency status/issues report was due "By June 1, 2024" to DHS, the National Cyber Director, OMB and the federal CISO (CISA Actions). Original reporting commitment; not a public outcome report located in this session. ^f4

## Views
- In the March 4 update CISA advises defenders to assume sophisticated actors may survive a factory reset, reasoning from incident response, industry accounts and laboratory findings (V2 Background). This is a risk-management assumption, not a disclosed count of federal reset failures. ^v1

## Summary
The Ivanti sequence demonstrates a moving recovery target. January's directive required temporary mitigations, external integrity checking and removal of products showing compromise. Late January's V1 superseded the recovery action and required every affected Connect Secure and Policy Secure instance to disconnect by February 2. A device could return only after reset, rebuild/upgrade and changes to exposed secrets. Domain-account and token actions extended beyond the appliance itself.

V2 added a newly disclosed vulnerability, another patch deadline, updated status reporting and later warnings about possible rootkit-level persistence. It retained the earlier universal disconnection obligation, explicitly telling any agency that had not done so to act immediately. That conditional wording is not evidence that a particular number missed the deadline. Nor does a required rebuild establish how many appliances were actually rebuilt or permanently replaced.

Public outcome evidence found elsewhere is fragmentary. A January 19 press call described about 15 agencies using the products and already applying mitigation. CISA later disclosed its own two-system incident despite saying it rapidly complied; FDIC separately reported completing all required actions. Those statements do not provide a cross-agency February 2 compliance fraction, fleet device count, or completed post-rebuild verification result.

The main page retrieved October 15, 2026 still presents the directive and its duration clause without a closure banner. It is not among the January 2026 retirement announcement's ten directives: that list includes the different ED 21-03 on Pulse Connect Secure. Its promised June status report would be the most direct missing aggregate record.

## Key numbers
- January 22 mitigation; February 2 disconnect; February 5 first V1 report (f1–f2).
- February 12 new patch; February 14 V2 status; March 1 account actions/report (f3).
- June 1, 2024 cross-agency status report commitment (f4).

## Methods and limits
Normative document; no public agency denominator, device counts, completion timestamps, replacements, clean-rebuild attestations or later-compromise census. V1 and V2 are versions of this work, kept here rather than separate source notes. No inference that the unseen report was never delivered. Compare [[CISA letter to Grassley - Ivanti compliance and two compromised systems]], [[CISA CSAT Ivanti notification - discovery and isolation]], and [[FDIC 2024 Report on Cybersecurity and Resilience - Ivanti compliance]].
