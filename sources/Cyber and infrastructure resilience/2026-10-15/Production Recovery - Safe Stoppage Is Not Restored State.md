---
type: source
kind: paper
title: "Real-World Experimental Evaluation of DDoS and DRDoS Attacks on Industrial IoT Communication in an Automated Cyber-Physical Production Line"
author: ["Horak, Tibor","Ruzarovsky, Roman","Zelník, Roman","Csekei, Martin","Šido, Ján"]
issued: "2026-02-25"
publisher: "Machines"
link: "http://dx.doi.org/10.3390/machines14030258"
doi: "10.3390/machines14030258"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://mdpi-res.com/d_attachment/machines/machines-14-00258/article_deploy/machines-14-00258.pdf"
imported-from: "inbox/dot escher 2026-10-15/Production Recovery - Safe Stoppage Is Not Restored State.md"
---

# Real-World Experimental Evaluation of DDoS and DRDoS Attacks on Industrial IoT Communication in an Automated Cyber-Physical Production Line

## Provenance

Candidate from dot escher 2026-10-15/Production Recovery - Safe Stoppage Is Not Restored State.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Official publisher-resources PDF byline/edition/license and §4.2 physical consequences (pp 26–29);ed 66 a 620 e 5 e 3 d 480.txt. MainMDPIHTML/XML routes returned non-article shells and browser 429. Reviewed edition: Machines 2026,14,258;published 25 February 2026;38 pages.

Read text: [primary edition](https://mdpi-res.com/d_attachment/machines/machines-14-00258/article_deploy/machines-14-00258.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

SlovakUniversityofTechnologyinBratislava. Slovak University of Technology researchers evaluate their own apparatus.

## Facts

- PLCcommunication failure enters reported fault-safe state. "fault-safe state" (§4.2,pp 26–27). As of 2026-02-25. Original study or issuing organization’s own account. Control program initially remainsRUN without deterministic peripheralI/O; reported state is not independent safety certification. ^f1

- Recovery requires manual control restoration and cannot resume originalWIPstate. "restore control manually" (§4.2,p 28). As of 2026-02-25. Original study or issuing organization’s own account. Includes restartingPLC;RFIDdata inconsistency prevents originalWIPstate, sometimes manually moving products/restarting production. ^f2

- No feedback detects physically skipped operation. "feedback mechanism" (§4.2,p 29). As of 2026-02-25. Original study or issuing organization’s own account. MESinstruction not physically executed, yet process continued; separate from a safe-stop endpoint. ^f3

## Views

- Analyst inference: separately require stopping, resumption,physical-state consistency and eradication endpoints. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Availability attacks on an educational production line interrupt peripheral control and identification. Controllers may stop in a reported safe state, but production cannot automatically recover its earlier work-in-progress state. Communication failures can also create mismatches between physical products and MESquality classifications. Stopping, restarting and correct restored production are separate endpoints.

## Key numbers

- No quantitative effect estimate was checked.

## Methods and limits

Hardware testbed experiments; this check focused on physical consequence narrative, not quantitative attack tables or firewall experiment. Do not retain statement that firewall maintains operational continuity as newly verified here; §5.3 not read this pass. No quantified recovery time or certified safety outcome verified. Experimental/artifact replication absent.
