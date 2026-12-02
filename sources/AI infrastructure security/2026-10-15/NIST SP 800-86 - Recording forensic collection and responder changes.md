---
type: source
kind: report
title: "Guide to integrating forensic techniques into incident response"
author: ["Kent, Karen", "Chevalier, Suzanne", "Grance, Tim", "Dang, Hung"]
issued: 2006
publisher: "National Institute of Standards and Technology"
link: "http://dx.doi.org/10.6028/NIST.SP.800-86"
doi: "10.6028/nist.sp.800-86"
report-number: "NIST SP 800-86"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Guide to Integrating Forensic Techniques into Incident Response

**Provenance.** Original NIST PDF; read §§3.1–3.4, 5.2.1 and associated recommendations. DOI helper verified the work; author names expanded from the document's byline. Publication page dates it August 2006. Historical equipment examples are retained as history, not recommended current tooling.

**Who is behind it.** Kent and Grance at NIST; Chevalier and Dang at Booz Allen Hamilton. Government practical guidance from an IT incident-response perspective, explicitly not an exhaustive forensic investigation manual or legal advice.

## Facts

- The collection log records people, actions and time: "documenting the actions that they performed on the evidence and at what time" (§3.1.2, p.3-4). As of the 2006 guide; original recommended custody practice, not observed compliance. ^f1
- The guide calls for tool-specific collection records: "a detailed log should be kept of every step" (§3.1.2, p.3-4), enabling later repetition. It proposes an evidence custodian to document and label material and actions. Same date; original guidance. ^f2
- Live collection changes evidence: "Every action performed on the system" will almost certainly alter volatile OS data (§5.2.1, p.5-5). Same date; original technical guidance. It requires understanding each tool's effects, recording versions, hashes, exact commands, times and output (§5.2.1.1). ^f3
- Separately protected tools cannot ensure a truthful compromised kernel: "false data to be returned to user-level tools" (§5.2.1.1, p.5-5). Same date; original stated limit. ^f4
- External evidence sources include "logs of network activity for an Internet service provider" (§3.1.1, p.3-2). Same date; original guidance, with access/ownership constraints. ^f5

## Views

- NIST recommends comparing original/copy digests, examining copies, preserving originals, reconciling multiple data sources, and considering competing explanations (§§3.1.2–3.4). It treats containment choices as a tradeoff between operational risk and evidence preservation (§3.1.3), with no universal ordering or quantified confidence. ^v1

## Summary

This guide supplies concrete fields for checking what responders changed: identity and custody, the tool and version used, its integrity hash, command line, time, output and the expected disturbance to the live system. A reviewer needs both the acquired evidence and the acquisition history. Hash matching establishes equality of compared copies; it cannot retroactively prove a compromised source reported its state truthfully.

The guide also supports corroboration across custodians and sensors. Network records, system audit trails and independent external records can establish different links in a reconstruction. Their coverage, clocks and transformations need examination before correlation. NIST advises considering alternate explanations when records are incomplete, rather than turning an absence of observed activity into a definitive explanation.

It still needs an acquisition boundary and an explicit account of omitted systems and unobserved intervals.

## Key numbers

- Four forensic phases: collection, examination, analysis and reporting (§3, p.3-1); a process decomposition, not measured assurance.
- No reported rate of successful independent incident verification or post-containment escape detection.

## Methods and limits

Practice guidance rather than a field trial. Cloud, GPU and agent-specific capture require newer tooling; SHA-1 and obsolete operating-system examples should not be adopted uncritically. Live evidence is generally not perfectly repeatable, and collection may itself destroy or alter volatile data.
