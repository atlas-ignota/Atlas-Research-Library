---
type: "source"
kind: "report"
title: "In the Matter of New York Stock Exchange LLC: Order Instituting Cease-and-Desist Proceedings Pursuant to Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2026-03-06"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2026/34-104934.pdf"
report-number: "34-104934; File 3-22608"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Regulation SCI systems oversight and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of New York Stock Exchange LLC: Order Instituting Cease-and-Desist Proceedings Pursuant to Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order

**Provenance.** Original SEC order found in searches for later SCI enforcement. Read the summary, recognition/notification chronology, monitoring findings, remedies and sanction.

**Who is behind it.** SEC settlement findings, accepted by NYSE without admitting or denying apart from jurisdiction (p. 1). The SEC describes an actual market malfunction, but the case is not an independent evaluation of SCI's overall effect.

## Facts
- On January 24, 2023, NYSE “failed to run opening auctions for 2,824 NYSE-listed securities” (pp. 1–2, ¶1). Primary and backup systems running simultaneously caused incorrect state information (¶2). As found March 2026; original incident findings. ^f1
- Staff recognized missing auctions at “approximately 10:09 AM”; an immediately reportable SCI event was declared at “10:15 AM”; NYSE notified the SEC at “10:19 AM” (p. 8, ¶33). As described for January 24, 2023; original separate awareness, declaration and notification endpoints. ^f2
- Consequences included “84 securities” with LULD pauses, “Over 4,000 trades” undone, and payments of “over $5.77 million” to member organizations (p. 8, ¶¶36–37). As recorded March 2026; original incident consequences, not separate outage counts or regulator penalties. ^f3
- The SEC found NYSE “failed to establish any written policies and procedures” monitoring whether opening auctions actually occurred (p. 9, ¶40), violating SCI Rule 1001(a)(2)(vii); it also violated its own opening-auction rule and Exchange Act §19(g)(1). Original March 2026 settlement findings. ^f4
- The order imposed “$9,000,000.00” (p. 10, IV.C) and cease-and-desist relief for the SCI and Exchange Act violations. As ordered March 6, 2026; original combined sanction. This was not charged as a late-notification case. ^f5

## Views
- The SEC describes specific NYSE remedial changes: monitor that auctions actually ran, require second approval to override a failed health check, and separately verify the backup is inactive (p. 9, ¶45). It considered those changes when accepting settlement; the order does not publish a recurrence-rate evaluation. ^v1

## Summary
The case makes operational monitoring a concrete SCI duty. NYSE's systems transitioned securities into continuous trading although opening auctions had not occurred. A running backup system contributed incorrect information to the primary system, and staff lacked specific monitoring to verify completion of auctions.

The subsequent investigation distinguished the first recognition of missing auctions from declaration and regulator notice. The charges, however, concern inadequate monitoring and failure to follow exchange rules. Treating the gap between market open and notice as an independently adjudicated late-reporting violation would overstate the order.

The remedy discussion gives unusually specific examples of corrective design: verify the desired business operation rather than an intermediate state, add approval to health-check overrides and check that the backup is inactive. Those documented changes are evidence of corrective action, not proof of a measured reduction in later outages.

## Key numbers
- 2,824 securities missed opening auctions; 84 LULD pauses; over 4,000 undone trades.
- $9 million combined penalty; over $5.77 million separate member-loss payments.

## Methods and limits
Selected primary order passages; no admissions apart from jurisdiction. One documented 2023 event, enforced in 2026, supplies no before/after rate or causal counterfactual.
