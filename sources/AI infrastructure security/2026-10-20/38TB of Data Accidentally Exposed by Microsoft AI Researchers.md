---
type: "source"
kind: "post"
title: "38TB of data accidentally exposed by Microsoft AI researchers"
author: ["Ben-Sasson, Hillai","Greenberg, Ronny"]
issued: "2023-09-18"
publisher: "Wiz Research"
link: "https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers"
original: "https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 38TB of data accidentally exposed by Microsoft AI researchers

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/38TB of Data Accidentally Exposed by Microsoft AI Researchers.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers); this is a source reading, without experimental replication.

## Who is behind it

Wiz Research is a cloud-security vendor team reporting its own discovery. The authors have first-hand investigation knowledge and commercial incentives to demonstrate their detection expertise. Microsoft corroboration is a separate operator account.

## Facts

- Wiz reports exposure of 38 terabytes of additional storage data, including two workstation backups and over 30,000 internal Teams messages. Accessible volume, not demonstrated hostile exfiltration. Exact excerpt: "38TB of additional data" (Introduction and Microsoft findings). As of 2023-09-18 report; June 2023 discovery. Original security-research discovery report. ^f1
- Microsoft invalidated the exposed SAS token on June 24, 2023. Exact excerpt: "Jun. 24, 2023" (Timeline, token invalidation). As of 2023-06-24 event; disclosure 2023-09-18. Wiz disclosure timeline; Microsoft corroboration is a separate work. ^f2
- Wiz found and reported the issue to MSRC on June 22, 2023. Exact excerpt: "Jun. 22, 2023" (Timeline, notification to MSRC). As of 2023-06-22 event; disclosure 2023-09-18. Original discoverer report. ^f3
- The SAS token/link was replaced on GitHub on July 7, 2023. Exact excerpt: "Jul. 7, 2023" (Timeline, GitHub replacement). As of 2023-07-07 event; disclosure 2023-09-18. Original discoverer timeline. ^f4

## Views

- Wiz recommends tighter authorization scope and token governance; vendor security-product interests. Microsoft says an earlier detection was incorrectly marked false positive and asserts repair, but no independent retest is supplied. ^v1

## Summary

Wiz reports discovering an overly permissive storage-sharing link in Microsoft’s AI research repository. The link exposed 38 TB beyond intended open-source artifacts, including backups of two workstations and internal Teams messages. Wiz also reports modification privileges; this establishes possible access, not malicious model replacement or download. The timeline separates notification on June 22, 2023, token invalidation June 24 and replacement of the GitHub link July 7. Microsoft’s response corroborates notification and revocation and says an earlier scanner finding was incorrectly dismissed as a false positive. The case concerns authorization scope and alert disposition as well as detection. Neither account supplies an independent remediation retest or an effectiveness denominator.

## Methods and limits

Wiz body and timeline; Microsoft Summary and Improving detections; original bylines/dates verified.

No live repository/storage endpoint, credential, private record or incident logs inspected. All fulltext figure content is captions only.

## Import checks and corrections

- Use bib: page. Generic localized HTML license strings do not establish that this article is CC licensed.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers
