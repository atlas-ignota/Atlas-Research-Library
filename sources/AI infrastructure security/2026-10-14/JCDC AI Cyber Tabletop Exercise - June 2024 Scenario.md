---
type: source
kind: report
title: "Joint Cyber Defense Collaborative Artificial Intelligence Cyber Tabletop Exercise — Scenario Document"
author: ["Cybersecurity and Infrastructure Security Agency", "Joint Cyber Defense Collaborative"]
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/sites/default/files/2024-06/June_13_TTX_Plan_508c.pdf"
accessed: 2026-10-14
license: "TLP:CLEAR; recipients may share without restriction, subject to standard copyright rules"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rogue AI incident response planning"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# JCDC AI Cyber Tabletop Exercise — June 2024 scenario

**Provenance.** Original ten-page CISA/JCDC scenario, found by following an exercise explainer back to its government PDF. Read all pages with the prescribed fetch-source helper; a parallel reader independently checked the complete scenario. The PDF prints no issue date, so none is assigned. The associated [[CISA JCDC Government and Industry Partners Conduct AI Tabletop Exercise]] confirms the June 13, 2024 event. Full text: JCDC AI Cyber Tabletop Exercise - June 2024 Scenario - Full text.

**Who is behind it.** CISA's National Cyber Exercise Program and JCDC, the government conveners. This is a facilitation script specifying hypothetical events and desired discussions; it does not record participant actions or test results. No individual authors or funding allocation are printed.

## Facts

- The script introduces an organization using "autonomous defense agents" to filter email, including the recently fine-tuned Spam-A-Less agent (p.3, Day 2). As of the June 2024 exercise; original fictional scenario, not a deployed system observed by CISA. ^f1
- The scenario later reveals training-data poisoning and a malicious model download that "silently exfiltrated queries and responses" to an attacker-controlled server (p.6, Days 8–9). As of June 2024; original scripted supply-chain incident. The behavior is attributed to malicious loaded code, with no claim that a model independently acquired inference or replicated itself. ^f2
- At Day 21, the script supplies the premise that the poisoned agent "has been shut off for now" (p.7). As of June 2024; original scenario assertion preceding discussion of evaluation and continuity. No shutdown command, executed test, measured latency or cessation evidence is reported. ^f3

## Views

- CISA intends to identify "information sharing opportunities, protocols for public-private engagement" and gaps in operational collaboration (p.1, Exercise Purpose). Its reasoning is that AI incidents require information beyond conventional cyber incidents. No quantified confidence or effectiveness estimate is supplied. ^v1
- CISA deliberately introduces government players who missed the first two modules, so facilitators can observe how industry conveys incomplete incident information (p.6, New Players). This is a proposed discussion design, not measured evidence that sharing succeeded. ^v2

## Summary

This is the strongest public artifact found for determining what CISA's June 2024 joint industry exercise actually rehearsed. The scenario begins with phishing against AI engineers, introduces an organization's fine-tuned email-defense agent, and adds an apparently early release of an open-source document-retrieval model. Investigation then identifies poisoned training data that lets selected phishing messages bypass email filters. A malicious model update also runs code at load time and exfiltrates queries and responses containing proprietary information. The modeled problem is adversarial compromise of AI-enabled systems and their software supply chain.

The questions concentrate on detection, root-cause analysis, internal reporting, voluntary external information sharing, mitigation planning, continuity decisions and public disclosure. Adding government players partway through the discussion creates an information gap the participants must navigate. Later injects concern leadership briefings and a restricted-sharing roundtable. The script reaches simulated Day 64, but these dates are the fictional incident sequence; they are not elapsed exercise time or measured response durations.

It enters as information supplied to participants, rather than an action they demonstrate. The following questions concern evaluating the affected AI system and deciding whether to continue operating it. Reading the full scenario therefore qualifies the participation evidence in the companion release: cloud providers and an AI developer took part together, but the public artifact does not show rogue-inference detection, cloud-job eviction, revocation of delegated credentials or verification that all descendants stopped. No after-action measurements are included. This source supports a completed coordination tabletop with an AI shutdown premise, while leaving the requested operational proof missing.

## Key numbers

- Ten PDF pages; three discussion modules (pp.2, 4 and 6).
- Fictional Day 21 supplies the shutoff premise (p.7; ^f3); the script extends to Day 64 (p.8). Neither is a measured containment time.
- No runtime count, surviving-copy count, detection rate or shutdown latency is published.

## Methods and limits

Facilitated hypothetical injects and questions, plus desired discussion outcomes. There is no participant transcript, adjudicated technical result, workload inventory or independent audit. The title and PDF do not establish how every organization acted; the companion release establishes attendance. The full text preserves inconsistent LightningChat/Lightening names and version numbers rather than silently harmonizing them.
