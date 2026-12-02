---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "AI Agent Prevalence and Data Quality Across Multiple Online Sample Providers"
author: ["Gordon, Andrew","Rothschild, David","Affonso, Felipe M.","Sulik, Justin","Hauser, David","Pepin, Karine","Jones, Simon"]
issued: "2026-04-01"
publisher: "PsyArXiv / Center for Open Science"
link: "https://doi.org/10.31234/osf.io/pvdjr_v2"
doi: "10.31234/osf.io/pvdjr_v2"
license: "CC0 1.0 (OSF record)"
tier: 1
---

# AI Agent Prevalence and Data Quality Across Multiple Online Sample Providers

## Provenance
Read the complete 26-page v2 preprint through a delegated reader; Figure 1(p.12) and Table 1(p.19) were rendered and visually checked against row/column labels. Download came from the version-specific OSF API primary-file link; DOI helper verified bibliography and CC0. Found through the recent Prolific debate. The source contains chart/prose inconsistencies, retained below rather than silently harmonized.

## Who is behind it
Entirely funded by Prolific; Gordon and Jones are employees, Rothschild a former advisor. Other affiliations include Oklahoma State, LMU, Queen's and The Research Heads. Authors disclose the conflict and offer preregistration/data/code as safeguards. This is a vendor-linked preprint, not an independent certification of Prolific's detector.

## Facts
- "The final sample thus comprised 5,200 respondents" (p.6): 400 US respondents in each of 13 conditions from 10 platforms, with sex/age quotas. Prolific, Connect and MTurk have filtered/unfiltered conditions; the MTurk filtered approval threshold was reduced from preregistered 100% to ≥95% to fill it. Main field dates are not disclosed. Original cross-provider study, v2 April 1, 2026. ^f1
- The proprietary primary detector's pilot reports "100% sensitivity, 100% specificity" with 125 agents and 124 Prolific humans (§2.2.1, pp.7–8). A secondary ≥4-of-6 rule has 92% sensitivity and 99.2% specificity, selected/evaluated in the same pilot. The separate vendor blog reports 125 humans, so its denominator differs. Original controlled pilot, not externally held-out real-panel truth. ^f2
- Across 5,200 the methods "flagged 249 (4.79%) as possible AI agents" (p.12): 123 primary flags, 155 secondary, 29 overlap. This is a detectable-automation proxy including traditional bots; authors argue many flags look like older low-quality bots. It is not 249 authenticated autonomous LLM agents. Original study, field dates unreported. ^f3
- Figure 1 primary rates, visually checked, are MTurk unfiltered 16%, filtered 11.2%; Prolific unfiltered 0.5%, filtered 0.2%; Connect unfiltered 1%, filtered 0%. Other primary rates are ≤0.5%. The source's abstract says "at or below 1%" outside MTurk. By contrast p.13 calls Cint 2% and Qualtrics 1.5% "overall primary detection rates", while Figure 1 shows 0.2% primary for each; the larger figures appear to describe unions. This inconsistency is unresolved in the source. Original source/chart, April 2026 v2. ^f4
- A different text classifier measures suspected assistance on one open-ended answer among respondents retained after both automation screens. Table 1's "LLM Use (%)" row, visually checked, gives Prolific filtered 1%, unfiltered 3%; Connect 2% and 4.1%; MTurk 26.2% and 31.8% (p.19; analysis n=4,951 overall). Those are answer-level classifier flags in the retained sample, not primary automation rates or verified histories. Task-specific accuracy for that module is not supplied. Original study, field dates unreported. ^f5

## Views
- Gordon and colleagues argue that detectable sophisticated agent use is uncommon outside MTurk and that traditional bad responses remain the larger measured problem. Their inference depends on a proprietary detector whose selected pilot is very successful but whose live false-negative rate is unknown. They support keeping agent detection, human inattention and LLM-assisted text as distinct outcomes. ^v1

## Summary
This preregistered vendor-funded benchmark compares 13 recruitment conditions from 10 platforms using an identical Qualtrics instrument. Each condition retains 400 US respondents after demographic quota handling. It applies a proprietary environment-based primary automation flag and a pilot-selected secondary rule using device, CAPTCHA and cognitive-trap indicators. The primary detector is perfect on a 125-agent/124-human pilot; that does not establish perfect accuracy on live respondents.

The main sample has 123 primary and 155 secondary flags, overlapping in 29, for 249 possible-agent cases. Primary automation flags are 11.2–16% on MTurk and ≤1% elsewhere. The authors consider many flagged cases more consistent with traditional low-quality bots than sophisticated LLM agents. A separate content detector labels possible LLM help on an open-ended answer after removing either automation flag: 1–3% on Prolific, 2–4.1% on Connect and 26.2–31.8% on MTurk, depending on filters. These endpoints and denominators cannot be merged.

The paper contains reporting issues. Figure 1 and the abstract agree on non-MTurk primary rates ≤1%, but prose calls larger Cint/Qualtrics union-like rates primary. The Figure 1 caption says secondary bars exclude overlap, yet some bars do not reconcile with reported MTurk unions. This note therefore retains the arithmetically consistent main counts and visually checked primary/assistance rows, while recording the discrepancy. Prolific funding, proprietary labels, missing field dates and unconfirmed live identities limit generalization. No published opinion-poll distortion is demonstrated.

## Key numbers
- p.12: 123+155−29=249 possible-agent flags among 5,200; primary 2.37%, union 4.79%.
- Figure 1: MTurk primary 11.2% filtered/16% unfiltered; Prolific 0.2%/0.5%; Connect 0%/1%.
- Table 1:separate retained-human LLM-text flags Prolific 1%/3%; Connect 2%/4.1%; MTurk 26.2%/31.8%.

## Methods and limits
US quota cross-section; provider packages and device composition differ; no main-paper field dates. Selected pilot performance, proprietary logic and no human-authenticated live labels. Secondary flags can include disengaged humans. Source calls doubly unflagged cases confirmed humans, which is classifier inference rather than presence verification. Table 1 sets LLM-flagged open-answer quality to zero, a scoring choice relevant to platform rankings.
