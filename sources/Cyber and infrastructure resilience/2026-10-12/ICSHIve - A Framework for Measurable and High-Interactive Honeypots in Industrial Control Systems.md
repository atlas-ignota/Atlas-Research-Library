---
type: source
kind: paper
title: "ICSHIve: A Framework for Measurable and High-Interactive Honeypots in Industrial Control Systems"
author: ["Zhang, Wenlu","Dong, Naipeng","Choi, Taejun","Koay, Abigail","Ko, Ryan K. L."]
issued: 2026-10
publisher: "IEEE Transactions on Industrial Informatics"
link: "http://dx.doi.org/10.1109/TII.2026.3694947"
doi: "10.1109/tii.2026.3694947"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ICSHIve: A Framework for Measurable and High-Interactive Honeypots in Industrial Control Systems

**Provenance.** Newer primary source found in ICS realism searches. Parallel reader read the [full manuscript](https://www.researchgate.net/publication/406157225_ICSHIve_A_Framework_for_Measurable_and_High-Interactive_Honeypots_in_Industrial_Control_Systems); root verified authors/date/license on the [UniSC repository](https://research.usc.edu.au/esploro/outputs/journalArticle/ICSHIve-A-Framework-for-Measurable-and/991245199702621). Locations are printed pages of the published version (vol. 22, no. 10, pp. 8742–8753); the manuscript page numbers used earlier equal its PDF pages 1–12. Bibliography verified with `bib` on 2026-10-12 (issue dated October 2026, published online 2026-06-05; CC BY 4.0; not retracted). On 2026-10-12 the full-text pass checked f1, f2, v1 and the Key numbers against the published PDF; both quotes match. Corrections: locations changed to printed pages (f1 p.8 → p. 8749; f2 p.10 → p. 8751; fifty samples p.9 → p. 8750; eight instances and GB totals → pp. 8750–8751; 26% given p. 8751); v1 now records the partial Siemens S300 honeypot (§VI-F); Summary expanded and Methods and limits extended. Full text: ICSHIve - A Framework for Measurable and High-Interactive Honeypots in Industrial Control Systems - Full text.

**Who is behind it.** Queensland/UniSC researchers; UQ Cyber Research Centre support. Creator-run framework evaluation.

## Facts

- Configuration tests report it "returns identical values as real lab PLCs" (§VI-B, p. 8749), for CompactLogix/Modicon implementations. As of 2026-06-05; original benchmark. ^f1
- AWS exposure "did not observe meaningful write-type ENIP requests" (§VI-D, p. 8751). Same date; original field observation. ^f2

## Views

- Authors advocate metrics-guided interactivity, learned process rules and noise sampling; claimed device independence rests on two full vendor implementations (Allen-Bradley, Schneider) plus a partial Siemens S300 honeypot that relies on Snap7 and was checked only by Nmap OS scans (§VI-F, p. 8751). ^v1

## Summary

The system derives rules from interventions on reference equipment, polynomial fits and sampled noise. Specified tools and 50-sample intervention comparisons assess realism.

The paper has two parts. First, it proposes fifteen interaction metrics for ICS honeypots in four groups: system configuration (vendor prefix, vendor ID, serial number, device type and product name), protocol behaviour (protocol and port coverage, session validation, handshake, function-code and error-code coverage), physical-process fidelity (variable coverage, value ranges, dynamic variables, system-specific rules) and extensibility. A honeypot counts as high-interaction if it covers every configuration and protocol-setup parameter plus at least one advanced set. With equal weights, a score of 0.44 separates the published honeypots that call themselves low- and high-interaction (§III-B, p. 8745). The authors scored those honeypots partly from publications and code, and say the values favour them.

Second, it describes ICSHIve, which builds a decoy from a reachable reference PLC. It has four parts: a configuration generator (identity fields and network fingerprint), a protocol simulator built from vendor documents and probing of the reference device, a physical-process simulator, and a data collector for network and host logs. The authors built decoys of an Allen-Bradley CompactLogix 5370-L3 and a Schneider Modicon M580 from their lab.

In lab tests, configuration scanners returned the same values for ICSHIve as for the real PLCs. Protocol tools got matching responses and errors. After interventions, 50-sample comparisons kept ICSHIve's process trajectories within the lab PLCs' error ranges. Checkpot gave ICSHIve its top score (tied with HoneyPLC), and Honeydet classed it as a real device. Eight Allen-Bradley instances per approach ran on AWS for a month. ICSHIve gathered 15.3 GB, against 8.9 GB for Conpot and 6.8 GB for HoneyPLC. But the traffic was mostly reconnaissance: only about 26% of ENIP/CIP requests were well formed, and no meaningful write requests appeared. The extensibility tests reused components for six PLC models, none flagged by Nmap, plus a partial Siemens decoy.

For defenders, the work gives a checklist for judging decoy fidelity. It also shows that process-trajectory realism can be engineered from a reference device. Its traffic results show the decoys were reached and probed; they do not show that capable adversaries were deceived.

**Library assessment:** this strengthens evidence that practical decoys can reproduce selected trajectories, including state transitions, rather than merely return plausible snapshots. It remains a finite test suite. Reference access, unsupported probes and unusual interventions matter for deployment cost and concealment. More captured bytes may indicate reach or scanner behavior; they cannot establish that capable attackers failed to recognize the system, especially when meaningful write activity was absent.

## Key numbers

- Fifty intervention samples (§VI-B, p. 8750; also §V-A, p. 8748).
- Eight instances/approach, one month; ICSHIve/Conpot/HoneyPLC: 15.3/8.9/6.8 GB (§VI-D, pp. 8750–8751; Fact f2).
- About 26% of ENIP/CIP traffic well formed (§VI-D, p. 8751; Fact f2).

## Methods and limits

Specified reconnaissance tools and lab references; HoneyJudge not tested. No blinded recognition, unseen-process validation or actor-provenance classifier. The Internet test ran one month on commercial cloud addresses and covered only the Allen-Bradley decoy, because the comparison honeypots lack Schneider support (§VI-D, pp. 8750–8751). Table I scores for other honeypots partly come from publications and code; the authors say this favours those honeypots (§III-B, p. 8744). The Siemens extension is partial (Snap7; §VI-F).
