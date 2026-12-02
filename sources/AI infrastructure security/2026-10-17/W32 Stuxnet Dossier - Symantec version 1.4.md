---
type: source
kind: report
title: "W32.Stuxnet Dossier — Version 1.4 (February 2011)"
author: ["Falliere, Nicolas","O Murchu, Liam","Chien, Eric"]
issued: 2011-02-11
publisher: "Symantec Security Response"
link: "https://docs.broadcom.com/doc/security-response-w32-stuxnet-dossier-11-en"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# W32.Stuxnet Dossier — Version 1.4 (February 2011)

**Provenance.** A parallel reader examined the full v1.4 report from the [National Security Archive mirror](https://nsarchive2.gwu.edu/NSAEBB/NSAEBB424/docs/Cyber-044.pdf); parent checked the edition/byline and selected passages. Revision history dates v1.4 February 11, 2011 (p.68). Distinct from the existing Langner 2013 work. Valid PDF cached; no general republication license established.

**Who is behind it.** Symantec malware analysts combine reverse engineering, infection histories and C2 monitoring. Commercial security vendor with strong technical access, but no direct Natanz operator forensics disclosed.

## Facts

- The worm "Self-replicates through removable drives" (p.2); detailed paths include LNK execution, LAN exploits/shares and infected Step 7 projects (pp.25–35). As of February 2011; original reverse engineering, not proof of Natanz's actual first entry. ^f1
- Its imagined contractor/insider introduction is "only speculation" (p.3). As of February 2011; the report's explicit boundary on the attack scenario. ^f2
- The oldest sample known to this edition was "June, 2009"; its timeline records discovery on "June 17, 2010" (p.4). As of February 2011; sample dating is Symantec analysis, first discovery repeats Virusblokada's account, not separately verified here. ^f3
- C2 monitoring began "July 20, 2010" and exposed metadata including "internal and external IP address" (p.5). As of February 2011; original connected-host telemetry, excluding isolated machines unable to contact C2. ^f4

## Views

- Symantec concludes Stuxnet was designed for targeted industrial sabotage. This is a technically grounded assessment of code and configuration, not a direct measurement of every centrifuge effect or stolen file. ^v1

## Summary

The dossier establishes several mechanisms capable of crossing organizational and network boundaries, including portable projects and automatically executing removable-media exploits. HTTP C2 sends host metadata and can retrieve code (pp.21–22); the authors did not observe additional attacker-sent executables during their monitoring. It supplies no measured Natanz egress amount, bitrate, distance or eradication date. Its 2009 earliest-sample date was superseded by the separate 2013 analysis of Stuxnet 0.5; it is not the beginning of all Stuxnet activity.

## Key numbers

- June 2009 earliest sample in this edition; June 17, 2010 discovery record; July 20, 2010 monitoring start (pp.4–5).

## Methods and limits

- Reverse engineering and selected internet-visible telemetry. A viable propagation route and reconstructed infection histories do not establish the exact Natanz introduction.
