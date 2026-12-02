---
type: "source"
kind: "report"
title: "In the Matter of Avaya Holdings Corp. — Order Instituting Cease-and-Desist Proceedings, Pursuant to Section 8A of the Securities Act of 1933 and Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2024-10-22"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2024/33-11320.pdf"
report-number: "33-11320; 34-101398; 3-22269"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Avaya Holdings Corp. — Order Instituting Cease-and-Desist Proceedings, Pursuant to Section 8A of the Securities Act of 1933 and Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order

**Provenance.** Official SEC settlement order, read in full after following the four-company enforcement release and dissent. Avaya SEC order - Misleading scope of SolarWinds-linked compromise 2024 - Full text.

**Who is behind it.** Negotiated SEC findings, accepted without admitting or denying them (except jurisdiction), rather than findings after trial. The Commission is both enforcer and issuer of the account; cooperation credit affected the penalty. Sections 17(a)(2)/(3) allow negligence liability, without proof of scienter.

## Facts

- Avaya's February 9, 2021 Form 10-Q described “a limited number of Company email messages” and no evidence of other internal-system access. SEC found omission of cloud-file access, year-long unmonitored presence, likely nation-state attribution and a compromised security responder's mailbox materially misleading (¶10, p.4). Original 2024 settlement finding about the 2021 filing. ^f1
- The actor accessed “145 shared files”; Avaya recovered 44 and could not inspect the content of the remaining 101 (¶8, p.3). Some recovered files contained security procedures, third-party application passwords, remote-access instructions or customer configuration information. Original finding; incomplete recovery leaves uncertainty, not proof that all files were sensitive. ^f2
- The vendor-run cloud environment was “not technically” internal but held ordinary company documents (¶10, p.4). SEC rejected the narrower wording as omitting material known access. Original 2024 finding. ^f3
- SEC records no adequate subsequent correction: “Avaya never publicly made any statements or disclosure that corrected” the material misstatements/omissions (¶12, p.4). Its May 2022 mention of state-sponsored attacks did not correct the scope account. Original account as of the order, not a search of all later filings. ^f4
- Penalty “$1,000,000”, due within ten days, plus cease-and-desist relief (§IV.A–B, p.5). Cooperation-based reduction can be revisited if the company knowingly supplied materially false/misleading information to SEC (§IV.D, p.7). Original 2024 disposition. ^f5

## Views

- SEC reasons that a communications provider's protection of sensitive data is central to reputation and customer retention, making these omissions material in context (¶10). This is its materiality assessment, not a loss estimate or a rule requiring every technical detail. ^v1

## Summary

The misleading feature was the boundary drawn around the incident: limited email access and no other internal-system evidence, despite known access to a business cloud file store and the mailbox of a responder. The order does not infer breach scope solely from infected Orion installations. It separately describes cloud compromise by likely the same actor using other means.

The inability to recover most accessed files matters to interpretation. A bounded positive claim about scope can mislead when the company knows relevant evidence is unavailable. SEC also examined whether later disclosures actually repaired the earlier impression; adding the actor's sponsorship did not repair the missing scope information. The order imposes ordinary antifraud/reporting relief and a penalty. Its cooperation clawback protects truthfulness to the regulator; it is not an express public correction schedule.

## Key numbers

- 145 accessed files; 44 recovered; 101 not recoverable for content review (¶8; ^f2).
- $1m civil penalty (§IV.B; ^f5).

## Methods and limits

One consent order, not contested factfinding. No measured post-settlement change in accuracy, disclosure speed or containment. The recorded absence of correction predates the settlement and cannot establish that its penalty failed to deter future conduct.
