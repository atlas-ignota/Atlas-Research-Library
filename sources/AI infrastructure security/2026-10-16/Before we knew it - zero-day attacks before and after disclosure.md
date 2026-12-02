---
type: "source"
kind: "paper"
title: "Before we knew it"
author: ["Bilge, Leyla","Dumitraş, Tudor"]
issued: "2012-10-16"
publisher: "Proceedings of the 2012 ACM conference on Computer and communications security"
link: "http://dx.doi.org/10.1145/2382196.2382284"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
doi: "10.1145/2382196.2382284"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
subtitle: "An Empirical Study of Zero-Day Attacks In The Real World"
read-edition-link: "https://people.cs.georgetown.edu/~clay/classes/spring2013/papers/Before_We_Knew_It_An_Empirical_Study_of_Zero-Day_Attacks_In_The_Real_World.pdf"
status: "unreviewed"
standing: "noncanonical"
---

# Before we knew it: An Empirical Study of Zero-Day Attacks In The Real World

**Provenance.** Read the proceedings-form author PDF, especially §§4–6, after following the vulnerability-disclosure literature. DOI helper verified the work; registry title omits the subtitle present on the document. Author-hosted CMU URL returned 403; Georgetown's course copy worked.

**Who is behind it.** Symantec Research Labs authors use their employer's WINE endpoint telemetry. This offers original field data but conditions observation on Symantec customers and signatures.

## Facts
- The study identified 18 pre-disclosure-exploited vulnerabilities, including 11 not previously recognized as zero-days, using binaries downloaded on "11 million real hosts" (Abstract; §5). As of October 2012; original 2008–2011 study. ^f1
- Post-disclosure attack observations increased "2–100,000 times" (§5.1, PDF p.9). Original comparison. Before-disclosure downloads and after-disclosure antivirus detections are different observation channels; this is not a clean causal treatment estimate. ^f2
- Binary presence denotes "attacks rather than successful infections" (§4.2, PDF p.6). Original measurement definition; no patch-deployment fraction. ^f3

## Views
- Bilge and Dumitraş argue that disclosures create substantial immediate risk, while acknowledging incentives for faster patching and the need to study net benefits (§6). No claim of randomized disclosure timing. ^v1

## Summary
The method links known exploit signatures to file hashes, then searches historical download records for those files before the associated vulnerability became public. This makes previously unrecognized pre-disclosure activity visible. Comparisons around disclosure suggest a sharp expansion of exploit reuse, but are retrospective and observational.

## Key numbers
- 18 vulnerabilities; 11 newly recognized zero-day histories; 11-million-host download panel; 2–100,000-fold post-disclosure increase (f1–f2).

## Methods and limits
Selection bias, signatures spanning CVEs, left-censoring and missed polymorphic/non-executable/web attacks constrain inference (§§4.2–4.3,5.2). Binary presence need not mean execution. Counts cannot identify how many exposed hosts were protected by an embargo. Full text not reproduced: first-page notice says redistribution "requires prior specific permission and/or a fee."
