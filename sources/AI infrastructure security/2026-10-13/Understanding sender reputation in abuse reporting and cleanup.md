---
type: source
kind: paper
title: "Understanding the role of sender reputation in abuse reporting and cleanup"
author: ["Çetin, Orçun", "Hanif Jhaveri, Mohammad", "Gañán, Carlos", "van Eeten, Michel", "Moore, Tyler"]
issued: 2016-12
publisher: "Journal of Cybersecurity"
link: "http://dx.doi.org/10.1093/cybsec/tyw005"
doi: "10.1093/cybsec/tyw005"
accessed: 2026-10-13
license: "CC BY-NC 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies","Abuse reporting and provider response","Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
oa-url: "https://academic.oup.com/cybersecurity/article-pdf/2/1/83/10833175/tyw005.pdf"
oa-version: "publishedVersion"
---

# Understanding the role of sender reputation in abuse reporting and cleanup

**Provenance.** Primary randomized experiment, found through abuse-response searches. Read the final published [open PDF](https://pure.tudelft.nl/ws/portalfiles/portal/41069162/tyw005.pdf), pp.83–98, including sampling and response analysis. The 2026-10-13 pass downloaded and checked that edition and ran the DOI helper, which returned `bib: verified` and `retracted: false`. Its month-level date is the bibliographic record; the page separately gives advance access on 22 December 2016.

**Who is behind it.** Delft, SMU and Tulsa researchers; DHS through a DIMACS subcontract and NWO support are stated. StopBadware supplied a sender account. A private Asprox feed determined the sample.

## Facts

- Of 480 contacts, 89 replied; 11 replies were human and 78 automated (p. 93): "89 contacts". Original; December 2014–February 2015. ^f1
- Owner notices bounced 173/240, versus one hosting-provider bounce (p. 93): "bounced back once". Original; owner WHOIS plus abuse@domain fallback; missing host contacts were excluded (p. 84). ^f2
- After 16 days, 48% of nonresponding hosting contacts had some remediation (p. 94): "48% had". Original; historical partial-remediation endpoint. ^f3

## Views

- Authors found no evidence that sender organization reputation improved cleanup; prior trusted relationships were untested (Abstract; Limitations). ^v1

## Summary

The experiment randomized notices from an individual, university or anti-malware organization, alongside controls. Hosting contacts received mail much more reliably than the constructed owner-contact route. Most contacts supplied no reply, yet some silent hosting providers cleaned up the reported infection. This gives separate evidence about delivery, acknowledgment and observable action.

The distinction suggests that a responder directory should record several independently checked properties. The initial resource-to-provider match should carry a timestamp. Mail delivery should be recorded separately from a human acknowledgment, and the person acknowledging should establish which account or workload they can affect. Verification of the requested intervention would then complete a different record. These are proposed measurement stages, not outcomes measured by this paper.

The old web-malware experiment cannot supply today's probability of reaching the operator of an arbitrary GPU workload. Its selected hosts, messages and readily observable malicious URLs are different from a compute account whose behavior may be disputed or invisible to an outsider. Nor does a familiar organizational sender test a negotiated emergency relationship with a specific on-call provider employee. The study's practical value is to prevent two shortcuts: treating a deliverable provider mailbox as a reachable customer, and treating silence as proof of inaction.

## Key numbers

- Delivery: f2; replies: f1; partial action among nonresponders at day 16: f3. These denominators are different.

## Methods and limits

Two campaigns; one botnet; 16-day observation; evasive malware affected verification. No measured complete workload shutdown or reinfection endpoint.

## Versions

[Publisher page](https://academic.oup.com/cybersecurity/article/2/1/83/2629556) and Delft PDF are the same journal work. The PDF's CC BY-NC notice is an exception to the repository cover's general redistribution restriction.
