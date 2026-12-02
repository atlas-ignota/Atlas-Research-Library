---
type: source
kind: post
title: "“Black October” for AI Developer Platforms"
author: ["Read, Benjamin", "McCarthy, Rami"]
issued: 2026-10-30
publisher: "Wiz"
link: "https://www.wiz.io/blog/black-october-for-ai-developer-platforms"
accessed: 2026-11-04
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises", "Stolen compute and exposed AI inference servers"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# “Black October” for AI Developer Platforms

**Provenance.** Wiz Research investigation, imported from the November 3 dot folder. Codex read the original article text and checked the draft's timing and two bulk-usage cases on November 4; the live edition includes November 2–3 updates. No underlying customer logs, images or customer-only advisories inspected.

**Who is behind it.** Benjamin Read and Rami McCarthy write for cloud-security vendor Wiz, which has a commercial interest in cloud-threat detection. Wiz describes its own downstream telemetry; it does not identify the two affected enterprise customers. Its summaries of other companies' breaches repeat those companies' accounts.

## Facts

- Wiz reports that the first unauthorized activity on both examined keys occurred "within 30 minutes of the reported credential access" (Impact and Follow-on activity). It describes a failed model request followed by a successful fallback. As of October 30, with November updates; original Wiz downstream-telemetry account, conditional on the vendor's reported initial-access time. ^f1
- For Case A, Wiz says "approximately 800k Bedrock calls" occurred over thirty hours, with about 90% succeeding; for Case B it reports "approximately 1.7 million Bedrock calls" over thirteen hours, with more than one million succeeding (Case A / The Flood; Case B / The Flood). Each interval ends with the statement "after which the key was remediated". As of October 30; original Wiz account, without a specified remediation mechanism or post-remediation observation window. ^f2

## Views

- Wiz interprets synchronized low-volume follow-on calls as an ongoing job checking whether the keys remained valid. It connects downstream key abuse to resale infrastructure, but explicitly cannot establish whether those resellers performed the initial compromise or the bulk abuse (Impact and Follow-on activity; What we see from these Attackers). This is the vendor's inference from telemetry and infrastructure associations. ^v1
