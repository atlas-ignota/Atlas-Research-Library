---
type: "source"
kind: "report"
title: "Facebook, Inc. v. Power Ventures, Inc., order and amended opinion"
author: ["United States Court of Appeals for the Ninth Circuit","Graber, Susan P."]
issued: "2016-12-09"
publisher: "United States Court of Appeals for the Ninth Circuit"
link: "https://cdn.ca9.uscourts.gov/datastore/opinions/2016/12/09/13-17102.pdf"
report-number: "Nos.13-17102 and 13-17154; amended opinion; 844 F.3d 1058"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Facebook, Inc. v. Power Ventures, Inc., order and amended opinion

**Provenance.** Read the official December 9, 2016 amended opinion’s background, CFAA and California §502 analysis, especially printed pp.13–20. The July 12 opinion is an earlier version of the same work and is not a separate note. Found while checking whether a customer can authorize a responder to use a platform that objects.

**Who is behind it.** Published Ninth Circuit judicial decision by Judge Graber, with Wardlaw and Murguia on the panel. The syllabus explicitly is not part of the opinion; facts and holding below come from the judicial text. It predates Van Buren and is not a comprehensive current-law citation treatment.

## Facts

- The court distinguishes explicit withdrawal of access from a "violation of the terms of use" alone, which does not establish CFAA liability (pp.15–16). Original amended judgment, 2016-12-09, read 2026-10-14. ^f1
- It holds user consent insufficient after "Facebook’s express revocation of permission"; Power needed permission from users controlling their data and Facebook controlling the servers (p.18). Original amended judgment, same dates. ^f2
- It reserves situations involving "an automatic boilerplate revocation" after a terms violation rather than deciding them (p.16 n.1). Original amended judgment, same dates. ^f3

## Views

- The panel reasons from separate control over data and platform access: permission to use one does not necessarily defeat the other actor’s explicit exclusion. It holds Power liable after the individualized cease-and-desist letter and continued access, while distinguishing ordinary terms-of-use violations. This is a case-specific legal holding. ^v1

## Summary

Power’s users had authorized a service to access their Facebook information and send promotional messages. Facebook later sent a cease-and-desist letter and imposed IP blocks. Power continued using the platform and changed IP addresses. The amended opinion found CFAA and California §502 liability after explicit permission withdrawal, while rejecting the separate CAN-SPAM claim.

For the advance-consent question, the case provides a useful warning against treating customer permission as sufficient authority over the entire infrastructure stack. The opinion’s bank-and-safe analogy distinguishes the user’s control of data from the provider’s control of premises or servers. A customer-appointed response team should therefore obtain explicit infrastructure-provider permission for the planned access and intervention, with scope corresponding to the provider’s actual authority.

It also warns against a shortcut in the other direction. The court did not hold that any use-policy breach automatically becomes criminal access. It specifically reserved automatic boilerplate withdrawal following a terms violation. An AI continuing to run after a contract dispute should not be treated as automatically satisfying every CFAA element, and a civil response plan need not depend on that criminalization theory.

This case does not resolve a negotiated irrevocable authorization, modern cloud tenancy, remote deletion, copyright conditions or a valid consent withdrawal under every legal system. It predates Van Buren; the library’s separate Van Buren note addresses the Supreme Court’s later distinction between access boundaries and misuse of permitted access. A current enforceability assessment needs the actual agreement, actors and jurisdiction. No general right to follow a model onto an objecting host is established.

## Key numbers

- Filed July 12, 2016; amended December 9, 2016.
- Holding ties the relevant unauthorized-access period to the individualized December 1, 2008 notice; this is not a measured operational shutdown latency.

## Methods and limits

Background and relevant access holdings read from the amended opinion, not all appellate docket material or later treatment. No automated citation service or legal advice about a live contract. Application to response-team authority is an analogy.
