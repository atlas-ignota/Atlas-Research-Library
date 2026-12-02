---
type: source
kind: report
title: "Ramsay: A cyber-espionage toolkit tailored for air-gapped networks"
author: ["Sanmillan, Ignacio"]
issued: 2020-05-13
publisher: "ESET Research"
link: "https://www.welivesecurity.com/2020/05/13/ramsay-cyberespionage-toolkit-airgapped-networks/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Ramsay: A cyber-espionage toolkit tailored for air-gapped networks

**Provenance.** Read the original report and visually inspected Figure 1. Found through the assignment and ESET survey. Figure 1's version-2.b exploit label differs from the attack-vector prose; this note uses the explicit prose description and records that discrepancy.

**Who is behind it.** ESET malware researcher Ignacio Sanmillan analyzes a small set of samples and limited telemetry. Vendor incentives favor discovery publicity; the article repeatedly qualifies victim visibility and developmental status. Darkhotel association rests on code/artifact similarities.

## Facts

- The initial sample was found in "VirusTotal", uploaded from Japan (introduction). As of May 13, 2020; original discovery account, not a verified Japanese victim or dated first intrusion. ^f1
- Version 1 exploits "CVE-2017-0199"; attack-vector prose assigns version 2.b "CVE-2017-11882"; version 2.a uses a decoy 7-Zip installer (Attack vectors). As of May 2020; original sample analysis. Figure 1 instead labels 2.b with the first CVE. ^f2
- The spreader infects executables on "removable and network shared drives" (Client Execution of Infected Files). As of May 2020; original reverse engineering. User execution is required; infected media are a route, not evidence of the exact first crossing at a named victim. ^f3
- Collection embeds encrypted document archives in Word files; outward extraction needs an "external component" investigators had not retrieved (File collection and covert storage). As of May 2020; original limitation. Successful end-to-end exfiltration, amount and throughput were not demonstrated. ^f4
- File-carried control supports "three different commands": file execution, DLL loading and batch execution (Command execution). As of May 2020; original analysis. The toolkit lacks direct network C2; commands arrive in files on shares or media. ^f5

## Views

- Sanmillan infers ongoing development from test artifacts, changing capabilities and few visible victims; inaccessible isolated hosts are an alternative explanation. No numerical confidence is given. ^v1

## Summary

Ramsay supplies file collection, concealed storage and file-carried commands without direct internet C2. It is stronger evidence for toolkit design than for an established, fully observed air-gap theft campaign. The 2021 survey lists its operating period as unknown, with development assessed in 2019–2020 (§9.6). Discovery, sample development and real operational dwell should therefore remain separate.

## Key numbers

- Three documented versions in Figure 1; this is not a victim count or campaign duration.

## Methods and limits

- Reverse engineering and sparse telemetry; missing exfiltrator prevents an observed throughput or complete egress-chain claim.
