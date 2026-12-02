---
type: "source"
kind: "report"
title: "In the Matter of The Options Clearing Corporation: Order Instituting Administrative and Cease-and-Desist Proceedings Pursuant to Sections 19(h) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2023-02-16"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2023/34-96945.pdf"
report-number: "34-96945; File 3-21304"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Regulation SCI systems oversight and enforcement","Cyber incident notification clocks and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of The Options Clearing Corporation: Order Instituting Administrative and Cease-and-Desist Proceedings Pursuant to Sections 19(h) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order

**Provenance.** Original SEC order, found through SCI notification enforcement searches. Read the consent, model/control findings around ¶¶33–41 and sanctions. [Press release 2023-31](https://www.sec.gov/newsroom/press-releases/2023-31) is another account of the same action.

**Who is behind it.** SEC settlement findings; OCC did not admit or deny them apart from jurisdiction. The action follows the distinct [[Options Clearing Corporation - 2019 SEC controls settlement]]. Clearing-risk violations and SCI reporting breaches are combined in the sanction.

## Facts
- OCC omitted liquidation costs from its clearing-fund shortfall calculation from October 2019 to May 17, 2021; at the early-May peak, the fund was “$588 million smaller than was required under OCC’s rules” (p. 9, ¶¶34–35). As found February 2023; original settlement findings. Footnote 11 says resources at discovery nevertheless covered the largest participant-family default in extreme but plausible conditions; the shortfall is not an actual default loss. ^f1
- OCC “first realized” the liquidation charge was missing on “April 21, 2021” (p. 9, ¶36); a responsible SCI delegate learned of it that day (¶37). Original discovery finding, as recorded 2023. ^f2
- OCC did not contact SEC staff to schedule a meeting until “May 4, 2021” (p. 10, ¶38), and informed staff of the omitted charge on “May 5, 2021” (¶39). Original findings of scheduling and oral disclosure, distinct from discovery and formal SCI filing. ^f3
- OCC increased the fund on “May 17, 2021” (p. 10, ¶40); it did not submit an SCI notification until its quarterly de minimis list on “July 30, 2021” (¶41). The SEC found the issue was “not a de minimis SCI event” (¶41). As found 2023; original remediation and reporting findings, not an outage incident. ^f4
- The SEC ordered “$17,000,000” in penalties (sanctions IV.C), censure and remedial undertakings. As ordered February 16, 2023; original sanction covering several clearing and SCI violations, not an SCI-only penalty. ^f5

## Views
- The order treats a critical system operating contrary to the approved clearing-fund rules as a substantive SCI issue requiring timely notification, even though staff were later briefed orally. It gives no estimate of outages prevented. ^v1

## Summary
The case is an important example of an SCI systems compliance issue that was not a service outage. OCC's stress-testing system did not incorporate a required liquidation-cost charge, causing the clearing fund to be smaller than its own rules required. Internal model validation and audit work had failed to surface or correct the defect described in the order.

The chronology distinguishes discovery, briefing the regulator, resizing financial resources and making a formal SCI filing. Discovery on April 21 did not lead to an immediate notification. Staff were informed in May; the fund was increased May 17; the SCI filing arrived in the July quarterly list. The SEC rejected the de minimis classification.

The $588 million describes a rule-required resources gap, not losses suffered. Likewise the $17 million is a combined enforcement amount. This selected action cannot provide an overall reporting-compliance rate.

## Key numbers
- April 21 discovery; May 5 oral disclosure; May 17 resizing; July 30 quarterly SCI notification (¶¶36–41).
- $588 million peak rule-required shortfall; $17 million combined SEC penalty.

## Methods and limits
Read the primary relevant passages. Consent findings, not admissions. No outage, default-loss or causal effectiveness count should be inferred; preserve footnote 11's qualification.
