---
type: source
kind: standard
title: "Best Practices for Computer Forensic Acquisitions"
author: ["Scientific Working Group on Digital Evidence"]
issued: 2025-08-05
publisher: "SWGDE"
link: "https://www.swgde.org/documents/published-complete-listing/17-f-002-2-1/"
report-number: "17-F-002-2.1"
accessed: 2026-10-12
license: "Redistribution permitted with retained SWGDE disclaimer and stated version; see source conditions"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes","Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Best Practices for Computer Forensic Acquisitions

**Provenance.** Read approved version 2.1, §§7.3, 10 and history; [PDF](https://swgde.org/wp-content/uploads/2025/09/2025-08-05-Best-Practices-for-Computer-Forensic-Acquisitions-17-F-002-2.1.pdf) confirms its plural title and August 5 header date (history: August 3). It incorporates Capture of Live Systems. Conversion must retain redistribution conditions. SWGDE's Redistribution Policy permits redistribution of whole documents or parts "provided that" the cover page with the Disclaimer Regarding Use is retained, SWGDE's name is not used to endorse products, and any quote states the version and draft status; the full text keeps the cover page and states version 2.1 (approved, not draft). On 2026-10-12 the full-text pass checked f1–f4 and v1 against the PDF: all quotes match (page numbers added: f1 p.5, f2–f3 p.6, f4 p.12; v1 narrowed to §7.3.1, pp.5–6); one correction in Methods and limits, where "§3 explicitly limits applicability to complex live acquisition and incident response" reversed the text, which says the practices "may not apply" in those scenarios. Full text: Best Practices for Computer Forensic Acquisition - SWGDE 2.1 - Full text.

**Who is behind it.** Digital-evidence specialists using a consensus process; no warranty or GPU-specific validation.

## Facts

- Live access can alter timestamps: "System and file dates and times may change" (§7.3.1, p.5). Version 2.1, August 2025; original guidance. ^f1
- Collection can destabilize execution: "Processes may conflict and create system instability" (§7.3.1, p.6). Same edition; original guidance. ^f2
- RAM capture can be inconsistent: "Live acquisition may be susceptible to smear" (§7.3.1, p.6; explained in §7.3.2, p.6). Same edition; original guidance. ^f3
- Version 2.1 is a "Formatting update"; substantive version 2.0 approval was July 12, 2023 (§13, p.12). August 2025 edition; original revision history. ^f4

## Views

- SWGDE recommends trusted acquisition binaries, documented actions and a situation-dependent collection order; unstable RAM collection may come last (§7.3.1, pp.5–6). Confidence unstated. ^v1

## Summary

Live collection preserves otherwise inaccessible data while changing its source. Collection effects therefore matter to interpretation.

The document is SWGDE's short (12-page) consensus guide to acquiring data from computers and their storage media. Its organising principle is to change the source as little as possible, usually through hardware or software write-blocking. Where change cannot be avoided, the examiner must record the process in enough detail to account for the artifacts the acquisition itself creates, and should keep the process auditable and repeatable. It covers preparation (legal authority, tool validation, destination media, raw or widely used container formats), field conditions, encryption, hardware quirks such as soldered storage and TPM binding, triage, and the main acquisition types: physical, logical, live, forensic boot media, targeted collection and cloning. It ends with verification by hashing, documentation and chain-of-custody fields, and preservation of a working copy.

SWGDE accepts that a running system may be the only chance to get data from an encrypted machine, and lists what can be taken: storage, volatile system state, system memory, application memory, open files and keys. It also names the costs. Timestamps can change, processes can conflict and destabilise the system, and memory captures can "smear" because the system keeps writing while the copy is taken. It gives a default order of volatility (processes, network connections, RAM, settings, keys, application artifacts, storage), says the order may change with the system, and notes that RAM collection may need to go last where it causes instability. Targeted collection is endorsed but bounded by scope, time, technical limits and legal factors. The guide does not quantify any of these effects.

## Key numbers

- Edition and substantive-approval dates: see ^f4. Version 2.1 footer date August 5, 2025 (pp.1–11); history entry 8/3/2025 (§13, p.12); version 2.0 approved 7/12/2023 (§13, p.12).
- Seven-item default order of volatility, with RAM third (§7.3.1, p.6).
- Twelve numbered pages plus two cover pages; ten history entries from 8/24/2017 to 8/3/2025 (§13, p.12).

## Methods and limits

Practice guidance, not a perturbation bound; §3 states that "These best practices may not apply in incident response or complex live acquisition scenarios or the acquisition of complex disk arrays or hybrid storage devices," and that examiners may deviate if they document why. Consensus document with no warranty, no empirical testing and no product-specific advice; it does not cover GPUs, accelerators or cloud tenancy specifically.
