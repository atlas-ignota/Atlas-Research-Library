---
type: "source"
kind: "legislation"
title: "Order Granting Exemptive Relief, Pursuant to Section 36(a)(1) and Rule 608(e) of the Securities Exchange Act of 1934, from Certain Provisions of Section 6.4(d)(ii)(C) and Appendix D, Sections 9.1, 9.2 and 9.4 of the National Market System Plan Governing the Consolidated Audit Trail"
author: ["U.S. Securities and Exchange Commission"]
issued: 2025-02-10
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/rules/sro/nms/2025/34-102386.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Consolidated audit trails and financial incident reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "Release No. 34-102386; File No. 4-698"
status: "unreviewed"
standing: "noncanonical"
---

# Order Granting Exemptive Relief, Pursuant to Section 36(a)(1) and Rule 608(e) of the Securities Exchange Act of 1934, from Certain Provisions of Section 6.4(d)(ii)(C) and Appendix D, Sections 9.1, 9.2 and 9.4 of the National Market System Plan Governing the Consolidated Audit Trail

**Provenance.** Original SEC 14-page exemption order; read operative provisions and the explicit efficiency/privacy discussion. Found through the privacy litigation and OIG audit. It is a regulatory exemption, not a court ruling.

**Who is behind it.** SEC changing its own data-collection framework in light of security risk and experience with transformed identifiers. The order's efficiency and cyber-risk balance is the agency's judgment, not a measured causal study of either harm or investigative delay.

## Facts
- Exempted fields include "names, addresses, and years of birth" for natural persons reported with transformed SSNs/ITINs (p.2; operative pp.12–13). Original February 10, 2025 legal change, narrower than eliminating customer linkage. ^f1
- Reporting continues for "a transformed value for the SSN/ITIN and the Firm Designated ID" (p.3). Original remaining requirement: CCIDs can still link activity across accounts/brokers without centralized plain-text names. ^f2
- SEC expressly acknowledges the exemption will "negatively impact regulatory efficiency" (p.10). Investigators may "contact the broker-dealer(s)" associated with an FDID for the underlying identity (p.10); this changes an internal query into an indirect request. Original regulatory assessment, not measured elapsed time. ^f3
- For an investigation starting with a named person, staff "may need to contact all broker-dealers" to locate accounts (p.11 n.51). Original stated limitation; the more onerous search direction differs from identifying one already-linked suspicious account. ^f4

## Views
- SEC judges that the benefits of centrally collecting these identity fields no longer justify associated risks, given effective transformed-ID linkage and improved indirect access. It anticipates automated or partly automated request-response mechanisms could reduce friction, without claiming such a replacement was already deployed (pp.2,8–11). ^v1

## Summary
The exemption retains cross-market customer linkage while removing particular identifying fields from centralized CAT reporting for the specified natural-person population. It builds on the 2020 move away from raw tax identifiers/full birth dates and does not eliminate FDIDs or transformed identifiers.

The order is unusually explicit about an evidentiary tradeoff. A regulator looking at suspicious linked trades can obtain names from a broker rather than directly from CAT, while an investigation beginning with a person's name can require a broader search across brokers. Both add work and manual intervention. The Commission still concludes privacy/security benefits justify the change and urges development of more efficient targeted requests.

This source prevents treating the original 2012 mandate or the 2024 CAIS phase as a static description of current centrally retained information. It also shows that faster general access and controlled identity access can be separate design choices. The predicted additional time is not quantified.

## Key numbers
- February 10, 2025 exemption; three identity field classes removed for the specified population (f1).

## Methods and limits
Legal order and agency balancing, not an operational experiment. Retained linkage is distinct from revealing a name; prospective technology mitigation is distinct from a deployed utility. Later codification/current amendments require separate checking.
