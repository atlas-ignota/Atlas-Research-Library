---
type: source
kind: paper
title: "SoK: Honeypots & LLMs, More Than the Sum of Their Parts?"
author: ["Bridges, Robert A.", "Mitchell, Thomas R.", "Muñoz, Mauricio", "Henriksson, Ted"]
issued: 2025-10-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.25939"
doi: "10.48550/arXiv.2510.25939"
arxiv: "2510.25939"
accessed: 2026-10-12
license: "CC0"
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

# SoK: Honeypots & LLMs, More Than the Sum of Their Parts?

**Provenance.** Read v2 and updated v4, especially scope, fingerprinting and evaluation (§§1, 3–5). V1: 2025-10-29; v2: November 18; v3: November 20; v4: 2026-04-07. Bibliography checked by bib on 2026-10-12: verified against the arXiv record, not retracted; the arXiv listing gives the licence as CC0 1.0. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the v4 PDF (19 pp.): all quoted wording was found; section labels were converted from Roman-numeral style (§I-A, §IV-B, "§after Conclusion") to the paper's own numbering (§1.1, §4.2.2, Acknowledgments) and page numbers added; v2 was re-fetched and confirms f2's comparison (v2 had only a three-part evaluation "trichotomy" of deceptiveness, accuracy and overall deployment results, with no attacker tiers); f3 added (footnote 1 places LLMPot among out-of-scope "IoT" honeypots). Full text: SoK - Honeypots and LLMs More Than the Sum of Their Parts - Full text.

**Who is behind it.** AI Sweden and Volvo Security R&D authors; synthesis with proposed architecture/research directions. Funded by Vinnova; Gemini 2.5 Pro editorial assistance is disclosed (Acknowledgments, p. 15).

## Facts

- Scope is "enterprise network server emulation" (§1, footnote 1, p. 1). As of v4, 2026-04-07; original scope statement. ^f1
- V4 organizes evaluation around "believability, fidelity, attacker cost, and defender cost" (§1.1 Contributions, p. 2; defined in §4.2, p. 11), expanding v2's discussion. Same date; original taxonomy, not a measured performance result. ^f2
- The same footnote cites LLMPot, an ICS/PLC emulator (reference [1]), as an example of "honeypots for IoT devices" outside the survey's focus (§1, footnote 1, p. 1; References, p. 15). As of v4. ^f3

## Views

- Authors propose autonomous LLM agents as the principal target for LLM-powered decoys; the required consistency and engagement benefits are explicitly conjectural (§4.2.2 Tier 2, p. 12; restated in §5.1, p. 13). ^v1

## Summary

The paper links recognition vectors, emulator architectures and log-analysis methods. V4 adds an attacker trichotomy and cost-aware evaluation framework.

It has three survey strands. First, a representative review of honeypot fingerprinting groups detection into four lasting vectors: contents and network posture, outputs and behaviour, functional limits, and machine-learning synthesis of several features. The authors map each to what LLM simulation can and cannot fix. An LLM can generate believable files and command output, but it cannot hide network-stack signatures, reproduce real-time dynamics, or actually make outbound connections or run binaries. Second, a review of sixteen LLM-honeypot works (Table 2), almost all shell/SSH systems, finds a convergent "canonical" design: a filter/router that keeps scanners and cacheable commands away from the LLM, a prompt creator, a state manager and a history curator. No open-source system implements all of it. Third, a review of log analysis traces a move from data reduction and clustering towards automated mapping to MITRE ATT&CK. Fine-tuned and prompted models do this, but the work is still at proof-of-concept stage and short of labelled data.

The central diagnosis is a "data desert". Internet deployments see mostly unsophisticated scanning traffic (Guan et al.: 99.2% of activity was scanning scripts; the best LLM raised mean session length from 2.96 to 5.83 commands). Small human studies, on the other hand, pit LLMs against attackers they cannot fool. So the authors argue the right target is autonomous LLM-agent attackers. Simple bots are better handled by static decoys, and skilled humans need high-interaction systems. Their roadmap proposes an adversarial testbed pitting LLM attackers against LLM honeypots, small and LoRA-adapted local models, and feedback loops from honeypot to SOC and from honeypot to honeypot.

**Library assessment:** its absence of a deep-OT category cannot establish that such systems do not exist, because the survey's declared scope is enterprise servers. Indeed the survey knows of LLMPot and files it out of scope (Fact f3). The current revision also changes what the earlier memo cited. A human realism rating, a response-fidelity score and longer field engagement answer different questions; none by itself supplies actor identity or deception against capable adversaries. Use the survey as a map of test dimensions and citations, not as another independent cohort supporting AI detection.

## Key numbers

- Four evaluation dimensions and three attacker categories (§1.1, p. 2; §4.2, p. 11; §4.2.2, p. 12; Fact f2).
- Sixteen LLM-powered honeypot works tabulated (Table 2, p. 7); the literature search for "LLM" AND "Honeypot" ran through October 2025 (§3.2, p. 6).
- Cited field results: 99.2% of activity was scanning scripts and mean session length rose from 2.96 to 5.83 commands (Guan et al.); only 0.58% and 0.048% of connections became valid post-login sessions (Wang et al.) (§4.2.1, p. 12).
- Cited fidelity result: only 52% of GPT-3.5 shell responses judged convincing (Weber et al.; §3.2.2, pp. 7–8).

## Methods and limits

Literature systematization; no new blinded actor-provenance cohort. Repeated results are evidence from cited originals, not replicated observations. The LLM-honeypot review rests on a Google Scholar search for "LLM" AND "Honeypot" through October 2025 and is almost entirely about shell/SSH systems. The fingerprinting review is described as "representative (but not exhaustive)". The scope excludes IoT/ICS decoys. The evaluation tetrad, the attacker tiers and the claim that LLM agents are the right target are the authors' proposals and are not tested. The authors disclose using Gemini 2.5 Pro to suggest wording and organisation changes, which they then reviewed.
