---
type: source
kind: paper
title: "WHOIS Right? An Analysis of WHOIS and RDAP Consistency"
author: ["Fernandez, Simon", "Hureau, Olivier", "Duda, Andrzej", "Korczynski, Maciej"]
issued: 2024
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-031-56249-5_9"
doi: "10.1007/978-3-031-56249-5_9"
arxiv: "2406.02046"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://www.springernature.com/gp/researchers/text-and-data-mining"
csl-type: book-chapter
oa-url: "https://arxiv.org/pdf/2406.02046"
oa-version: "submittedVersion"
---

# WHOIS Right? An Analysis of WHOIS and RDAP Consistency

**Provenance.** Primary protocol-consistency measurement; read [arXiv v1 HTML](https://arxiv.org/html/2406.02046v1), methods and email results. DOI-helper verification completed on 2026-10-13; the proceedings metadata is above, and the arXiv manuscript remains the edition previously read.

**Who is behind it.** Univ. Grenoble Alpes, CNRS, Grenoble INP and LIG Internet-measurement researchers. No commercial validation-product interest was identified in the material read.

## Facts

- December 6–31, 2022 collection covered 55 million domains and 164 million records (§§3.1–3.2): "164 million". Original; selection required recognized servers for both protocols. ^f1
- Email sets differed for 18,958,821 domains, 34.5% (Table 2; §4.3): "34.5%". Original; all extracted email roles pooled. ^f2
- Some 8.8% of analyzed domains had a record pair with "no common email addresses" (§4.3). Original; different or anonymized emails need not be undeliverable. ^f3

## Views

- Authors advise caution about interchangeability of registration sources (Conclusion). Their headline 7.6% inconsistent-domain result excludes email fields (§4 opening). ^v1

## Summary

The researchers compared records across protocols and across registry and registrar servers, following referrals and collecting each domain's records close together in time. Email disagreement was common, but the paper measured record consistency rather than successful contact or the correctness of an operator's identity. Some discrepancies reflect extra role addresses or privacy-related email transformations.

This warrants retaining the origin of every contact claim: protocol, server, queried resource, retrieval time, referral chain and contact role. Combining all addresses into one undifferentiated list could hide whether the candidate belongs to a registrar, an administrative contact or an abuse desk. A disagreement should prompt verification appropriate to the role; it should not automatically remove every candidate or treat one protocol as ground truth.

The paper concerns domain registration. Applying its measured rate to IP-number registries, cloud customer attribution or data-centre operators would require another study. It also uses an older measurement window, so it does not quantify current performance after later registration-policy and protocol changes. The useful result is methodological: a clean machine-readable reply can still disagree with another registration source. Neither protocol syntax nor agreement between servers establishes that a mailbox reaches a person authorized to suspend a workload. A responder benchmark should therefore retain contact consistency and operational reachability as separate outcomes.

## Key numbers

f1–f3 preserve the record/domain distinction. The 7.6% non-email headline is not an abuse-contact error rate.

## Methods and limits

Sample drawn from about 200 million dual-protocol eligible domains; 242 WHOIS parsing templates; approximately one-minute paired acquisition. No email-delivery or operator-response experiment.

## Versions

PAM 2024 chapter, pp. 206–231; [arXiv v1](https://arxiv.org/abs/2406.02046), submitted 2024-06-04, is the same work. The arXiv rendering states a perpetual nonexclusive arXiv license.
