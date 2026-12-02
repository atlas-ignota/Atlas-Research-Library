---
type: source
kind: report
title: "Stuxnet 0.5: The Missing Link"
author: ["McDonald, Geoff","O Murchu, Liam","Doherty, Stephen","Chien, Eric"]
issued: 2013
publisher: "Symantec Security Response"
link: "https://nsarchive2.gwu.edu/NSAEBB/NSAEBB424/docs/Cyber-088.pdf"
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

# Stuxnet 0.5: The Missing Link

**Provenance.** Parallel reader examined the recovered-version report, including chronology and conclusion; parent checked cover and overview. Found by following the Dossier's incomplete chronology. Separate work from Langner's 2013 account. PDF supplies year; no identifier found.

**Who is behind it.** Symantec's malware researchers reconstruct an older variant from samples and industrial configuration. Commercial vendor; no public victim-side incident record demonstrating actual sabotage success.

## Facts

- Version 0.5 "only spread through infected Step 7 projects" (p.1). As of 2013; original reverse engineering. Project transport could use media, sharing or email (p.3); an observed final Natanz entry route is not supplied. ^f1
- A public malware-scanner submission puts it in existence in "November 2007" (p.2). As of 2013; original archival evidence. Domain registration in 2005 supports a development hypothesis rather than proven 2005 operation. ^f2
- Programmed C2 contact ended "January 11" in 2009, while propagation ended "July 4, 2009" (p.2). As of 2013; original code deadlines, not verified cleanup or end of autonomous PLC activity. ^f3
- The target network was "likely isolated from the Internet" (p.5); actual attack success "remains unclear" (p.12). As of 2013; reconstruction and explicit uncertainty, not direct operational observation. ^f4

## Views

- The authors infer that switching from valve manipulation in 0.5 to centrifuge-speed attacks in later versions may reflect incomplete fulfillment of the earlier goals. Confidence is qualitative (Overview/Conclusion). ^v1

## Summary

Recovering Stuxnet 0.5 moves the documented history earlier than the Dossier's 2009 sample and shows a different propagation architecture. Infected engineering projects and autonomous PLC effects did not require continuous internet control. The report's key temporal evidence concerns sample existence and programmed expiry, rather than uninterrupted time on a named machine. No measured exfiltration volume or rate is published. Reconstructed labels and device layouts support Natanz targeting but do not by themselves prove the delivery mechanism or number of damaged centrifuges.

## Key numbers

- November 2007 sample evidence; January 11, 2009 C2 cutoff; July 4, 2009 spreading cutoff (p.2).

## Methods and limits

- Retrospective sample analysis and industrial-system reconstruction; observed dates and encoded dates have different meanings.
