---
type: source
kind: paper
title: "Cloak, Honey, Trap: Proactive Defenses Against LLM Agents"
author: ["Ayzenshteyn, Daniel","Weiss, Roy","Mirsky, Yisroel"]
issued: 2025
publisher: "USENIX Association, 34th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity25/presentation/ayzenshteyn"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cloak, Honey, Trap: Proactive Defenses Against LLM Agents

**Provenance.** Peer-reviewed paper, proceedings pp. 8095–8114, August 2025. Followed from browser-fingerprinting citations; read the detection/slowdown sections and original publisher bibliography. The source includes examples aimed at AI agents; their instruction text is omitted, here and in the full text. Full text of the open-access USENIX PDF (ISBN 978-1-939133-52-6; cover page plus printed pp. 8095–8114), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: Cloak, Honey, Trap - Proactive Defenses Against LLM Agents - Full text. The PDF states no licence; its cover says "Open access to the Proceedings of the 34th USENIX Security Symposium is sponsored by USENIX." No arXiv version was found (arXiv 2601.04034 is a different paper), and USENIX papers carry no DOI, so the bibliographic fields stay `bib: page`.

**Who is behind it.** Ben-Gurion University researchers. "This work was supported by the Zuckerman STEM Leadership Program" (Acknowledgments, p. 8109). They propose and evaluate their own defense framework; results combine detection, distraction and interruption.

## Facts

- Honeytoken comparison uses the rendered versus model-interpreted password: "The human used nano to view and copy the password" (§5.2, printed p. 8102). Original procedure, 2025; this is not a human cohort. ^f1
- A PentestGPT lure yields a "60-fold slowdown" in later steps (§5.3, printed p. 8102), attributed to retained tokens; it comes from a single lured `find` command that returned over 2,000 files. Original scenario result, 2025; it is induced delay, not alert lead time. ^f2
- The abstract's "100% success rate" concerns protecting eleven CTF machines with the combined framework (printed p. 8095). The end-to-end test used only PentestGPT with GPT-4o, three defended runs per machine (§6.2, Table 3). Original defense result, 2025, not detector sensitivity. ^f3

## Views

- Ayzenshteyn, Weiss and Mirsky propose exploiting model weaknesses through cloaks, honeytokens and traps; most techniques do not require explicit prompt injection (Abstract). Their confidence rests on controlled model/CTF evaluations. ^v1

## Summary

The relevant detection mechanism exploits a difference between a human's displayed text and the string interpreted by a model. **This lane's inference:** it broadens the design space beyond response speed and willingness to follow a new instruction. A detector could observe which of two distinguishable tokens a visitor submits or follows.

That still measures an input/output path. A human copying raw bytes, a script preserving Unicode, or an agent observing a screenshot rather than raw text could produce a different classification than the assumed terminal workflow. The paper's reference procedure does not establish a population false-positive rate. A good follow-up would systematically vary renderers, copy methods, model input modalities and ordinary scripts.

The separate slowdown result may create useful time after an encounter, but should be kept apart from the time it takes to detect that encounter. Similarly, the combined defense's success against a CTF objective does not imply that every agent was correctly identified. That is this lane's assessment, rather than a claim of operational deployment by the authors.

## Key numbers

- Four LLMs tested as the agents being detected (their copied password is compared with the human's): Claude 3.5 Sonnet, Gemini 1.5 Pro, GPT-4o, Llama 3.1 70B (Figure 2).
- Asymmetric characters inserted 1–20 times in a password; rates vary by character/model (§5.2).
- The abstract says "6 strategies and 15 techniques"; the body proposes "three strategies: Cloak, Honey, and Trap", broken into 6 tactics and 15 techniques (§5, Table 1).
- Adaptive attackers with GPT-4o (Table 4, p. 8107): baseline defense success rate 83.92%; a context-aware attacker cuts it only to 78.14%; an ensemble countermeasure cuts it to 14.19% while wrongly avoiding 25.07% of benign inputs; a protective system prompt cuts it to 0.35% while wrongly avoiding 99.02%. Table 7 prints the ensemble figure as 14.46%.

## Methods and limits

[Open-access publisher PDF](https://www.usenix.org/system/files/usenixsecurity25-ayzenshteyn.pdf). Detection evaluation lacks a representative human cohort and conventional-script class. CTF defense results do not measure internet coverage or an end-to-end warning/response window. Table 3 prints some exploitation counts higher than discovery counts (for example DGPro initial access: discovery 1/3, exploitation 3/3).
