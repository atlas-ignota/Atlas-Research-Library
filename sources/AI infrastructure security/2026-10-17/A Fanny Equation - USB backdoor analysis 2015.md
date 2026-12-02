---
type: source
kind: report
title: "A Fanny Equation: “I am your father, Stuxnet”"
author: ["Kaspersky Global Research and Analysis Team"]
issued: 2015-02-17
publisher: "Kaspersky Securelist"
link: "https://securelist.com/a-fanny-equation-i-am-your-father-stuxnet/68787/"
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

# A Fanny Equation: “I am your father, Stuxnet”

**Provenance.** Read the original malware analysis and sinkhole account, found through ESET's survey. Downloaded article is valid; comments and current recommendation widgets excluded.

**Who is behind it.** Kaspersky's GReAT combines reverse engineering, archived samples and its own sinkhole telemetry. Commercial security vendor; proposed links to Stuxnet targets are explicitly speculative, without victim-side operational records.

## Facts

- The worm was present in Kaspersky's "December 2008" collection (What’s so Fanny?). As of February 2015; original sample record, stronger than its untrusted July 2008 compilation timestamp. ^f1
- Its significance emerged "during our 2014 research" when a detector for Equation's exploitation library matched the older worm (introduction). As of February 2015; original rediscovery account, distinct from first possession. ^f2
- The LNK exploit executes from USB "even if Autorun has been disabled" (The Fanny Malware); privilege escalation uses the flaw patched in MS09-025. As of February 2015; original reverse engineering. The first delivery to a particular isolated victim is not established. ^f3
- The USB backdoor reserves "approximately 1Mb" in hidden FAT storage (USB Backdoor). As of February 2015; original analysis. Preserve the source's ambiguous unit spelling: this is storage capacity, not demonstrated stolen bytes or a transfer rate. It ferries reconnaissance, file-copy requests and additional components between isolated and connected infected hosts. ^f4
- The sinkhole saw "11,200 unique IPs" over "five months" (Sinkholing and victim statistics). As of February 2015; original telemetry, neither unique isolated machines nor proof of continuous targeted operations since 2008. ^f5

## Views

- GReAT interprets the USB command channel as professional espionage infrastructure; any use to prepare Stuxnet targets remains a hypothesis (Conclusion). ^v1

## Summary

Fanny is a bidirectional store-and-carry bridge: infected media execute code, retain system information and convey commands across disconnection. An internet-connected infected host supplies the remote endpoint. The report explains hidden storage and persistence, but provides no timed round trip, numeric egress throughput, confirmed target-side stolen volume or eradication date. Infections still reaching the sinkhole are distinct from an actively staffed campaign.

## Key numbers

- Approximately 1Mb hidden storage; over 11,200 connecting IPs in five months (sections above).

## Methods and limits

- Sample analysis and sinkhole observations establish capability and persistence; target identity and operator intent remain uncertain.
