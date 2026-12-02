---
type: "source"
kind: "report"
title: "Affidavit in Support of an Application for a Ninth Search and Seizure Warrant: In the Matter of the Search and Seizure of Computers in the United States Infected with PlugX Malware"
author: ["Federal Bureau of Investigation"]
issued: "2024-12"
publisher: "U.S. Department of Justice"
link: "https://www.justice.gov/archives/opa/media/1384136/dl"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Court-authorized remote malware removal","Legal authorities to take down a rogue AI deployment"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Affidavit in Support of an Application for a Ninth Search and Seizure Warrant: In the Matter of the Search and Seizure of Computers in the United States Infected with PlugX Malware

## Provenance

Imported from `dot escher 2026-10-15/PlugX Ninth-Warrant Affidavit - Scoped Remediation and Completion Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

FBI Philadelphia investigator seeking authorization; institutional incentive to establish probable cause and justify intervention.

## Facts

- The application requests fourteen more days targeting U.S. computers infected with one variant; it “does not seek authorization to collect content information” (¶¶23–24, Attachment A). As of 2024-12; original source statement. ^c2imp20261015-90-f1

- The FBI says testing found remediation did not affect “any legitimate functions or files”; no test denominator is supplied (¶18). As of 2024-12; original source statement. ^c2imp20261015-90-f2

## Views

The affiant argues for continued intervention, not complete eradication (¶¶5,32). Weight as execution-scope evidence, not an independent endpoint audit. ^c2imp20261015-90-v1

## Summary

The affidavit describes a proposed remote-remediation action limited to computers infected with a particular PlugX variant. It states restrictions on content collection and reports FBI testing of the deletion behavior. This supports a scoped legal and technical mechanism, while leaving the test denominator and the eventual affected-host outcome unstated. An application for authority and a claimed test result are different from an independently verified completed takedown.

## Key numbers

- The application requests fourteen more days targeting U.S. computers infected with one variant; it “does not seek authorization to collect content information” (¶¶23–24, Attachment A). As of 2024-12; original source statement.

- The FBI says testing found remediation did not affect “any legitimate functions or files”; no test denominator is supplied (¶18). As of 2024-12; original source statement.

## Methods and limits

Daily counts track contacting targets sent commands, not independently verified cleanup. IP addresses are not stable device denominators. Stop and persistence-removal expectations differ from observed fleet outcomes (¶17). Full extracted text and attachments read; signatures not visually verified, docket returns and endpoint telemetry not examined.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://www.justice.gov/archives/opa/media/1384136/dl

## Reading addition — 2026-10-16, codex-1, gpt-6

**Provenance.** Re-read the actual twelve-page DOJ-hosted affidavit and Attachments A–B this session, especially ¶¶13,17–20,24–32. Original filing is an application, not a completed return. Affiant identity redacted.

### Facts

- **Historical IPs, not known unique machines.** Paragraph 13 says "at least 45,000 IP addresses in the United States" contacted the hard-coded C2 since September 2023. The agent assesses many or all contacts reflect infections. This is not a matched operation-day host denominator. Original FBI telemetry/assessment, December 2024. ^c1-20261016-f1
- **What was counted.** Paragraph 32 explicitly counts targets that "communicated with the C2 server and were sent the command to self-delete"; by December 17 commands had gone to thousands of unique IPs, and the agent still expected numerous infected US computers. Original FBI progress account, December 2024. It does not define positive completion acknowledgements. ^c1-20261016-f2
- **Testing boundary.** Paragraph 18 says the command "does not affect any legitimate functions or files" and transmits no content. This is operator testing; ¶¶17,20 describe native deletion and targeting through requesting IP information. No published host sample matrix, independent post-delete scan, service-health check or attestation. Original assertion/procedure, December 2024. ^c1-20261016-f3
- **Notice requested.** Paragraph 25 seeks delayed service until January 11, 2025. Paragraph 30 says notice "asks the ISP to provide notice to those customers", with warrant and receipt attached, plus FBI/DOJ web notices. Original requested procedure, December 2024; not evidence of delivered-owner receipts or completed court compliance. ^c1-20261016-f4

### Views and comparison

Do not calculate 4,258/45,000 as a machine-cleanup rate: the [[PlugX US removal outcome announcement (DOJ 2025)|later DOJ release]] reports computers and networks, while ¶13 counts historical public IPs and ¶32 describes dispatch accounting. [[PlugX disinfection campaign feedbacks (Sekoia 2024)]] also records dispatch/IPs; [[Unplugging PlugX - sinkholing and remote disinfection limits]] explains absent unique IDs and residual USB infections. These are different scopes and dates, not a matched numerator and denominator. ^c1-20261016-v1

### Summary of this reading

The ninth application documents an extended rather than a single-shot intervention. The FBI works with the French agency controlling the fixed C2 address and selects US-based computers when they contact it. A native command removes the variant's files and startup keys, stops its application and uses a temporary script to remove the remaining component and itself. The FBI says testing established that legitimate files and functions were unaffected and no content was transmitted.

The filing is unusually helpful about what the operational counter actually measures: daily contacts that were sent the self-delete command. It describes thousands of unique public IPs receiving commands by December 17 and justifies another warrant because further infected computers remain. It does not describe a return message establishing completed deletion or a post-restart health check. The earlier 45,000 US addresses are historical contacts, not an equivalent host population against which to divide the final reported removal total.

The notice plan routes warrants and receipts through providers and public announcements after a requested delay. That establishes a distribution procedure, not proof that each owner received the notice or completed recovery. This work is therefore strong on supported variant, intended side effects, legal scope and dispatch accounting, while leaving the requested matched clean-host fraction, independently checked functional preservation and downstream notice outcomes unresolved. The companion Sekoia work explains additional removable-media reservoirs; those limits should remain separate from this affidavit's own measured progress.

