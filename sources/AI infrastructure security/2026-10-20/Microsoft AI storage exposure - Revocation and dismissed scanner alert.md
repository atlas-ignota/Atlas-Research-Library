---
type: source
kind: post
title: "Microsoft mitigated exposure of internal information in a storage account due to overly-permissive SAS token"
author: ["Microsoft Security Response Center"]
issued: 2023-09-18
publisher: "Microsoft Security Response Center"
link: "https://www.microsoft.com/en-us/msrc/blog/2023/09/microsoft-mitigated-exposure-of-internal-information-in-a-storage-account-due-to-overly-permissive-sas-token/"
accessed: 2026-10-20
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1 (Escher dot import, Microsoft companion source)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Microsoft AI storage exposure: revocation and dismissed scanner alert

**Provenance.** Microsoft's official response, linked in Escher's 38TB exposure draft. Read the actual primary-page title, byline, date, Summary and Improving detections sections. Kept separately from Wiz's external discovery account because this is an independent work with operator-side evidence.

## Who is behind it

MSRC has access to Microsoft's internal investigation and detection systems. The company has commercial and reputational interests in limiting perceived impact; investigation conclusions and repair claims are not independent assurance.

## Facts

- Wiz notified MSRC on June 22, 2023: Microsoft says Wiz "reported the issue" on that date (Summary, paragraph beginning After identifying the exposure). As of the event, reported 2023-09-18; original recipient's account. ^f1
- Microsoft dates revocation and prevention of external access to June 24, 2023, describing this as "mitigating the issue" (same Summary paragraph). This is the mitigation endpoint, distinct from notification. As of 2023-06-24, reported 2023-09-18; original operator account, without an independent cessation measurement. ^f2
- Microsoft's historical repository rescan had detected the SAS URL, but the finding was "incorrectly marked as a false positive" (Improving detections for future cases). Microsoft reports fixing the root cause and confirming reporting, without publishing a denominator or independent retest. As of 2023-09-18; original operator description of its own detection pipeline. ^f3

## Views

- Microsoft concludes its investigation found no customer-data exposure or risk to other internal services. It frames proper SAS-token configuration and management as the issue, rather than a vulnerability in Azure Storage. These are attributed investigation conclusions; no numerical confidence or independent verification is supplied. ^v1

## Summary

Microsoft responds to Wiz's discovery of an overly permissive storage token published alongside open-source AI research artifacts. It describes exposure of backups of two former employees' workstation profiles and internal Teams messages, while concluding that customer data and other internal services were not put at risk. The response distinguishes notification on June 22 from mitigation on June 24, 2023 (Summary; f1-f2). Those dates do not establish how long any unauthorized party accessed the material or whether hostile copying occurred.

The detection account is particularly informative. Microsoft's historical public-repository scanner found the same URL that Wiz reported, but the alert was classified as a false positive. This separates absence of a detected signal from failure to act correctly on an existing signal. Microsoft says it repaired the root cause and expanded detection for overly permissive or overprivileged SAS tokens. Those are company remediation claims rather than disclosed independent effectiveness tests. The source complements the external discoverer's account without making the two reports independent measurements of exposure volume. It provides no representative detection accuracy, verified eradication test or current-posture assessment.

## Methods and limits

Official operator investigation and remediation statement; no underlying logs, customer records, credentials, storage endpoints or independent audit inspected. No experiments or live access attempted. This reading checked the Summary and detection explanation, not every linked product recommendation.
