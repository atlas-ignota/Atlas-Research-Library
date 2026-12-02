---
type: source
kind: testimony
title: "Affidavit in support of an application under Rule 41 for a warrant to search and seize: Snake malware network"
author: ["Forry, Taylor"]
issued: 2023-05-04
publisher: "United States District Court, Eastern District of New York"
link: "https://www.justice.gov/archives/opa/press-release/file/1582991/dl"
report-number: "23-MJ-0428 (CLP)"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-border electronic evidence and incident cooperation","Legal authorities to take down a rogue AI deployment","Botnet and malware takedowns","Court-authorized remote malware removal"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Snake MEDUSA warrant affidavit

**Provenance.** Sworn FBI affidavit hosted by DOJ; read territorial authority, operation timing, coordination and signature sections.

**Who is behind it.** FBI Special Agent Taylor Forry, a cyber investigator with a cybersecurity master's degree (paragraph7). Probable-cause application, not a final merits judgment or outcome audit.

## Facts

- Paragraph64 says: "The FBI does not seek approval here to deliver the commands described herein to computers located outside of the United States" (p.29). Original requested scope; as of May4,2023. ^f1
- Paragraph61 plans May8 coordinated action: FBI disables US implants while foreign authorities remediate their own territories (p.27). Exact timing anchor: "May 8, 2023". Original plan; as of May4. ^f2

## Views

- FBI argues synchronization limits adversary warning and remote action avoids insufficient specialist staffing (paragraphs62–63, pp.27–28); operational reasoning, no quantified confidence. ^v1

## Summary

The FBI affidavit requests permission to remotely access specified U.S. computers and disable Snake malware as one part of an internationally coordinated operation. The proposed technique uses the malware's existing command mechanisms to terminate the application and overwrite vital implant components, while intending to leave legitimate files and applications unaffected. Foreign authorities would simultaneously remediate compromised computers in their own territories. The filing expressly excludes commands to computers outside the United States from this requested authorization.

The FBI explains why coordinated remote action matters. There are too few suitably trained personnel to travel to all U.S. locations at once, while uncoordinated action could warn the sophisticated adversary, permit further victimization or give it time to harden the malware against the intervention. Requested delayed notice is intended to protect the operation. These are the government's prospective operational arguments and selected probable-cause evidence, rather than independently measured outcomes.

The case illustrates a global effect assembled from territorial operations and partner coordination. It does not show a domestic warrant compelling action in Russia or disabling every foreign implant. The interval from May4 swearing to planned May8 execution is four calendar days, after extensive investigation and tool development; it is not end-to-end international response latency. The affidavit also cannot establish completed execution, absence of every remaining foothold or durable eradication. Such conclusions would require the separate completion account and subsequent outcome evidence. The reproduced filing includes the affidavit and its two attachments.

## Key numbers

Four days, calculated from sworn date (p.33) and planned action date, [[#^f2]]; planned rather than measured execution.

## Methods and limits

Affidavit states selected probable-cause evidence and prospective technical effects. The completion release is a separate work; no full eradication claim is inferred.

## Reading addition — 2026-10-16, codex-1, gpt-6

**Provenance.** Re-read original technical/target/notice passages in the library's preserved full text, ¶¶21–22,51–60,68–75 and Attachment A. No new source note for the same affidavit.

### Facts

- **Known target machines.** Eight numbered Subject Computers appear in ¶56/Attachment A. Footnote 3 explains that two "connect to the Internet through multiple IP addresses" (p.24); ¶60 counts 19 addresses (p.27). These are eight identified physical targets, not 19 machines. Original May 4, 2023 targeting evidence. ^c1-20261016-f1
- **Infection confirmation precedes removal.** PERSEUS elicits responses unique to custom Snake protocols (¶¶51–56, pp.22–25), establishing implant presence at probe time. Exact anchor: "confirm that the Snake implants" (¶56). This is not a post-delete rescan. Original May 4, 2023 procedure. ^c1-20261016-f2
- **Safety evidence.** FBI "has extensively tested this technique" and found a remediated host continues normal function (¶59, p.26). The custom encrypted commands terminate Snake and overwrite vital components (¶58); non-Snake computers cannot interpret them. No sample matrix, independent assessment or per-target postoperation integrity/health results published here. Original May 4, 2023 assertion. ^c1-20261016-f3
- **Notice request.** ¶72 asks for delay until June 3 or earlier once unnecessary; ¶75 uses known/Whois contacts, provider/ISP fallback, warrant+receipt and FBI/DOJ public notice (pp.31–33). Exact deadline anchor: "June 3, 2023". Original May 4, 2023 request, not delivered-owner receipt or a completed return. ^c1-20261016-f4
- **Reaccess risk.** Keylogger-stolen credentials can restore access even after remediation (¶22, p.10). Exact anchor: "account authentication credentials". Original FBI threat description, May 4, 2023; not evidence of a MEDUSA-caused side effect. ^c1-20261016-f5

### Views and limits

[[Snake MEDUSA completion announcement (DOJ 2023)]] claims disabling but supplies no exact machine-level completion numerator. Do not infer 8/8 confirmed clean or a global cleaned share from eight authorized targets. No public target-by-target execution/notice return or independent production health audit found in the searched sources. ^c1-20261016-v1
