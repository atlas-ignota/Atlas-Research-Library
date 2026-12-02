---
type: "source"
kind: "report"
title: "Embedded Digital Devices in Safety-Related Systems"
author: ["U.S. Nuclear Regulatory Commission"]
issued: "2016-04-29"
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML1511/ML15118A015.pdf"
report-number: "RIS 2016-05; ML15118A015"
accessed: "2026-10-16"
license: "U.S. government work"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Sustaining legacy components and independent replacement supply"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Embedded Digital Devices in Safety-Related Systems

**Provenance.** NRC regulatory issue summary found from the earlier legacy-supply lead. Read pp.1–5 and reviewed scope/record-copy pagination; physical p.2 visually checked. Full text: Embedded Digital Devices in Replacement Equipment - NRC RIS 2016-05 - Full text.

**Who is behind it.** NRC staff explaining existing safety-related equipment requirements. This is historical 2016 regulatory guidance, not a new rule, cost survey or October 2026 legal-status assessment.

## Facts

- “The NRC does not accept EDDs as strictly hardware components” (p.2). The discussion includes software-developed logic, FPGAs, CPLDs, ASICs and memory devices, even when permanently or semi-permanently embedded. Original NRC position, April 2016. ^f1
- The RIS itself “requires no specific action or written response” (p.1); it identifies existing requirements rather than creating a new response obligation. Original statement, April 2016. ^f2
- NRC explicitly includes “time-delay relays” among equipment that may contain digital technology (p.2), alongside breakers, actuators, pumps, emergency diesel generators and UPS equipment. Original regulatory scope/examples, April 2016; **fixed external function does not certify nonprogrammable internals**. ^f3

## Views

- NRC says procurement controls must identify embedded digital content and qualification must cover real operating environments and possible common-cause failures. Simplicity or limited functionality does not automatically remove software concerns (pp.3–5). ^v1

## Summary

The summary addresses hidden digital content in safety-related equipment procured as ordinary replacement parts or upgrades. NRC distinguishes actuation equipment and its embedded functions from more obvious computer-based protection systems. A relay, breaker or power source can require digital evaluation even if its outward function appears unchanged and it has little user configurability.

NRC’s concern is the actual design and application: software-developed logic can introduce common-cause failures, electromagnetic susceptibility and new interaction modes. Qualification and procurement processes must identify those properties and evaluate the installed environment. The document repeats earlier NRC operating-experience notices, including Information Notice 1994-20’s Beaver Valley timer/relay replacement account and Information Notice 2007-15’s Browns Ferry communications event; those underlying notices were not independently read here, so no fresh incident measurement is recorded.

The guidance provides a necessary boundary for economic comparison. The RIS does not price the associated engineering, dedication, licensing or recurring surveillance work. Its own statement imposes no specific action or written response, while pointing to existing requirements applicable to the relevant nuclear facility sector. Part 73 security and Part 74 accounting questions are explicitly outside its scope; this note does not treat the document as a cyber rule or as a current legal update.

## Key numbers

No resolution NRE, unit prices, lead times, programme budgets or line-retention fees reported.

## Methods and limits

Regulatory explanation and repeated operating experience. RIS has 18 numbered pages plus a final official-record routing page in the 19-page PDF; all retained in the companion. Only pp.1–5 closely read for this item. See [[Undeclared Digital Content in Legacy Replacements - NRC 2021]] for the related technical review.
