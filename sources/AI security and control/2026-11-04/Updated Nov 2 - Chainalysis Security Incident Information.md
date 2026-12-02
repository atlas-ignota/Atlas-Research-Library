---
type: "source"
kind: "webpage"
title: "Updated Nov 4: Chainalysis Security Incident Information"
author: ["Chainalysis Team"]
issued: "2026-10-30"
publisher: "Chainalysis"
link: "https://www.chainalysis.com/blog/security-incident-october-30/"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Provider credential incidents and residual access"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Updated Nov 4: Chainalysis Security Incident Information

**Provenance.** Imported from dot escher 2026-11-04/Updated Nov 2 - Chainalysis Security Incident Information.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://www.chainalysis.com/blog/security-incident-october-30/). Read the November 4 live update, which supersedes earlier negative exposure findings. The historical title and November 2 availability statements are preserved only as earlier dated claims.

**Who is behind it.** Affected provider reporting its own investigation.

## Facts

- The source states "an “on-path attack” exposed a subset of customer passwords" (Wednesday November 4, 2026, 9:50 a.m. EST update). The operator confirms exposure, requires resets and locks accounts; it claims that vector was contained/remediated and has no evidence of improper account access. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "we have taken KYT (the user interface and API) offline" (Wednesday November 4, 2026, 10:30 a.m. EST update). Abnormal activity prompted KYT, address-screening and login shutdown; Reactor, Data Solutions and Chain Beta remained offline and password resets were temporarily unavailable. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2
- The source states "no evidence of unauthorized access to investigation content, authentication credentials, or session tokens." (Friday October 30, 2026 update). This was the earlier dated negative finding; the November 4 password-exposure confirmation supersedes it. The older wording remains visible in the article chronology. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f3

## Views

Codex importer assessment: They do not establish complete eradication, production restart validation or independent verification of attacker autonomy. ^v1

## Summary

The live article materially extends the draft's chronology. On October 30 Chainalysis reported no evidence of unauthorized access to authentication credentials. On November 2 it shut Reactor and Data Solutions while keeping compliance monitoring operating. The November 4 9:50 EST update confirms an on-path attack exposed some customer passwords and claims that vector was contained/remediated. At 10:30 EST, abnormal activity prompted KYT, address screening and login shutdown; earlier products remained offline, making password resets unavailable temporarily. These evolving operator findings replace a static no-credential-exposure reading. They do not establish complete eradication, production restart validation or independent verification of attacker autonomy.

## Methods and limits

Current primary article body read; no forensic logs or independent report. Earlier negative findings are preserved with their dates.

**Import corrections.** The current title is Updated Nov 4: Chainalysis Security Incident Information. Issued October 30; updated November 4. Preserve October 30's negative credential-access finding as an earlier dated assertion. November 4 supersedes both the earlier no-password-exposure account and November 2's continued KYT operation.
