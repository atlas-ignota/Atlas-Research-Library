---
type: "source"
kind: "webpage"
title: "2026 U.S. Water Utilities Attacks"
author: ["MITRE"]
issued: "2026-10-08"
publisher: "MITRE ATT&CK"
link: "https://attack.mitre.org/campaigns/C0066/"
accessed: "2026-11-04"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 2026 U.S. Water Utilities Attacks

**Provenance.** Imported from dot escher 2026-11-04/Water Utilities Attacks - MITRE Mapping and Primary Evidence Boundaries.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://attack.mitre.org/campaigns/C0066/). MITRE repeats [Michael Rothschild / Dragos, August 13](https://www.dragos.com/blog/water-utility-attacks-decade-of-gaps), [FBI, July 30](https://www.fbi.gov/investigate/cyber/alerts/2026/malicious-cyber-actors-targeting-water-and-wastewater-sector-internet--facing-programmable-logic-controllers-causing-operational-disruptions), [Tenable Research Special Operations, July 28](https://www.tenable.com/blog/coordinated-cyberattack-on-minnesota-water-utilities-what-you-need-to-know), and [Sai Molige / Forescout, August 5](https://www.forescout.com/blog/ot-security-analysis-exposed-devices-attacked-in-us-water-systems/). Names/dates/links were checked in MITRE’s references; those underlying works were not independently read.

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "attribution for the Minnesota intrusions specifically remains unconfirmed" (Campaign overview). Broader Iranian-affiliation reporting does not confirm Minnesota-specific attribution. Evidence: MITRE’s secondary campaign/technique mapping; the cited incident reporting was not independently verified. As of the cited edition, checked 2026-11-04. ^f1
- The source states "via malware over a wireless connection" (T0813 Denial of Control technique entry). MITRE repeats cited vendor accounts; this wording is a taxonomy synthesis, not new independent malware forensics. FBI-advisory comparison not rechecked by importer. Evidence: MITRE’s secondary campaign/technique mapping; the cited incident reporting was not independently verified. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Created and modified metadata should also be separated from the dates of underlying attacks. ^v1

## Summary

MITRE’s campaign entry organizes reported attacks on water-utility PLCs into ATT&CK techniques. Its overview preserves uncertainty about attribution of the Minnesota intrusions, while distinguishing suggestions about a wider activity pattern. A denial-of-control entry describes malware based on its cited reporting; the label itself is not a new forensic observation or independent corroboration. The page is useful as an index of mechanisms and underlying sources. Any comparison with the FBI/EPA advisory should return to that original, since differences in taxonomy wording do not alone establish a contradiction. Created and modified metadata should also be separated from the dates of underlying attacks.

## Methods and limits

Read original campaign overview, technique wording and metadata; no newly read FBI/EPA advisory or underlying vendor reports in this agent pass.

**Import corrections.** Decode publisher entity ATT&amp;CK to ATT&CK. Created date2026-10-08 differs modified2026-10-13; not incident date.
