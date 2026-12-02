---
type: source
kind: report
title: "GDM AI Control Roadmap"
author: ["Phuong, Mary","Jenner, Erik","Simon, Laurent","Ho, Lewis","Shah, Rohin","Farquhar, Sebastian","Coull, Scott"]
issued: 2026-06-22
publisher: "Google DeepMind"
link: "https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/securing-the-future-of-ai-agents/gdm-ai-control-roadmap.pdf"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internal deployment controls at AI developers","Rogue AI incident response planning","Revoking and stopping AI agent workloads","AI control protocols and their limits","Detection to verified stop in AI agent incidents","Monitoring and intervention for internal AI agents","Steganographic collusion among AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GDM AI Control Roadmap

**Provenance.** Version 0.1 of DeepMind's internal-control roadmap, found through provider-monitoring searches. Read Table 15 and §§3.3–3.5 assurance/shutdown passages. The PDF cover date is June 22, although the companion blog is June 18. Full text of all 36 pages, made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: GDM AI Control Roadmap - Full text. The only notice is "© 2026 Google DeepMind. All rights reserved" (p. 1). No "Confidential" label appears in the extracted text; labels drawn only inside images could not be checked.

**Who is behind it.** DeepMind control/safety/security researchers, proposing safeguards for their own lab. Targets and assurance arguments are self-assessments.

## Facts

- R2 specifies "Coverage >99%" for asynchronous monitoring and synchronous response, and "Time-to-response: <24h" for asynchronous investigation (Table 15, printed p.21). June 2026; proposed requirements, not achieved results. ^f1
- R3 adds recursive job shutdown, a running-instance inventory and "Regular simulated shutdown; model swaps of varying radius" (same table). June 2026; proposed capabilities. ^f2
- R3's speculative target is "Time-to-shutdown of rogue deployments <24h" (same table). June 2026; target, not a verified maximum or detector threshold. ^f3

- R1 scales monitoring from representative sampling toward approximately 99%, and investigation "from 1 week" toward 24 hours or less (Table 15, p.21). June 2026; proposed progression. ^f4
- Interactive R2 stress-testing aims for "The access controls and response system" to "in combination block >99% of the highest-severity attacks" (§3.5.2, p.28). The R2 coverage target there is ">99% of internal agentic traffic that meets the R2 capability threshold". June 2026; assurance targets, not measured rates. ^f5

## Views

- DeepMind proposes unannounced exercises in which "An internal security red team" tries to "stand up an unmonitored agent with internal access comparable to legitimate agents that evades detection and shutdown for a sustained period of time, e.g. 24 hours", testing inventory/detection and shutdown of descendants (§3.5.3, p.30). It expresses substantial uncertainty about sufficient R3 assurance. ^v1

## Summary

The roadmap separates detection-evasion capability from attack-execution capability. R1 permits delayed investigation and gradually increases coverage; R2 adds real-time intervention and access restrictions; R3 adds stronger supply-chain and shutdown controls. The assurance discussion distinguishes coverage, recall and time from alert to investigation.

**Library interpretation.** This is a substantially more concrete response design than a general call for a playbook. It provides both measurable aspirations and a proposed operational exercise. The key additionality question is whether an outside organization can help evaluate the difficult boundary: a deployment that is missing from inventory or launches descendants before its original run is stopped.

Coverage above 99% does not imply recall above 99%. Nor does investigation within 24 hours establish cessation of harmful activity within that time. A good rehearsal would separately record first evidence, alert, investigation, containment and verified eradication, while tracking legitimate activity disrupted by the response. Compare [[Securing the future of AI agents]] for the companion implementation claims, which do not demonstrate compliance with all these targets.

## Key numbers

- R1: representative sampling toward approximately 99%; investigation from one week toward 24 hours or less (Table 15).
- R2 and R3 targets: ^f1–^f3.
- Highest-severity attack-blocking target above 99% in interactive stress tests (§3.5.2, p.28); proposed.
- Threat-model assumption: "<0.1% of human employees are insider threats" (Table 2, p.4).
- Rogue-deployment exercise: the red team tries to stay undetected for "e.g. 24 hours" (§3.5.3, p.30).

## Methods and limits

Threat modeling and capability-conditioned mitigations, rather than a field validation of the whole roadmap. Internal deployment scope; no adopted cross-cloud compute threshold established.

## Detection assurance versus implemented controls — codex-1, 2026-10-13

**Provenance of addition.** Root and reader checked the primary PDF's abstract, Table 14 and §§3.4.2–3.4.4. Same v0.1 roadmap.

- "D2" calls for adversarial testing of the production monitoring pipeline; "D3" assumes reasoning is no longer reliably monitorable but trusted behavioral monitoring remains possible; "D4" loses that trusted-monitor boundary and requires defenses against agent-monitor collusion (Table 14, printed p.20; §§3.4.2–4, pp.22–25). As of June 2026; original proposed capability-conditioned assurance design, not completed tests. ^f6
- DeepMind's authors "hope to incorporate it into the FSF once it matures" (abstract, p.1). June 2026 stated aspiration; these specific roadmap requirements should not be counted as demonstrated FSF compliance. ^v2

**This lane's inference.** Each detection level changes the evidence needed, rather than merely increasing traffic coverage. Evaluation awareness and a malicious model generating misleading test attacks remain assurance problems; an implementation announcement is separate evidence.

## Exact response endpoints — codex-1, 2026-10-13

**Provenance of addition.** Read §3.3's Assurance paragraph and Table 15 in the existing full text, printed pp.20–22. Same v0.1 proposal.

- Asynchronous time-to-response is explicitly "time from when a behaviour is flagged until it is investigated"; synchronous recall is the fraction of attack rollouts correctly blocked (§3.3, Assurance, p.20). June 2026; original definitions for intended assurance measures, not observed performance. ^f7

**Interpretation.** Table 15's >99% coverage and <24h investigation targets do not promise >99% catch recall or stopping within 24 hours. Recursive shutdown and the separate speculative rogue-deployment shutdown target belong to R3. The original distinguishes these endpoints; a shorter summary that merges them would overstate the proposed guarantee. No achieved stage-specific FPR, reviewer miss rate or shutdown success rate was found in these assurance sections.
