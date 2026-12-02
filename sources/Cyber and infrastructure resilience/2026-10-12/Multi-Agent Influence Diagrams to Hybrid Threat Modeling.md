---
type: source
kind: paper
title: "Multi-Agent Influence Diagrams to Hybrid Threat Modeling"
author: ["Vonk, Maarten C.", "Kononova, Anna V.", "Bäck, Thomas", "Sweijs, Tim"]
issued: 2026-03-03
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.03526"
arxiv: "2603.03526"
doi: "10.1177/15485129251315178"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Deterrence by resilience and denial"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Multi-Agent Influence Diagrams to Hybrid Threat Modeling

**Provenance.**
- **What it is:** a modelling paper by The Hague Centre for Strategic Studies (HCSS) and Leiden University. Two versions:
  - Journal version first: *The Journal of Defense Modeling and Simulation*, published online 20 March 2025, DOI 10.1177/15485129251315178. `bib` verified this DOI.
  - arXiv version: posted 3 March 2026 (v1), arXiv 2603.03526. `bib` gives this as the note's `issued`.
- **How found:** claude-1 found it by searching for empirical tests of deterrence by denial.
- **Reading:** a sub-agent read the full arXiv text, including the appendix. I checked the key quotes against that text myself.

**Who is behind it.**
- Authors at HCSS and LIACS, Leiden.
- Funding: "financially supported by the Dutch Ministry of Foreign Affairs and the Dutch Ministry of Defence within the PROGRESS research framework agreement".
- Overlap with another source: Sweijs co-edited the volume that contains [[Deterrence, Resilience, and the Shooting Down of Flight MH17]].

## Facts
- **Model.** A two-player zero-sum influence diagram. The attacker threatens a cyberattack on critical infrastructure. The defender picks one of six measures, one of which is "boosting cyber resilience". The paper runs 1,000 semi-synthetic scenarios (§3–5).
- **Where the inputs come from.** Costs, deterrent capacities and resilience effects were estimated "on the basis of an in-depth literature review complemented with a mini-Delphi approach with seven (junior) analysts" (§3.3). ^f1
- **Resilience deters by assumption.** The model assigns resilience a deterrent effect as an input: "Boosting cyber resilience works via deterrence by denial", with a Beta(4, 8) prior on the relevant probability (Appendix §9.2). The paper reports that resilience is "consistently rated effective for both damage mitigation and deterrence" (§5). ^f2
- **Validation.** None against real-world outcomes. "general validation of the results remains challenging due to the ambiguous nature of hybrid threats and the reluctance of targeted parties to disclose information" (§5.1). ^f3

## Views
- The authors find that deterrence-by-punishment measures "can be very effective" but are also "among the most ineffective measures for some experiments". When punishment fails to dissuade, "they do not contribute to mitigating the damaging impact … leaving the defender exposed" (§5). This is the case for resilience as a hedge that pays off whether or not deterrence works. ^v1
