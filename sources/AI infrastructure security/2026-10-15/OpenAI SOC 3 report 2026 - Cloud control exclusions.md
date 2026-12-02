---
type: source
kind: report
title: "OpenAI Group PBC SOC 3 Report for the OpenAI Products and Services Offered to Organizations, July 1, 2025 to June 30, 2026"
author: ["Schellman", "OpenAI Group PBC"]
issued: 2026-08-17
publisher: "OpenAI Trust Portal"
link: "https://trust.openai.com/api/statuspage/share/11408e0e-1e12-4db1-aaf8-408b12f4647a/public/download?itemUid=b2671060-5c66-4d9c-b70f-af4ab3dbd45a&fileId=c53a4cdb-0b7b-4eb9-9065-5f08d5edd83b&productId=default&fileEngagementSource=file_row"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Third-party evaluation and audit of frontier AI"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OpenAI SOC 3 report 2026: cloud control exclusions

**Provenance.** Public download found in OpenAI Trust Portal metadata by a delegated reader. Parent read the auditor's scope/opinion and management's relevant system/access/subservice descriptions. Portal metadata identifies Schellman as auditor; its name is not inferred from an address. No full text made: despite public download access, cover notice says "Unauthorized use, reproduction, or distribution" is prohibited and marks it confidential. Only brief scope excerpts and analytical notes retained.

**Who is behind it.** Independent service auditor's examination plus OpenAI management's assertion and system description. OpenAI selects its service commitments/system requirements and distributes the report. The auditor gives reasonable assurance over the specified scope and period, not an unlimited statement about all company assets.

## Facts

- Auditor opinion covers July 1, 2025–June 30, 2026 and says management's assertion is "fairly stated, in all material respects" (p.2; opinion dated August 17, 2026). Criteria concern security, availability, confidentiality and privacy. Original independent opinion over the specified assertion. ^f1
- Cloud/other subservice organizations' controls are excluded: the examination "did not include the services provided by the subservice organizations" (p.1). Original scope limitation, as of the report. ^f2
- Management's description includes model-serving/inference infrastructure (p.6), quarterly access review (p.8) and periodic restoration testing (p.10). The access cadence is "reviewed quarterly" (p.8). Original management description; these passages do not disclose weight-specific samples or auditor test outcomes. ^f3
- Expected cloud-provider controls include physical-media disposal/destruction, mapped to "CC6.5" (p.12), alongside physical security, access, backup and recovery. Azure/AWS/GCP services are explicitly outside this examination's scope. Original management description and scope declaration, as of the report. ^f4

## Views

- Library inference: this report is stronger than a badge because it states the opinion, system boundary and exclusions. Yet it cannot alone establish complete weight-copy reconciliation or retirement at the excluded cloud providers. The reviewed public report publishes no such test result for OpenAI's own scope either. ^v1

## Summary

The SOC 3 report contains an independent opinion on OpenAI's assertion about the effectiveness of controls supporting organizational products during a defined year. The system description includes model-serving functions, which is more informative than assuming all assurance is confined to a web interface.

Two distinctions matter. The management narrative describes recurring access reviews and recovery processes, but the public report does not provide a control-by-control record of tests, sample populations, exceptions or recovery attempts against retired weights. Secondly, hosting providers' actual controls are excluded from this examination. Physical media disposal is explicitly among the controls expected at those providers. Separate assurance evidence would be needed to assess their implementation and to connect it to specific model artifacts.

It neither proves that a complete weight inventory was tested nor establishes that no nonpublic auditor performed such work.

## Key numbers

- Examination period: July 1, 2025–June 30, 2026 (pp.1–2).
- Quarterly access review in management's description (p.8).
- No disclosed weight-copy count, reconciliation recall or destruction test rate.

## Methods and limits

Reasonable-assurance examination of a management assertion; inherited/cloud controls excluded. SOC 2 report remains access-restricted and was not read. This short note does not reproduce the report or claim to expose nonpublic test details.
