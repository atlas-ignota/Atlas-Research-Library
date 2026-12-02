---
type: "source"
kind: "paper"
title: "Bit2Watt: A Cyber-Physical Vulnerability Exploiting GPU Workloads Across Power and Computing Infrastructures"
author: ["Ji, Zhouhao", "Pan, Kaikai", "Xu, Wenyuan"]
issued: 2026-07-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.05993"
arxiv: "2607.05993"
accessed: "2026-10-14"
license: "CC BY 4.0"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Bit2Watt: A Cyber-Physical Vulnerability Exploiting GPU Workloads Across Power and Computing Infrastructures

**Provenance.** Read official arXiv v1 HTML, particularly §§3,4.2–4.3,5.1–5.4; a parallel reader supplied a short guide and the note writer checked the quoted passages. Required bib lookup returned HTTP 429; title/byline/date/license come from arXiv, and bibliography remains pending. The arXiv page says accepted by CHES 2026; no separate proceedings edition was read.

**Who is behind it.** Zhejiang University researchers Zhouhao Ji, Kaikai Pan and Wenyuan Xu; NSFC support acknowledged. Security vulnerability research, with an incentive to emphasize a novel cross-layer threat.

## Facts
- The threat model assumes a malicious GPU tenant with "no privileged access" (§3). As of v1; original assumption, not demonstrated production intrusion. ^f1
- The laboratory experiment used six GPUs in an "approximately 8 kW" mixed grid/PV testbed (§5.2). As of v1; original measured setup. ^f2
- UPS DC-bus ripple rose "from 0.45% to 2.82%" (§5.2.1). As of v1; original measured local effect, not grid-frequency excursion. ^f3
- Aggregate grid simulation assumes "identical modulation frequency and phase" (§5.1). As of v1; original worst-case assumption. ^f4
- Authors say "No attacks were performed on production systems" (§5.2). As of v1; original experimental boundary. ^f5

## Views
- Authors argue legitimate computation can perturb electrical equipment through workload-induced power variation, and propose cross-layer monitoring, buffering and power conditioning (§5.4). Production-scale preventive efficacy is not established. ^v1

## Summary
Measured GPU modulation and a small electrical testbed establish part of a workload-to-power pathway. The supply chain attenuates much high-frequency activity while reshaping some lower-frequency components. The headline 1,000-GPU distortion and transmission-scale cascade results instead come from synchronized simulations under particular DER-rich conditions. They are not observed multi-site grid incidents.

## Key numbers
- Simulated 1-MW system / 90% DER / 1,000 synchronized GPUs: 46.8% current THD and −0.27 damping ratio (§5.1). Experimental scale and ripple are in Facts.

## Methods and limits
- No production thousand-GPU synchronization demonstration. Extrapolation depends on electrical topology, controls and timing. THD is not the fraction of electrical energy wasted as heat. No demonstrated malicious grid blackout.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2607.05993\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Ji, Zhouhao","Pan, Kaikai","Xu, Wenyuan"]. Previous issued: "2026-07-07". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
