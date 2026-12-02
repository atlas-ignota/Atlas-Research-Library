---
type: source
kind: report
title: "Complaint — Microsoft Corporation v. Does 1–10 Operating an Azure Abuse Network"
author: ["Microsoft Corporation"]
issued: 2024-12-19
publisher: "US District Court, Eastern District of Virginia"
link: "https://www.microsoft.com/en-us/corporate-responsibility/customer-security-trust/digital-crimes-unit/notice-of-pleadings/wp-content/uploads/2026/06/Fizzdog_2024.12.19_DE_001_Microsoft_Complaint.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Provider misuse investigations and access enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Complaint — Microsoft Corporation v. Does 1–10 Operating an Azure Abuse Network

**Provenance.** Original public complaint, Document1 in case1:24-cv-02323-MSN-WEF. Read the discovery and racketeering/activity paragraphs, not every legal theory. It was filed December 19, 2024 under seal and publicly unsealed January 10, 2025; the historical sealing header is not treated as a current restriction. Full text: Microsoft v Azure abuse network - original complaint (December 2024) - Full text.

**Who is behind it.** Microsoft as plaintiff, through counsel, alleges injuries to its systems/customers and seeks legal relief. Assertions reflect a self-interested litigant's evidence and belief. Later default judgments admit allegations against defaulting defendants; they do not create an independent technical audit.

## Facts

- Paragraph 68, p. 25: “In late July 2024, Microsoft discovered use of customer API Keys to generate prohibited content.” As of December 19, 2024; original plaintiff allegation. The initiating detector or outside lead is not identified. ^f1
- Paragraph 127, p. 36 describes operation “from at least July to September 2024” and says use would have continued beyond September but for credential invalidation/replacement. As of December 2024; original plaintiff account of month-level activity and technical intervention, not an exact ban date or cessation test. ^f2
- Paragraph 129, p. 37 gives communications from July 26 to at least September 17, 2024, including proxy-code changes. As of December 2024; original alleged communications window. This does not establish successful Azure inference continued through September 17. Source wording: “From July 26, 2024, to at least September 17, 2024” ^f3
- Paragraph 120, p. 35 alleges targeting of other AI providers. As of December 2024; original plaintiff allegation of broader activity, not proof of a migration caused by Microsoft's intervention. Source wording: “targeting and victimizing other AI service providers” ^f4

## Views

- Microsoft predicts attacks would resume if defendants acquired additional stolen credentials (paragraph 127). This is a continuing-risk assessment, not an observed post-ban return. ^v1

## Summary

This pleading supplies the most concrete early technical-enforcement chronology found in the Storm-2139 record: late-July discovery and a September boundary tied to invalidation and replacement of customers' credentials. It should be preserved at that precision. The record does not permit a calculated exact response delay, and the separate communications/proxy-update interval does not certify when the last abusive model request succeeded.

The case concerns an access-reselling network using stolen customer credentials. Revoking those credentials differs from terminating an attacker-owned customer identity. Other-provider activity is alleged, but no successful post-revocation inference trace is given for another model. The document is useful primary evidence of the plaintiff's investigative claims while remaining a pleading.

## Key numbers

- Late-July discovery; July–September activity; July 26–September 17 communications window (f1–f3).
- Ten Does is a defendant caption, not accounts or keys banned. No exact revocation count.

## Methods and limits

Plaintiff pleading supported by investigator declarations; no disclosed initial classifier/alert threshold, false-positive rate, account/key totals, exact intervention timestamps or verified durable cessation. The date precision must not be increased by inference.
