---
type: source
kind: report
title: "AI Forge: Critical AI Challenges for National Security"
author: ["Defense Advanced Research Projects Agency", "U.S. National Science Foundation", "NIST Center for AI Standards and Innovation"]
issued: 2026-06-01
publisher: "DARPA"
link: "https://www.darpa.mil/sites/default/files/attachment/2026-06/ai-forge-report.pdf"
license: "Distribution Statement A: approved for public release, distribution unlimited"
tier: 1
accessed: 2026-10-14
topics: ["Backdoor scanning and poisoning forensics", "Backdoors, data poisoning and secret loyalties"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Forge: Critical AI Challenges for National Security

**Provenance.** Primary federal programme guide found by parallel search for TrojAI successors. Read the guide's relevant interpretability/control/robustness challenges and official programme/launch pages. Guide released with the June 1 announcement: https://www.darpa.mil/news/2026/ai-forge-accelerating-ai-breakthroughs-national-security. One note covers this guide and the programme's status pages.

**Who is behind it.** DARPA and NSF, collaborating with NIST CAISI; a national-security research sponsor describing its prospective agenda. The guide reports consultation with frontier companies and government agencies. Its goals and assertions about feasibility are not accomplished research results.

## Facts

- The poisoning challenge explicitly covers "pre-training, mid-training, and post-training" (p.12). June 2026; original research agenda. ^f1
- It requests "behavior tests to detect the effects of backdoors" (p.12), even when poison cannot be found. June 2026; original goal, not a validated detector. ^f2
- The official programme page reports "nearly 130 responses" to RFI DARPA-SN-26-80: https://www.darpa.mil/research/programs/ai-forge (AI Forge RFI Response). Accessed October 13, 2026; original current status, no performer award established there. ^f3
- The June 1 launch announcement describes "15 research challenges" in three thrust areas (launch announcement, report description). June 2026; original programme design. ^f4

## Views

- The sponsoring agencies judge that "guaranteeing data integrity is likely intractable" for internet-scale corpora (p.11), recommending resilience, influence bounds and sensitive behavioral testing. This is a programme hypothesis rather than an impossibility result. ^v1

## Summary

AI Forge defines fifteen challenges across interpretability, control and robustness. Its training-compromise challenge directly covers this lane; companion challenges address provenance and behavior comparisons between model versions (p.8), agent-behavior attribution (p.6), and deception-aware evaluation (p.10). The programme proposes university-led ventures and access to frontier-scale resources.

Library assessment (inference): this materially changes how the old “no government successor” gap should be stated. The search found no programme explicitly designated as TrojAI's replacement, but it did find a newly announced federal programme with a relevant, broader agenda. Calling all government poisoning research absent would obscure a potential sponsor and adopter pathway.

The status boundary is equally important. A guide, a completed request for information and a sponsor's intent to establish a forum do not show that a poisoning project has received funds, begun experiments or delivered detection capability. The guide's emphasis on compromised-data resilience also suggests a useful funding question: whether forensic reconstruction and retained training evidence will be funded alongside prevention and behavioral testing. That prioritization is Library inference, not an announced project award.

## Key numbers

- Fifteen challenges, three thrusts (June 1 launch announcement; f4).
- Nearly 130 RFI responses (programme page; f3); not 130 funded projects.

## Methods and limits

This is a public research agenda. No poisoning-specific performer roster, award or achieved detection result was verified. Current programme status is separate from the guide's release date.

## October 14 award-status check

Re-read the [DARPA programme page](https://www.darpa.mil/research/programs/ai-forge) and [NSF programme page](https://www.nsf.gov/tip/ai-forge) using downloaded page text. Both still describe the forum prospectively; DARPA repeats the nearly 130 RFI responses. Neither page names a poisoning-project awardee, award amount or achieved detector performance.

- NSF says the forum will "identify, fund and manage university-led research efforts" and "will be administered by a nonprofit" (What is AI Forge?). Accessed October 14, 2026; original sponsor description, not a performer award or an identified administrator. ^f5

Searches also surfaced an AI Forge forum page on govsignals.ai with apparent counters and a proposed award process. Direct access redirects to Cloudflare Access; the sponsor pages read here do not link it or establish the figures. Its search-index claims are not used to infer zero awards, a performer roster or a completed award. A same-name HHS development-automation purchase and commercial incubators are unrelated leads, not evidence about this DARPA–NSF programme.

Library assessment: no publicly verified AI Forge project specifically assigned to hidden-loyalty or post-training poisoning detection was found in this October 14 search. This is a bounded search result, not proof that no subcontract exists. The relevant public milestones remain a named project and executed award, a disclosed threat model and evaluation plan, and results on independently held-out/adaptive attacks. No formal TrojAI-successor designation was established.
