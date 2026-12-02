---
type: "source"
kind: "paper"
title: "Make Notifications Great Again: Learning How to Notify in the Age of Large-Scale Vulnerability Scanning"
author: ["Cetin, Orcun","Gañán, Carlos","Korczyński, Maciej","van Eeten, Michel"]
issued: 2017
publisher: "WEIS2017"
link: "https://research.tudelft.nl/en/publications/make-notifications-great-again-learning-how-to-notify-in-the-age-/"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Abuse reporting and provider response"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Make Notifications Great Again: Learning How to Notify in the Age of Large-Scale Vulnerability Scanning

**Provenance.** Imported from dot escher's Notification Routes - Delivered Alerts Are Not Verified Remediation.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- The network abuse contact campaign sent 417 notifications with 36 initial failures. First-campaign initial failures were 70.40% for demonstration links and 67.73% for conventional messages. Exact excerpt: "Only 36 out of the 417 notiﬁcations generated a delivery failure." (§III-A3, printedp5;TableI,p6). As reported in the edition dated 2017; Original randomized notification campaigns; TableI row alignment visually checked. ^f1
- At 19 days, first-campaign remediation was 18.35% (267 SOA contacts) for demonstration links, 14.23% (260) for conventional messages, and 5.02% (657) for control. Treated denominators exclude unreachable contacts, so these are not intent-to-treat estimates. Exact excerpt: "excluding those that we could not reach" (§III-B and TableII, printedp6). As reported in the edition dated 2017; Original outcomes; TableII campaign/day columns and group rows visually verified. ^f2
- Remediation means subsequent scans no longer detect the vulnerability; it is not acknowledgment or an audited repair endpoint. Exact excerpt: "if it no longer appeared vulnerable in any subsequent scan" (§II-E, printed p.5). As reported in the edition dated 2017; Original definition. ^f3

## Views

- Authors emphasize reaching the right contact and incentives. Historical DNS results are analogical for rogue deployment response; nonreply does not establish nonaction or durable repair. Source authors/organization: Cetin, Orcun; Gañán, Carlos; Korczyński, Maciej; van Eeten, Michel. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

The authors run sequential campaigns contacting vulnerable DNS operators, domain owners and network abuse contacts, testing conventional messages versus demonstration links. Deliverability varies greatly. Notifications modestly improve scanning-defined remediation but demonstration links have no statistically detected advantage. Excluding unreachable treatments and different campaign aggregation impede causal channel rankings.

The network abuse contact campaign sent 417 notifications with 36 initial failures. First-campaign initial failures were 70.40% for demonstration links and 67.73% for conventional messages. At 19 days, first-campaign remediation was 18.35% (267 SOA contacts) for demonstration links, 14.23% (260) for conventional messages, and 5.02% (657) for control. Treated denominators exclude unreachable contacts, so these are not intent-to-treat estimates.

## Methods and limits

Selected original methods, results and limitations; no replication. RenderedPDFp 6 TablesI-II-III verified. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://mkorczynski.com/WEIS2017Cetin.pdf)
- [Other linked edition or publication record](https://research.tudelft.nl/en/publications/make-notifications-great-again-learning-how-to-notify-in-the-age-/)

## Reproduction

No copyright, All rights reserved, reproduction restriction or reuse licence found in fetched authorPDF; default freely published fulltext applies.

Notification Routes - Delivered Alerts Are Not Verified Remediation - Full text
