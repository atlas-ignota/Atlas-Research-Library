---
type: "source"
kind: "report"
title: "Justice Department Announces Court-Authorized Disruption of Snake Malware Network Controlled by Russia’s Federal Security Service"
author: ["United States Department of Justice"]
issued: "2023-05-09"
publisher: "U.S. Department of Justice"
link: "https://www.justice.gov/archives/opa/pr/justice-department-announces-court-authorized-disruption-snake-malware-network-controlled"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Justice Department Announces Court-Authorized Disruption of Snake Malware Network Controlled by Russia’s Federal Security Service

**Provenance.** Original May 9 release 23-530; read OPA and [EDNY version](https://www.justice.gov/usao-edny/pr/justice-department-announces-court-authorized-disruption-snake-malware-network). Empty helper text rejected.

**Who is behind it.** DOJ/FBI evaluating their own operation; no independent endpoint audit.

## Facts

- DOJ says MEDUSA "disabled Turla’s Snake malware" by self-overwrite via PERSEUS (operation paragraph). Original May 9, 2023 completion claim; no exact cleaned numerator or matched global denominator. ^f1
- OPA says FBI "has provided notice" to all remotely accessed owners; EDNY says "is providing notice" (notice paragraphs). Original same-day wording difference, not owner acknowledgement evidence. ^f2
- Additional tools, vulnerabilities and stolen credentials remained owner recovery concerns (final technical paragraphs). Exact scope anchor: "did not patch any vulnerabilities". Original May 9, 2023 limitation. ^f3

## Views

- DOJ recommends local investigation/patching because keylogger-stolen credentials can enable reaccess. ^v1
