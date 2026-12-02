---
type: "source"
kind: "report"
title: "In the Matter of Goldman, Sachs & Co. — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2015-06-30"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2015/34-75331.pdf"
report-number: "34-75331; 3-16665"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Goldman, Sachs & Co. — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order

**Provenance.** Primary SEC order on the 20 August 2013 options incident, found from SEC release 2015-133. Read the technology change, circuit-breaker chronology, exposure calculation and violation findings. The press release is another account of this same action.

**Who is behind it.** SEC enforcement findings accepted in a settlement without admission or denial, apart from jurisdiction. Original regulator reconstruction; no representative sample or experimental evaluation.

## Facts

- GSCO’s message-rate circuit breakers "automatically blocked" subsequent orders to the affected exchange until manually lifted (§28, p.7). They used messages per one-minute interval, including orders, cancellations and replacements. Original description of controls in use by 20 August 2013. ^f1
- The first ARCA/AMEX stop "tripped for the first time" at 08:44 and was lifted at 09:01 without required technology-team authorization (§31, p.8). Further trips at 09:07 and 09:15 were lifted at 09:12 and 09:18 (§§33–34). Original chronology for 20 August 2013; these are trip/override timestamps, not measurement of machine blocking latency. ^f2
- After a 09:32 clearing of all circuit breakers, all tripped again between 09:32 and 09:35; these blocks "remained in place through the evening" and were not overridden (§35, p.8). Management then directed shutdown of all options flow. Original chronology; the order does not time completion of all outstanding cancellations. ^f3
- Before all outstanding orders were cancelled, "approximately 1.5 million options contracts" had executed (§37, p.9). Loss after exchange cancellations and price adjustments was about $38m, distinct from up to $500m potential gross exposure. Original SEC finding, August 2013. ^f4
- Capital exposure was computed "every 30 minutes" (§39, p.9), with no automatic entry prevention on breach (§40). Missing flows and open orders understated utilization (§§41–42), but footnote 6 (p.10) says the capital threshold would not have been exceeded on the incident day even with complete inputs. Original findings covering 2012–2013; this separate deficiency is not asserted to have caused this incident. ^f5

## Views

- SEC concludes that weak pre-market price checks, repeated unauthorized lifting of automatic stops and incomplete software-change procedures jointly failed to prevent erroneous orders (§§44–46, pp.10–11). The rate stops operated, while human decisions reopened the path; this is a regulator finding, not an estimated industry override frequency. ^v1

## Summary

A router configuration turned internal contingent indications into live $1 orders. Testing covered one correctly configured symbol stripe but missed the misconfigured stripe; the monitoring team was not told that the new flow would begin (§§21–24, p.6). Pre-market price checks allowed prices between $0.01 and $3,090 on the relevant day, based on the highest-priced option of any kind rather than each option’s price (§§7,25–27).

Unlike a story of a wholly absent stop, this case records working automatic message-rate blocks repeatedly lifted by an operator. The required authorization was not obtained; the technology team had no formal lifting criteria, and past practice had normalized clearing blocks before completing investigation (§§28–35). Final unoverridden trips followed shortly after market open, but already submitted orders could still execute. The order separately criticizes capital monitoring every 30 minutes and missing flows; it expressly does not establish a capital-threshold breach on this incident day. The settlement imposed a $7m penalty (Part IV.C, p.12).

## Key numbers

08:44 first trip; 09:01 first lift; final unoverridden trips 09:32–09:35 (§§31–35, p.8); 1.5m contracts and $38m ultimate loss (§37, p.9).

## Methods and limits

Selected settled enforcement action. Trip, override, order-generation shutdown, cancellation and later trade reversal are distinct endpoints; complete cancellation time is absent.
